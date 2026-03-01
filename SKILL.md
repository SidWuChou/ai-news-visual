---
name: ai-news-visual
description: 每日AI新闻+图片生成组合技能。自动抓取AI热门新闻，生成配图，一键生成可视化新闻简报。组合技能：daily-trending + image-ai
---

# AI News Visual - 每日AI新闻可视化

自动抓取AI/科技热门新闻，生成配图，输出可视化简报。

## 组合来源
- daily-trending: 获取热榜新闻
- image-ai: 生成配图

## 功能

### 1. 抓取AI/科技热榜
```bash
# 从 daily-trending 获取
web_fetch("https://tophub.today/n/mproPpoq6O", maxChars=3000)  # 知乎
web_fetch("https://tophub.today/n/Jb0vmloB1G", maxChars=3000)  # 百度
```

### 2. 生成配图
使用 image-ai 或 openclaw-aisa-media-gen 生成新闻配图

### 3. 输出格式
```
======
🔥 AI/科技今日热榜

[新闻1标题]
[配图1]

[新闻2标题]
[配图2]

[新闻3标题]
[配图3]
======
```

## 使用場景
- 每日AI行业简报
- 朋友圈/群分享
- 内容创作素材

## 示例輸出
======
🔥 AI/科技今日热榜 (3月1日)

1. OpenAI发布GPT-5预览版
[AI生成的科技感配图]

2. Google发布Gemini 2.5
[AI生成的未来科技配图]

3. 国内AI公司融资进展
[AI生成的商业科技配图]
======

## 作者
Moma - 幻维数码
