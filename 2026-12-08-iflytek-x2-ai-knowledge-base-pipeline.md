---
title: 讯飞X2手写本接入AI时代知识库实操
description: 一台被厂商放弃的墨水屏设备，如何从封闭笔记走到可被 AI 检索的 Markdown 库。完整实操：精简预装包、逆向 SQLite 定位手写与录音存储、写转换器、隔离专用库接入 Obsidian 与 ima。
author: GitHub ID：johnsmithCA-sta ｜ 掘金：johnsmithCA
date: 2026-12-08
last_updated: 2026-12-08
version: 1.0.0
status: published
tags:
  - 讯飞 X2
  - Android 改造
  - 逆向
  - 知识库
  - Obsidian
  - ima
license: CC BY-SA 4.0
---

# 讯飞X2手写本接入AI时代知识库实操

我有一台讯飞智能办公本 X2：10.3 寸墨水屏，Android 9，2GB 内存，一支 4096 级压感的电磁笔。

手写体验是真的好，用了两年。但它的笔记是封闭的——**导出只有 Word 和 PDF，没有 Markdown。**

我的会议记录、灵感、待办全在里面。而我的知识库、我喂给 AI 的东西，都是 Markdown。

有一次我想让 AI 帮我梳理"过去半年我在会上反复提到的三个问题"，才发现根本做不到——**那些内容压根不在 AI 能读到的地方。**

这台设备的原始定位是"替代纸笔"，它做到了。但到今天，笔记写完不是终点，**能被检索、被引用、被 AI 提问才算。**

查资料时看到有人吐槽同一件事："导出只有 Word 和 PDF，没有 Markdown，排版要返工"。讯飞后来的机型已原生支持 Markdown 导出——**唯独 X2 被放弃了。**

决定补上。三个目标：

| 目标      | 判断标准                        |
| ------- | --------------------------- |
| 系统轻量化   | 砍掉不用的预装，但不能碰手写、OCR、转写三个底线能力 |
| 笔记能转 md | 手写和录音两种笔记都要能导出，且不依赖电脑       |
| 接进知识库   | Obsidian 能读，ima 能导入，且不污染正式库 |

> 前提：以下操作需要设备 shell 权限（可执行 `adb shell`、`pm`、`sqlite3`）。

---

## 一、先认清这台设备能改到什么程度

| 可做                     | 不可做                             |
| ---------------------- | ------------------------------- |
| 执行 pm / sqlite3 / 文件操作 | 刷第三方 ROM：墨水屏驱动与手写服务在 system 层   |
| 安装任意 APK               | 安装 Google 服务：2GB 内存不足，且无 GMS 认证 |
| 卸载 / 恢复预装应用            | 让第三方应用获取笔迹数据流：私有 HAL            |
| 更换默认桌面                 | 升级 Android 版本：无官方包，无第三方移植       |

**三条路里排除了两条**：刷第三方 ROM（墨水屏生态几乎为零）、刷 GSI 只换系统（手写和 EPD 刷新控制都在 system 层，换了就废）。只剩在原厂系统上改造——零刷机风险，收益接近。

**改造的天花板不是能不能装应用，是能不能保住手写体验。** 手写是它存在的理由。我给标准是核心功能不能留，当时买手写本就是买的这个功能：

> 卸掉之后，如果手写不能写、OCR 不能认、录音不能转，就不能卸。

---

## 二、系统轻量化：一场判断力测试

### 2.1 卸什么

```bash
adb shell pm list packages -s | wc -l          # 系统包总数
adb shell pm list packages | grep -i iflytek   # 讯飞自家包
```

X2 出厂 125 个系统包：讯飞 13、联发科 28、AOSP 71、其他 6。我最终卸了 8 个：

| 包名                                   | 作用       | 说明       |
| ------------------------------------ | -------- | -------- |
| `com.iflytek.ainote.appstore`        | 应用商店     | 常驻约 37MB |
| `com.iflytek.flyeinkreader`          | 书城 / 阅读  | 不常驻      |
| `com.iflytek.wordnote`               | 单词本      | 独立应用     |
| `com.iflytek.ainote.search`          | 全局搜索     | 独立服务     |
| `com.iflytek.einkcast`               | 投屏       | 独立应用     |
| `com.iflytek.eink.accessoriescenter` | 配件中心     | 独立应用     |
| `com.iflytek.firmwaredownload`       | OTA 固件下载 | 顺带关闭自动升级 |
| `com.iflytek.ainote.translator`      | 翻译       | 54MB，零引用 |

