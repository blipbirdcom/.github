# Blipbird developer resources

Blipbird gives developers and AI agents access to public X posts, profiles, replies, followers and trends through REST and MCP.

[GitHub profile](https://github.com/blipbirdcom) · [API docs](https://blipbird.com/docs) · [Changelog](https://blipbird.com/changelog) · [Support](https://blipbird.com/contact)

## Start here

| I want to… | Where to start |
| --- | --- |
| Move an existing TwitterAPI.io integration | [Check endpoint coverage](https://blipbird.com/docs/twitterapi-io#served) and follow the [migration guide](https://blipbird.com/twitterapi-io-alternative). |
| Build a new X integration | Browse the [REST endpoints](https://blipbird.com/docs/x) or download the [OpenAPI spec](https://blipbird.com/openapi.json). |
| Connect an AI agent | Add `https://blipbird.com/mcp` to your [MCP client](https://blipbird.com/docs/mcp) and sign in. |
| Estimate usage costs | Check [rates per result](https://blipbird.com/pricing) and [spending limits](https://blipbird.com/docs/billing). |

## Search X posts with a test key

[Create a test key](https://blipbird.com/dashboard/keys) and set it locally as `BLIPBIRD_API_KEY`. Test keys return sample data for free.

```bash
curl -fsS 'https://api.blipbird.com/v1/x/search/posts?q=speckled+glaze' \
  -H "Authorization: Bearer ${BLIPBIRD_API_KEY:?Set BLIPBIRD_API_KEY first}"
```

Check the posts, pagination cursor and `usage` in the response. Switch to a live key when you're ready to query real posts.

## About this repository

GitHub displays [profile/README.md](profile/README.md) on the Blipbird organization page. Read the same guide in [简体中文](profile/README.zh-CN.md), [Português (Brasil)](profile/README.pt-BR.md), [日本語](profile/README.ja.md) or [한국어](profile/README.ko.md).

For help with a request, [contact support](https://blipbird.com/contact) with the HTTP method, path, status code and a redacted example. Keep API keys and authorization headers private.
