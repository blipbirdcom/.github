<p align="center">
  <a href="https://blipbird.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/blipbirdcom/.github/main/profile/assets/blipbird-logo-white.svg">
      <img src="https://raw.githubusercontent.com/blipbirdcom/.github/main/profile/assets/blipbird-logo.svg" width="204" alt="Blipbird">
    </picture>
  </a>
</p>

<p align="center">
  Search public X posts, profiles and trends via REST or MCP.<br>
  Pay per result. Failed and empty requests are free.
</p>

<p align="center">
  <strong><a href="https://blipbird.com/dashboard/keys">Get an API key</a></strong> ·
  <a href="https://blipbird.com/twitterapi-io-alternative">Migration guide</a> ·
  <a href="https://blipbird.com/docs">Docs</a> ·
  <a href="https://blipbird.com/pricing#plans">Pricing</a>
</p>

<p align="center">
  <strong>English</strong> ·
  <a href="https://github.com/blipbirdcom/.github/blob/main/profile/README.zh-CN.md">简体中文</a> ·
  <a href="https://github.com/blipbirdcom/.github/blob/main/profile/README.pt-BR.md">Português (Brasil)</a> ·
  <a href="https://github.com/blipbirdcom/.github/blob/main/profile/README.ja.md">日本語</a> ·
  <a href="https://github.com/blipbirdcom/.github/blob/main/profile/README.ko.md">한국어</a>
</p>

## Compatible with TwitterAPI.io

**Keep your code. Just change the host and key.** Blipbird supports [30 of 42 TwitterAPI.io endpoints](https://blipbird.com/docs/twitterapi-io#served), including advanced search, profile lookups and replies.

```diff
- https://api.twitterapi.io
+ https://api.blipbird.com
```

Send your Blipbird key in `x-api-key`. Keep the same paths, parameters and JSON parsing. The [12 unsupported endpoints](https://blipbird.com/docs/twitterapi-io#unserved) return `501` at no charge.

> **[50% off your first month or first year](https://blipbird.com/pricing#plans)**<br>
> Valid through January 17, 2027 (UTC) for each organization’s first subscription. Renewals and top-ups are full price.

### Migrate with a coding agent

Open your project and paste this [migration prompt](https://blipbird.com/twitterapi-io-alternative/SKILL.md) into your agent.

```text
Move this project from TwitterAPI.io to Blipbird following the steps at
https://blipbird.com/twitterapi-io-alternative/SKILL.md
```

Review the changes and check which calls still need attention. Keep your key in the local environment and out of chat.

### Test a profile lookup for free

[Create a test key](https://blipbird.com/dashboard/keys) and set it as `BLIPBIRD_API_KEY`. Test keys return sample data for free.

```bash
curl -fsS 'https://api.blipbird.com/twitter/user/info?userName=made_up_studio' \
  -H "x-api-key: $BLIPBIRD_API_KEY"
```

Look for `data.userName` in the response. Use a live key for real profiles. New accounts get **$1 in free credit** with no card required.

## Building a new integration?

- **REST** · [Search X posts](https://blipbird.com/docs/x/search-posts) or [download the OpenAPI spec](https://blipbird.com/openapi.json).
- **MCP** · Add `https://blipbird.com/mcp` to your [MCP client](https://blipbird.com/docs/mcp) and sign in with OAuth.
- **Support** · [See what changed](https://blipbird.com/changelog) or [contact the team](https://blipbird.com/contact).