```bash
#!/system/bin/sh
# uninstall.sh —— 卸载清单（可逆）
PKGS="
com.iflytek.ainote.appstore
com.iflytek.flyeinkreader
com.iflytek.wordnote
com.iflytek.ainote.search
com.iflytek.einkcast
com.iflytek.eink.accessoriescenter
com.iflytek.firmwaredownload
com.iflytek.ainote.translator
"
for p in $PKGS; do
  echo "==> $p"
  pm uninstall --user 0 "$p"
done
```

恢复把所有 `pm uninstall` 换成 `pm install-existing` 即可。`--user 0` 只卸用户态，APK 仍在 `/system`，不需要固件包。

### 2.2 三个差点误伤的包

**判断一个包能不能卸，不看它占多少内存，看谁在引用它。**

我一开始按内存排优先级，卸得很爽，直到有一次录音转写点了没反应。

**`aiserver`（72MB）** —— 名字像"AI 服务"，我以为是聊天机器人那种，卸了，录音功能挂了。

拆包才看明白：录音应用的 dex 里有 `IAIServer$Stub`，会 bind 这个包的 AIDL 服务。包里还带着 Paddle-Lite 和 ncnn——**本地 OCR 的推理后端**。

它不是"AI 助手"，是手写识别的底座。用 72MB 换一个可能废掉手写转文字的风险，不划算，立刻装回。

**`aiassistant`（22MB）** —— 看着是独立 UI，但笔记和录音的 dex 里搜到 16 处 `AiAssistantDialog` 引用，是**嵌进编辑界面的入口**，卸了点击会失效。

**`diy.anchor`（50MB）** —— 名字看着像"书签"，查了才发现是**声音复刻**（录自己的声音做 TTS 音色）。四个核心应用的引用数都是 0。

但我做了个保守判断：**0 引用不等于没影响**。TTS 可能走系统框架间接调用，我无法证明它安全。50MB 换一个"可能"的风险——装回。

这个查引用的方法可以复用：

```bash
#!/bin/bash
# depscan.sh —— 扫描 APK 内对指定包的类引用
# 用法：./depscan.sh app.apk iflytek.ainote.aiserver
APK="$1"; KEY="$2"
TMP=$(mktemp -d)
unzip -o -q "$APK" 'classes*.dex' -d "$TMP"
echo "== $APK 中引用 $KEY 的位置 =="
for d in "$TMP"/classes*.dex; do
  strings -a "$d" | grep -i "$KEY" | sort -u | head -20
done
rm -rf "$TMP"
```

对核心应用（笔记、录音、设置、桌面）逐个扫，输出为空才考虑卸。

最终只卸了 `translator`（零引用）和 `edgeesrdownloader`。后者只影响设置里"资源更新"一个入口——那个入口后来恰好要用（见 5.4）。

### 2.3 有 110MB 我放弃了

原厂 launcher 换掉默认桌面后仍驻留三个进程，合计约 110MB。这是整台设备上最后一块可回收的大内存。

我试了三种办法，全失败：

| 手段                            | 结果                                     |
| ----------------------------- | -------------------------------------- |
| `pm disable-user --user 0` 整包 | 笔记应用启动后 396ms 自杀（存在硬依赖）                |
| 组件级 `pm disable`              | 应用通过 `setComponentEnabledSetting` 自行恢复 |
| `force-stop`                  | Guard 进程秒级拉回                           |

**三重堵死。** 这 110MB 收不回来，除非改 APK 重打包或上更激进的冻结方案——风险和收益不匹配，放弃。

唯一实测到的收益：禁掉推送组件后，待机时 launcher 不再被推送唤醒。但只要打开笔记，它必然全起。

> 组件级禁用必须用 `pm disable <包>/<组件>`。`pm disable-user --user 0 <组件>` 对组件无效，会返回 `default/enabled` 状态。

