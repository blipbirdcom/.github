<p align="center">
  <a href="https://blipbird.com/ja">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/blipbirdcom/.github/main/profile/assets/blipbird-logo-white.svg">
      <img src="https://raw.githubusercontent.com/blipbirdcom/.github/main/profile/assets/blipbird-logo.svg" width="204" alt="Blipbird">
    </picture>
  </a>
</p>

<p align="center">
  REST APIやMCPでXの公開投稿、プロフィール、トレンドを検索。<br>
  取得件数に応じて課金。リクエストの失敗時や検索結果が0件の場合は無料です。
</p>

<p align="center">
  <strong><a href="https://blipbird.com/dashboard/keys">APIキーを取得</a></strong> ·
  <a href="https://blipbird.com/ja/twitterapi-io-alternative">移行ガイド</a> ·
  <a href="https://blipbird.com/ja/docs">ドキュメント</a> ·
  <a href="https://blipbird.com/ja/pricing#plans">料金</a>
</p>

<p align="center">
  <a href="https://github.com/blipbirdcom">English</a> ·
  <a href="https://github.com/blipbirdcom/.github/blob/main/profile/README.zh-CN.md">简体中文</a> ·
  <a href="https://github.com/blipbirdcom/.github/blob/main/profile/README.pt-BR.md">Português (Brasil)</a> ·
  <strong>日本語</strong> ·
  <a href="https://github.com/blipbirdcom/.github/blob/main/profile/README.ko.md">한국어</a>
</p>

## TwitterAPI.io互換API

**ホストとキーを変えるだけで、今のコードを使えます。** Blipbirdは高度な検索、プロフィール取得、返信の取得など、[TwitterAPI.ioの全42エンドポイントのうち30件](https://blipbird.com/ja/docs/twitterapi-io#served)に対応しています。

```diff
- https://api.twitterapi.io
+ https://api.blipbird.com
```

`x-api-key`ヘッダーにBlipbirdのキーを指定します。パス、パラメーター、JSONを読み取る処理はそのまま使えます。[未対応の12件](https://blipbird.com/ja/docs/twitterapi-io#unserved)は`501`を返し、料金はかかりません。

> **[月払いは初月、年払いは初年度が50%オフ](https://blipbird.com/ja/pricing#plans)**<br>
> 2027年1月17日（UTC）まで。各組織の初回契約が対象です。更新と追加チャージには通常料金が適用されます。

### コーディングエージェントで移行する

プロジェクトを開き、次の[移行手順](https://blipbird.com/twitterapi-io-alternative/SKILL.md)をエージェントに渡してください。

```text
以下の手順に従って、このプロジェクトをTwitterAPI.ioからBlipbirdに移行してください。
https://blipbird.com/twitterapi-io-alternative/SKILL.md
```

変更内容と対応が必要な呼び出しを確認します。キーはローカルの環境変数に保存し、チャットには貼り付けないでください。

### プロフィール取得を無料で試す

[テストキーを作成](https://blipbird.com/dashboard/keys)し、環境変数`BLIPBIRD_API_KEY`に設定します。テストキーではサンプルデータが無料で返ります。

```bash
curl -fsS 'https://api.blipbird.com/twitter/user/info?userName=made_up_studio' \
  -H "x-api-key: $BLIPBIRD_API_KEY"
```

レスポンスの`data.userName`を確認してください。実際のプロフィールを取得するには本番用キーに切り替えます。新規登録で**1米ドル分の無料クレジット**が付きます。カード登録は不要です。

## 新しく連携を始めるには

- **REST** · [Xの投稿を検索](https://blipbird.com/ja/docs/x/search-posts)するか、[OpenAPI仕様書をダウンロード](https://blipbird.com/openapi.json)できます。
- **MCP** · [MCPクライアント](https://blipbird.com/ja/docs/mcp)に`https://blipbird.com/mcp`を追加し、OAuthでログインします。
- **サポート** · [更新履歴](https://blipbird.com/ja/changelog)をご覧いただくか、[お問い合わせ](https://blipbird.com/ja/contact)ください。
