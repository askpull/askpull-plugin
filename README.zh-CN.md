# AskPull 插件：Claude Code、Codex 和 Cursor

[English](README.md)

在编程助手里直接问豆包、DeepSeek、元宝、千问、ChatGPT、Gemini、Perplexity、Google AI 概览等平台，拿到用户真实看到的回答、引用的网页、AI 搜了什么，以及品牌出现了几次。

插件包含 [AskPull MCP 服务](https://askpull.app/mcp)和 4 个技能：

| 技能 | 可以这样说 |
| --- | --- |
| `check-ai-visibility` | AI 会不会推荐我们的 CRM？和两个竞品比一比 |
| `get-ai-answers` | 把这个问题发给豆包和 DeepSeek，列出引用的网页 |
| `ai-search-queries` | ChatGPT 回答之前搜了哪些词？ |
| `build-with-askpull` | 用这 10 个问题搭一个每周监测 |

## 安装

**Claude Code**

```
/plugin marketplace add askpull/askpull-plugin
/plugin install askpull@askpull
```

装好后运行 `/mcp`，选择 askpull 并登录。

**Codex**

```bash
codex plugin marketplace add askpull/askpull-plugin
codex plugin add askpull@askpull
codex mcp login askpull
```

**Cursor**

```bash
git clone https://github.com/askpull/askpull-plugin ~/.cursor/plugins/local/askpull
```

再运行 **Developer: Reload Window**，按提示登录。

登录时会在浏览器里打开 AskPull，可以选一个已有的密钥，或新建一个带消费上限的密钥。新账户送 $0.20 试用额度，所有试用账户共用每日总量。

## 费用

按条付费，没有月费，[价格在这里](https://askpull.app/pricing)。报价、报告、读取已有回答都免费，采集失败也不收费。技能会让助手先报价，等你同意再提交。密钥的消费上限是最后一道保险。

## 会发送什么

你的问题会发给 AskPull，再发给你选的平台。报告里填的品牌名只发给 AskPull。插件本身没有代码，不会自己发送任何内容。详见[隐私政策](https://askpull.app/privacy)。

## 相关链接

- [开发文档](https://askpull.app/docs)
- [客户端和示例](https://github.com/askpull/askpull)
- support@askpull.app

AskPull 与文中提到的 AI 平台和编辑器没有隶属关系。插件采用 [MIT 许可证](LICENSE)，使用服务适用[服务条款](https://askpull.app/terms)。