### 2.4 换桌面

原厂桌面把应用藏在"应用中心"里，而那是个死链。

```bash
# 设为默认（示例：开源墨水屏桌面 inkOS）
adb shell cmd package set-home-activity app.inkos/com.github.gezimos.inkos.MainActivity

# 恢复原厂
adb shell cmd package set-home-activity \
  com.iflytek.ainote.launcher/com.iflytek.ainote.ui.activity.MainLauncherActivity
```

桌面配置写在 shared_prefs，字段为 `APP_PACKAGE_n` / `APP_ACTIVITY_n` / `APP_NAME_n`。**每屏硬上限 5 个，第 6 个不显示**——想加新入口只能替换，不能追加。

> 卸载"曾设为默认"的桌面会清空默认 HOME，之后按 Home 键会弹选择器，必须重设一次。

---

## 三、数据在哪：逆向笔记结构

**转换本身不难，难的是先搞清楚数据存在哪。**

### 3.1 第一个发现：手写和录音是两套存储

我一开始以为所有笔记在一个目录里，写了个脚本扫 `/sdcard/iflytek/ainote/`，结果只有手写笔记，录音笔记一条都找不到。

| 类型   | 目录                                    | 内容                                                   |
| ---- | ------------------------------------- | ---------------------------------------------------- |
| 手写笔记 | `/sdcard/iflytek/ainote/<笔记ID>/`      | `blocks/<块ID>/words.json`、`transfer.txt`、`image.png` |
| 录音笔记 | `/sdcard/iflytek/xbdn/recorder/<时间>/` | `audio.opus`、`volume.dat`（**转写文字不在此**）               |

录音目录里只有一个音频文件。转写文字去哪了？

### 3.2 三个数据库，两套表

设备上有三个 SQLite，都在 `/sdcard/iflytek/db/`，**明文、普通权限就能读**：

| 库                | 关键表                          | 存什么                                         |
| ---------------- | ---------------------------- | ------------------------------------------- |
| `note.db`        | `note`                       | 笔记索引：`id`、`name`、`type`、`path`、`createTime` |
| `complexnote.db` | `table_block` / `table_page` | 手写块结构                                       |
| `record.db`      | `TABLE_FRAGMENT`             | 录音逐句转写                                      |

关键字段：

```sql
-- note：笔记索引，type 区分两种笔记
CREATE TABLE note (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  name TEXT,            -- 标题；录音笔记通常只存时间戳
  type INTEGER,         -- 1=手写，2=录音
  path TEXT,            -- 笔记目录
  createTime INTEGER,   -- 毫秒时间戳
  intro TEXT,           -- 摘要，会被截断，不能当正文
  isTempDel INTEGER     -- 回收站标记
);

-- TABLE_FRAGMENT：录音的逐句转写
CREATE TABLE TABLE_FRAGMENT (
  _id INTEGER PRIMARY KEY AUTOINCREMENT,
  NOTE_ID INTEGER NOT NULL,
  BG INTEGER NOT NULL,      -- 该句起始毫秒
  ED INTEGER NOT NULL,      -- 该句结束毫秒
  CONTENT TEXT NOT NULL,    -- 转写文字
  TYPE INTEGER NOT NULL
);
```

**按 `BG` 排序，把 `CONTENT` 首尾相接，就是完整文稿。**

```bash
# 列出笔记
adb shell sqlite3 -header -column /sdcard/iflytek/db/note.db \
  "select id,name,type,createTime from note where isTempDel=0 order by id desc limit 10;"
```

### 3.3 一个让我白查一轮的坑

`record.db` 里有张表叫 `TABLE_PARAGRAPH`，字段含 `OCR_CONTENT`。

名字看起来就是"转写内容"，我在这张表上找了很久——**结果所有行的 `OCR_CONTENT` 都是空的。**

真正的数据在 `TABLE_FRAGMENT.CONTENT`。

```bash
# 判断哪张表有数据，不要看字段名
adb shell sqlite3 /sdcard/iflytek/db/record.db \
  "select 'TABLE_FRAGMENT', count(*) from TABLE_FRAGMENT
   union all
   select 'TABLE_PARAGRAPH', count(*) from TABLE_PARAGRAPH;"
```

