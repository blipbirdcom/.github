<p align="center">
  <a href="https://blipbird.com/pt-BR">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/blipbirdcom/.github/main/profile/assets/blipbird-logo-white.svg">
      <img src="https://raw.githubusercontent.com/blipbirdcom/.github/main/profile/assets/blipbird-logo.svg" width="204" alt="Blipbird">
    </picture>
  </a>
</p>

<p align="center">
  Consulte posts públicos, perfis e tendências do X via REST ou MCP.<br>
  Pague por resultado. Falhas e consultas sem resultados são grátis.
</p>

<p align="center">
  <strong><a href="https://blipbird.com/dashboard/keys">Obter chave de API</a></strong> ·
  <a href="https://blipbird.com/pt-BR/twitterapi-io-alternative">Guia de migração</a> ·
  <a href="https://blipbird.com/pt-BR/docs">Documentação</a> ·
  <a href="https://blipbird.com/pt-BR/pricing#plans">Preços</a>
</p>

<p align="center">
  <a href="https://github.com/blipbirdcom">English</a> ·
  <a href="https://github.com/blipbirdcom/.github/blob/main/profile/README.zh-CN.md">简体中文</a> ·
  <strong>Português (Brasil)</strong> ·
  <a href="https://github.com/blipbirdcom/.github/blob/main/profile/README.ja.md">日本語</a> ·
  <a href="https://github.com/blipbirdcom/.github/blob/main/profile/README.ko.md">한국어</a>
</p>

## Compatível com o TwitterAPI.io

**Mantenha seu código. Troque só o host e a chave.** O Blipbird aceita [30 dos 42 endpoints do TwitterAPI.io](https://blipbird.com/pt-BR/docs/twitterapi-io#served), incluindo busca avançada, consulta de perfis e respostas a posts.

```diff
- https://api.twitterapi.io
+ https://api.blipbird.com
```

Envie a chave do Blipbird no cabeçalho `x-api-key`. Os caminhos, os parâmetros e o código que lê o JSON continuam iguais. Os [12 endpoints sem suporte](https://blipbird.com/pt-BR/docs/twitterapi-io#unserved) retornam `501` sem custo.

> **[50% de desconto no primeiro mês ou no primeiro ano](https://blipbird.com/pt-BR/pricing#plans)**<br>
> Válido até 17 de janeiro de 2027 (UTC) na primeira assinatura de cada organização. Renovações e recargas seguem o preço normal.

### Migre com um agente de programação

Abra o projeto e cole esta [instrução de migração](https://blipbird.com/twitterapi-io-alternative/SKILL.md) no chat do agente.

```text
Migre este projeto do TwitterAPI.io para o Blipbird seguindo as instruções em
https://blipbird.com/twitterapi-io-alternative/SKILL.md
```

Revise as alterações e as chamadas que ainda precisam de ajustes. Guarde a chave em uma variável de ambiente local. Não a cole no chat.

### Teste a consulta de um perfil gratuitamente

[Crie uma chave de teste](https://blipbird.com/dashboard/keys) e salve-a na variável `BLIPBIRD_API_KEY`. Com ela, você recebe dados de exemplo sem custo.

```bash
curl -fsS 'https://api.blipbird.com/twitter/user/info?userName=made_up_studio' \
  -H "x-api-key: $BLIPBIRD_API_KEY"
```

Confira o campo `data.userName` na resposta. Para consultar perfis reais, use uma chave de produção. Novas contas recebem **US$ 1 de crédito grátis**, sem precisar de cartão.

## Começando uma integração do zero?

- **REST** · [Busque posts no X](https://blipbird.com/pt-BR/docs/x/search-posts) ou [baixe a especificação OpenAPI](https://blipbird.com/openapi.json).
- **MCP** · Adicione `https://blipbird.com/mcp` ao seu [cliente MCP](https://blipbird.com/pt-BR/docs/mcp) e entre com OAuth.
- **Suporte** · [Confira as novidades](https://blipbird.com/pt-BR/changelog) ou [fale com a equipe](https://blipbird.com/pt-BR/contact).
