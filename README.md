# ことばの部屋 · 日语学习网站初版 26.12.5

六个纯静态页面，直接由设计稿的 HTML / CSS 落地，无框架、无构建步骤。页面里的交互使用原生 JavaScript。

## 运行

在这个目录打开终端：

```powershell
python -m http.server 4175
```

浏览器访问：

```text
http://127.0.0.1:4175/index.html
```

也可以直接双击 HTML 文件打开；但云同步、字体与部分浏览器存储行为在 `file://` 下可能受限，推荐用本地服务器。

## 页面

| 页面 | 文件 | 说明 |
| --- | --- | --- |
| 首页 | `index.html` | 今日问候、四个学习入口、网页收集书签墙 |
| 课程学习 | `study.html` | 课程文件夹、B 站视频、每个视频独立便签 |
| 笔记库 | `notebook.html` | 飞书式文件夹 + 笔记列表 + 富文本编辑器 |
| 阅读与词典 | `notes.html` | 书架、阅读、Jotoba / MyMemory 在线查词、生词本 |
| 语法整理 | `grammar.html` | 语法大纲、筛选、添加语法、每条语法的「我的理解」 |
| 日语歌学习 | `songs.html` | 音频 IndexedDB、歌词、手动打轴、逐句循环、变速 |

## 云同步

页面右上角「云同步」：

1. 输入 GitHub Token（保存在本机 `localStorage`，不写进代码）；
2. 保存后会读取仓库 `lotus-sketch/lotus-sketch.github.io` 的 `sync/data.json`；
3. 文件不存在时返回 404，不报错；第一次上传会不带 `sha` 创建；
4. 文件已存在时先 GET 当前 `sha`，再带 `sha` PUT；
5. 冲突时提示「云端数据已更新，请先拉取再上传」。

Token 需要只允许该仓库 `Contents` 读写的细粒度权限。不要在公共电脑保存。

## 数据

- 笔记库：`localStorage` → `kotoba.notebook.v1`
- 视频便签：`localStorage` → `kotoba.course.videoNotes`
- 语法：`localStorage` → `my_grammar_data`
- 书签：`localStorage` → `my_web_collections`
- 云同步开关 / Token / 基线：`localStorage` → `kotoba.cloud.*`
- 日语歌音频：IndexedDB → `kotoba-song-db`

## 目录

```text
index.html
study.html
notebook.html
notes.html
grammar.html
songs.html
README.md
```