> **教训：字段名会骗人。** 判断一张表有没有数据，直接 `count(*)` 和 `length(字段)`，别信字段名。

### 3.4 手写怎么变成文字

`words.json` 结构：

```json
{
  "words":   ["本", "周", "核", "心", "任", "务"],
  "regions": [
    {"top": 13.69, "left": 10.70, "right": 15.20, "bottom": 18.90},
    {"top": 13.75, "left": 15.40, "right": 19.80, "bottom": 18.70}
  ]
}
```

`words` 与 `regions` 按下标一一对应，`top` / `left` 是**百分比**坐标。

也就是说，一页笔记拿到的是一堆散字，必须按坐标重建行列：

```python
def rows_from_words(path):
    with open(path, encoding="utf-8") as f:
        d = json.load(f)
    rows = {}
    for r, w in zip(d["regions"], d["words"]):
        key = round(r["top"] / 8)      # 8 = 量化步长，需按实际字号标定
        rows.setdefault(key, []).append((r["left"], w))
    return ["".join(w for _, w in sorted(rows[k])).strip() for k in sorted(rows)]
```

步长 8 是实测值：过小会把一行拆成两行，过大会把相邻两行并成一行。换字号或换设备需重新标定。

---

## 四、写转换器


### 4.1 完整脚本

两条路径共用输出层：

```
手写：words.json → 按 top 分行 → 行内按 left 排序 → 拼接
录音：record.db → TABLE_FRAGMENT 按 BG 排序 → 拼接
```

```python
#!/usr/bin/env python3
# x2md.py —— X2 笔记转 Markdown / 纯文本
# 用法：python3 x2md.py --all          转换全部
#       python3 x2md.py --id 24        只转指定笔记

import json, os, re, sqlite3, argparse
from datetime import datetime, timezone, timedelta

DB_DIR  = "/sdcard/iflytek/db"
OUT_MD  = "/sdcard/Obsidian/X2-Vault/_inbox"
OUT_TXT = "/sdcard/X2-Inbox"
TZ      = timezone(timedelta(hours=8))

# 设备端运行：保持 None
# 电脑端运行：改为 PATH_MAP = ("/storage/emulated/0/iflytek", "./x2data")
PATH_MAP = None

def resolve(path):
    if PATH_MAP and path:
        return path.replace(PATH_MAP[0], PATH_MAP[1])
    return path

def clean(s):
    """去 HTML 标签 + 逐行去首尾空格
    （transfer.txt 可能带 <font> 标签，且行首缩进会被 Markdown 当代码块）"""
    t = re.sub(r"<[^>]+>", "", s or "")
    return "\n".join(line.strip() for line in t.splitlines()).strip()

def read(path):
    with open(path, encoding="utf-8") as f:
        return f.read()

def rows_from_words(path):
    d = json.loads(read(path))
    rows = {}
    for r, w in zip(d.get("regions", []), d.get("words", [])):
        key = round(r["top"] / 8)
        rows.setdefault(key, []).append((r["left"], w))
    return ["".join(w for _, w in sorted(rows[k])).strip() for k in sorted(rows)]

def handwrite_body(note_path):
    """手写：遍历 blocks，优先 transfer.txt，其次 words.json"""
    body = []
    blocks_dir = os.path.join(note_path, "blocks")
    if not os.path.isdir(blocks_dir):
        return ""
    for blk in sorted(os.listdir(blocks_dir)):
        bd = os.path.join(blocks_dir, blk)
        tt = os.path.join(bd, "transfer.txt")
        wj = os.path.join(bd, "words.json")
        seg = ""
        if os.path.exists(tt):
            seg = clean(read(tt))
        if not seg and os.path.exists(wj):
            seg = "\n\n".join(rows_from_words(wj))
        if seg:
            body.append(seg)
    return "\n\n".join(body)

def record_body(note_id):
    """录音：TABLE_FRAGMENT 按 BG 排序首尾相接"""
    con = sqlite3.connect(os.path.join(DB_DIR, "record.db"))
    try:
        cur = con.execute(
            "select CONTENT from TABLE_FRAGMENT where NOTE_ID=? order by BG", (note_id,))
        return "".join(r[0] for r in cur if r[0])
    finally:
        con.close()

def notes(only_id=None):
    con = sqlite3.connect(os.path.join(DB_DIR, "note.db"))
    sql  = "select id,name,type,path,createTime from note where isTempDel=0"
    args = ()
    if only_id:
        sql += " and id=?"; args = (only_id,)
    sql += " order by id"
    try:
        return con.execute(sql, args).fetchall()
    finally:
        con.close()

def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("--all", action="store_true")
    ap.add_argument("--id", type=int)
    a = ap.parse_args()

    os.makedirs(OUT_MD, exist_ok=True)
    os.makedirs(OUT_TXT, exist_ok=True)

    done = 0
    for nid, name, ntype, path, ctime in notes(a.id):
        body = record_body(nid) if ntype == 2 else handwrite_body(resolve(path))
        if not body.strip():
            continue

        # 标题：录音笔记的 name 常为时间戳，退回正文前 20 字
        title = (name or "").strip()
        if not title or re.match(r"^\d{4}-\d{2}-\d{2}", title):
            title = re.sub(r"\s+", "", body)[:20]
        title = re.sub(r"[，。、；：,.;:]+$", "", title)[:40]

        date  = datetime.fromtimestamp((ctime or 0) / 1000, TZ).strftime("%Y-%m-%d")
        safe  = re.sub(r'[\\/:*?"<>|]', "_", title)
        fname = f"{date} {safe}"
        kind  = "录音转写" if ntype == 2 else "手写笔记"

        md  = f"# {title}\n\n> 来源：X2 {kind} · 自动转换\n\n{body}\n"
        txt = f"{title}\n\n{body}\n"
        with open(os.path.join(OUT_MD,  fname + ".md"),  "w", encoding="utf-8") as f: f.write(md)
        with open(os.path.join(OUT_TXT, fname + ".txt"), "w", encoding="utf-8") as f: f.write(txt)
        print(f"✓ {fname}.md")
        done += 1

    print(f"---- 完成 {done} 篇")

if __name__ == "__main__":
    main()
```

