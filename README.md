# 内部 PTE 练习

大骐英语内部使用的 PTE 题型练习站。纯静态，无需构建工具，可直接部署到 GitHub Pages。

## 在线访问

部署后地址：https://louisliu1205.github.io/pte-practice/

## 本地预览

```bash
cd /Users/liuruiqi/pte-practice
python3 -m http.server 8090
```

然后浏览器访问 http://localhost:8090

## 当前题型

| 题型 | 入口 | 说明 |
|------|------|------|
| HIW | [hiw.html](hiw.html) | 边听边读，听到与屏幕不一致的词点出来。卡拉OK 跟读 + 自动判分 |

## HIW 数据结构

`hiw_data.json` — 数组，每条一个题目：

```json
{
  "id": 77,
  "title": "#9 HIW",
  "audio": "hiw_77.mp3",
  "difficulty": null,
  "words": [
    { "i": 0, "shown": "What's", "audio": "What's", "s": 0.32, "e": 0.6, "m": false },
    { "i": 57, "shown": "capital", "audio": "Agricultural", "s": 14.52, "e": 15.09, "m": true }
  ]
}
```

字段含义：
- `i` — 词在文章中的顺序索引
- `shown` — 屏幕上显示的词（`m=true` 时是被替换过的"错词"）
- `audio` — 音频里实际朗读的词（即原文正确的词）
- `s`, `e` — 该词在音频里的起止秒（卡拉OK高亮用）
- `m` — `isModified`，屏幕 `shown` 与音频 `audio` 是否不同。学生该点的就是 `m=true` 的词

音频文件统一放 `audio/hiw_<id>.mp3`。
