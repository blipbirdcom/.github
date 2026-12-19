<p align="center">
  <a href="https://blipbird.com/zh">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/blipbirdcom/.github/main/profile/assets/blipbird-logo-white.svg">
      <img src="https://raw.githubusercontent.com/blipbirdcom/.github/main/profile/assets/blipbird-logo.svg" width="204" alt="Blipbird">
    </picture>
  </a>
</p>

<p align="center">
  用 REST API 或 MCP 查询 X 公开帖子、用户资料和趋势。<br>
  按结果计费，请求失败或没有结果，不收费。
</p>

<p align="center">
  <strong><a href="https://blipbird.com/dashboard/keys">获取 API 密钥</a></strong> ·
  <a href="https://blipbird.com/zh/twitterapi-io-alternative">迁移指南</a> ·
  <a href="https://blipbird.com/zh/docs">开发文档</a> ·
  <a href="https://blipbird.com/zh/pricing#plans">查看套餐</a>
</p>

<p align="center">
  <a href="https://github.com/blipbirdcom">English</a> ·
  <strong>简体中文</strong> ·
  <a href="https://github.com/blipbirdcom/.github/blob/main/profile/README.pt-BR.md">Português (Brasil)</a> ·
  <a href="https://github.com/blipbirdcom/.github/blob/main/profile/README.ja.md">日本語</a> ·
  <a href="https://github.com/blipbirdcom/.github/blob/main/profile/README.ko.md">한국어</a>
</p>

## 兼容 TwitterAPI.io，沿用原有代码

**只需更换域名和密钥。** Blipbird 已兼容 TwitterAPI.io 的 [30/42 个接口](https://blipbird.com/zh/docs/twitterapi-io#served)，包括高级搜索、用户资料查询和帖子回复。

```diff
- https://api.twitterapi.io
+ https://api.blipbird.com
```

在 `x-api-key` 请求头中填入 Blipbird 密钥。请求路径、参数和解析 JSON 的代码都可以保留。[暂未兼容的 12 个接口](https://blipbird.com/zh/docs/twitterapi-io#unserved)会返回 `501`，不扣费。

> **[订阅首月或首年享 5 折](https://blipbird.com/zh/pricing#plans)**<br>
> 活动截至 2027 年 1 月 17 日（UTC，含当日），每个组织仅限首次订阅。续订和充值按原价计费。

### 用编程助手迁移

在项目中打开编程助手，复制并粘贴这段[迁移指令](https://blipbird.com/twitterapi-io-alternative/SKILL.md)。

```text
请按 https://blipbird.com/twitterapi-io-alternative/SKILL.md 中的步骤，
把这个项目从 TwitterAPI.io 迁移到 Blipbird。
```

检查助手修改的代码和列出的未兼容接口。密钥保存在本地环境变量里，不要粘贴到对话中。

### 免费测试用户资料查询

[创建测试密钥](https://blipbird.com/dashboard/keys)，并将其保存到环境变量 `BLIPBIRD_API_KEY`。测试密钥返回模拟数据，不消耗额度。

```bash
curl -fsS 'https://api.blipbird.com/twitter/user/info?userName=made_up_studio' \
  -H "x-api-key: $BLIPBIRD_API_KEY"
```

检查响应中的 `data.userName` 字段。查询真实用户资料时，换用正式密钥。新账号注册即送 **1 美元额度**，无需绑卡。

## 从零开始接入

- **REST** · [搜索 X 帖子](https://blipbird.com/zh/docs/x/search-posts)或[下载 OpenAPI 规范](https://blipbird.com/openapi.json)。
- **MCP** · 在 [MCP 客户端](https://blipbird.com/zh/docs/mcp)中添加 `https://blipbird.com/mcp`，通过 OAuth 登录。
- **支持** · 查看[更新日志](https://blipbird.com/zh/changelog)或[联系团队](https://blipbird.com/zh/contact)。