> 三个关键参数：`DB_DIR`/`OUT_MD`/`OUT_TXT` 在顶部；`PATH_MAP` 见 4.2。

### 4.2 在电脑上跑：一个容易踩的坑

设备没有 Python 环境时，用 adb 把数据拉到本地处理。

```bash
#!/bin/bash
set -e
DEST=./x2data
mkdir -p "$DEST"

# 1. 拉取（db 目录含 -wal / -shm，必须整目录拉）
adb pull /sdcard/iflytek/db             "$DEST/db"
adb pull /sdcard/iflytek/ainote         "$DEST/ainote"
adb pull /sdcard/iflytek/xbdn/recorder  "$DEST/recorder"

# 2. 设置路径映射后执行
python3 x2md.py --all

# 3. 推回设备
adb push out_md/  /sdcard/Obsidian/X2-Vault/_inbox/
adb push out_txt/ /sdcard/X2-Inbox/
```

有个坑我踩了：**电脑端跑的时候，手写笔记全部被跳过。**

因为 `note.db` 的 `path` 字段存的是设备绝对路径（`/storage/emulated/0/...`），拉到电脑后这个路径不存在。

所以脚本里留了 `PATH_MAP`：

```python
# 设备端运行：保持 None
# 电脑端运行：改为 PATH_MAP = ("/storage/emulated/0/iflytek", "./x2data")
PATH_MAP = None
```

把设备根映射到本地目录，手写才能找到。

### 4.3 做 App

第一版是电脑脚本：插线、跑脚本、推回设备。跑通之后我用了就受不了——

| 方式      | 问题                              |
| ------- | ------------------------------- |
| 电脑脚本    | 每次转笔记都要插线、开电脑。**笔记随时写，电脑不是随时开** |
| 设备端 App | 点一下就好                           |

写了个原生 App，16KB，一个按钮。逻辑和脚本一样：读 `note.db` 拿清单 → 手写读文件、录音读 `record.db` → 生成 md → 写进库。

能这么小，是因为没引第三方库：JSON 用 `org.json`，数据库用 `SQLiteDatabase`，整个 apk 三个类。

