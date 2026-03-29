# X Content Research Workflow

面向 OpenClaw 的 X/Twitter 内容研究工作流，优先走**免费 / 低成本**方案。

## Goals

- 免费优先抓取与阅读 X/Twitter 内容
- 避免 xAI / Grok 额度依赖
- 支持研究、灵感收集、帖子精读、后续沉淀到知识库

## Recommended Stack

### 1) xpull
用于：
- 拉取单条 tweet / thread / article / replies
- 默认免费主路线：FxTwitter API
- Grok 仅作付费 fallback

核心脚本：
- `node C:\Users\Administrator\.openclaw\workspace\skills\xpull\scripts\fx-fetch.mjs "<x-url>"`
- `node C:\Users\Administrator\.openclaw\workspace\skills\xpull\scripts\fx-fetch.mjs "<x-url>" --thread`

### 2) browser-read-x
用于：
- 读取已经在浏览器中打开的 X 页面正文
- 适合登录态、精读、总结、翻译

### 3) OpenClaw browser tool
用于：
- 打开 X 页面
- 保留真实浏览器登录态
- 配合 browser-read-x 做网页精读

## Free-first Workflow

1. 用户提供 X 链接，或先在浏览器里打开目标帖子 / 线程
2. 优先用 `xpull` 拉内容
3. 如果需要登录态精读或页面上下文，用 `browser-read-x`
4. 再做总结、翻译、选题提炼、知识沉淀

## Notes

- `search-x` 已装，但当前 xAI team 没有 credits / licenses，暂不作为主线
- 后续如果要做发帖 / 运营，再单独接入对应 skill

## Repository Purpose

这个仓库专注于：
- X/Twitter 内容采集
- 免费优先研究工作流
- 与 OpenClaw 的浏览器 / 技能协同

## Status

- [x] `xpull` 已安装
- [ ] `browser-read-x` 安装中/待确认
- [ ] 补充实际测试脚本与示例