三块核心逻辑：

```java
// 1. 读笔记清单
SQLiteDatabase db = SQLiteDatabase.openDatabase(
        "/sdcard/iflytek/db/note.db", null, SQLiteDatabase.OPEN_READONLY);
Cursor c = db.rawQuery(
        "select id,name,type,path,createTime from note where isTempDel=0 order by id asc", null);
while (c.moveToNext()) {
    long id = c.getLong(0); String name = c.getString(1);
    int type = c.getInt(2);       // 1=手写 2=录音
    String path = c.getString(3); long ct = c.getLong(4);
}

// 2. 录音转写：首尾相接，不换行
Cursor c2 = rdb.rawQuery(
        "select CONTENT from TABLE_FRAGMENT where NOTE_ID=? order by BG asc",
        new String[]{ String.valueOf(noteId) });
StringBuilder sb = new StringBuilder();
while (c2.moveToNext()) {
    String t = c2.getString(0);
    if (t != null && t.trim().length() > 0) sb.append(t.trim());
}

// 3. 手写分行
TreeMap<Integer, List<Object[]>> rows = new TreeMap<>();
for (int i = 0; i < ws.length() && i < rs.length(); i++) {
    JSONObject r = rs.getJSONObject(i);
    int key = (int) Math.round(r.optDouble("top") / 8.0);
    rows.computeIfAbsent(key, k -> new ArrayList<>())
        .add(new Object[]{ r.optDouble("left"), ws.optString(i, "") });
}
```

编译不需要 Android Studio，命令行即可：

```bash
export PATH=/path/to/jdk/bin:$PATH
SDK=/path/to/android-sdk

javac -source 8 -target 8 -bootclasspath $SDK/platforms/android-29/android.jar \
      -d classes src/com/example/x2md/MainActivity.java

$SDK/build-tools/34.0.0/d8 --lib $SDK/platforms/android-29/android.jar \
      --min-api 24 --output dex/ classes/com/example/x2md/*.class

$SDK/build-tools/34.0.0/aapt2 link -o app.unsigned.apk \
      -I $SDK/platforms/android-29/android.jar --manifest AndroidManifest.xml \
      --min-sdk-version 24 --target-sdk-version 28

(cd dex && zip -q -u ../app.unsigned.apk classes.dex)
$SDK/build-tools/34.0.0/zipalign -f 4 app.unsigned.apk app.aligned.apk
$SDK/build-tools/34.0.0/apksigner sign --ks my.jks --out app.apk app.aligned.apk
adb install -r app.apk
```

Manifest 需要存储读写两个权限，`targetSdkVersion` 设 28 可避开分区存储限制。

### 4.4 增量：又一个坑

第一版每次点转换，所有笔记全转一遍，笔记一多就慢。

改成增量时踩了个坑：**一开始用文件修改时间判断，结果全部漏转。**

`/sdcard` 是 FUSE 挂载，**新建笔记的目录 mtime 根本不会更新**——实测一条 18:30 写的笔记，目录 mtime 还是 16:10。

改用 `note.db` 的自增主键：

```java
long lastId = sp.getLong("last_note_id", 0);
if (id <= lastId) { skip++; continue; }        // 跳过已处理
sp.edit().putLong("last_note_id", maxId).apply();
```

现在的交互是：点「转换新增笔记」→ 弹出列表 → 手动勾选 → 转换。

> 为什么不默认全勾？因为有时只想重转某一篇。**默认勾新增，但让人能改。**

---

## 五、接知识库

### 5.1 输出双格式

| 输出                       | 目标应用     | 格式                 |
| ------------------------ | -------- | ------------------ |
| `<库>/_inbox/*.md`        | Obsidian | 带 `#` 标题、`>` 引用块   |
| `/sdcard/X2-Inbox/*.txt` | ima      | 纯文本，去掉 Markdown 语法 |

两份的原因是 ima 的文件选择器有格式白名单：**`.md` 灰色不可选，`.txt` 和 `.png` 正常。**

我一开始以为是权限问题，查了半天存储权限都是 granted。后来做了个对照实验：同目录放一个 `.txt` 进去，立刻变黑可选。

**一个后缀名的差异，排查方向完全不同。**

### 5.2 库必须隔离

最初我的做法是：把设备上的 Obsidian 直接指向正式知识库，这样设备上写的笔记能直接同步进去。

正式库有近 6000 个文件，同步到设备上占 62MB，而且**设备上任何一次误操作——建错文件、删错目录、同步冲突——都会直接污染主库**。

所以我把设备上的主库整个删了，新建专用库 `X2-Vault`：

```
/sdcard/Obsidian/X2-Vault/
├── _inbox/        <- 转换产物
└── .obsidian/     <- Obsidian 自动生成
```

设备上的转换结果全部进 `_inbox`。同步回电脑也只是多一个目录，碰不到主库任何文件。

> **判断：隔离的成本是多一步整理，收益是主库永远安全。** 主库是几年的积累，值得这一道墙。

### 5.3 不保留手写图片

第一版我在 md 里插入了原始笔迹截图。用了一周发现问题：**这些图片占了绝大部分体积，但几乎从不回看。**

因为文字已经识别出来了，图片的唯一价值是"对照原始笔迹"——而这个动作在写完之后就结束了。

所以新版本直接去掉：不复制、不引用。**单篇笔记从几十 MB 降到几 KB。**

需要保留的话，脚本里加几行 `shutil.copy` 并在正文追加 `![[图片名]]` 即可。

### 5.4 离线转写资源的位置

X2 的离线转写要单独下资源包，**不在 `/sdcard`，在 `/data/local/iflytek/`，共 2.1GB**。

```bash
adb shell du -sh /data/local/iflytek/
```

如果录音页提示缺少资源包，路径是：记录页 →「转离线」→「前往处理」→ 自动下载（617MB + 116MB）。

---

## 六、验证清单

| 项        | 命令 / 方法                                       | 期望         |
| -------- | --------------------------------------------- | ---------- |
| 系统包数     | `adb shell pm list packages -s \| wc -l`      | 116        |
| 手写可用     | 写一页 → 点「转文字」                                  | 识别正常       |
| 录音可用     | 录 10 秒 → 点「转写录音」                              | 出文字        |
| 手写转换     | `python3 x2md.py --id <手写ID>`                 | 分行正确、无缩进   |
| 录音转换     | `python3 x2md.py --id <录音ID>`                 | 段落连贯、无碎句   |
| 数据库可读    | `sqlite3 note.db "select count(*) from note"` | 返回条数       |
| Obsidian | 打开 X2-Vault → `_inbox`                        | 文件可见、渲染正常  |
| ima 导入   | 知识库 → 导入 → 选 `X2-Inbox`                       | `.txt` 可选中 |

---

## 七、高频报错

**转换后所有行挤成一段** —— Obsidian 会合并连续行，行间必须留空行（`\n\n`）。

**首行被渲染成代码块** —— `words.json` 的字符数组里可能含空格字符（识别时的分词），拼接后成了行首缩进。每行 `.strip()`。

**文件名里出现 `<font style=...>`** —— `transfer.txt` 残留 HTML 标签，需 `re.sub(r"<[^>]+>", "", s)`。

**录音转出来是一行行碎句** —— 片段拼接时用了换行。录音的 `CONTENT` 是逐句片段，应首尾相接。

**提示"新增 0 篇"但明明写了新笔记** —— 增量判断用了文件 mtime，改用 `note.id`。

---

以前：手写 → 存在设备里 → 要电脑编辑，得导出来、传出来。

现在：手写 / 录音 → 点两下 → md 进 Obsidian、txt 进 ima → **能被检索、能被引用、直接能被 AI 提问**。

**改造给手写本接一条通向知识库的管道**。

这套方法不只适用于 X2。思路是一样的：**先摸清数据结构，再做转换，最后做隔离**。只要底层是 Android，数据要么在文件里（找目录），要么在数据库里（找表）。

讯飞后来的机型原生支持 Markdown 导出了——需求是真的，只是旧机型被放弃。厂商放弃的存量设备，恰恰最适合自己动手：硬件还好用，软件停在原地，这事刚好是 AI 时代最好做的事。

---

*文中脚本为 Python 3 与 Java，无第三方依赖，可直接复制使用。*
