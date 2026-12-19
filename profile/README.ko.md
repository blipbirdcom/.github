<p align="center">
  <a href="https://blipbird.com/ko">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/blipbirdcom/.github/main/profile/assets/blipbird-logo-white.svg">
      <img src="https://raw.githubusercontent.com/blipbirdcom/.github/main/profile/assets/blipbird-logo.svg" width="204" alt="Blipbird">
    </picture>
  </a>
</p>

<p align="center">
  REST API 또는 MCP로 X의 공개 게시물, 프로필, 트렌드를 조회하세요.<br>
  결과 건수만큼만 과금합니다. 요청이 실패하거나 결과가 없으면 무료입니다.
</p>

<p align="center">
  <strong><a href="https://blipbird.com/dashboard/keys">API 키 받기</a></strong> ·
  <a href="https://blipbird.com/ko/twitterapi-io-alternative">이전 가이드</a> ·
  <a href="https://blipbird.com/ko/docs">개발 문서</a> ·
  <a href="https://blipbird.com/ko/pricing#plans">요금제</a>
</p>

<p align="center">
  <a href="https://github.com/blipbirdcom">English</a> ·
  <a href="https://github.com/blipbirdcom/.github/blob/main/profile/README.zh-CN.md">简体中文</a> ·
  <a href="https://github.com/blipbirdcom/.github/blob/main/profile/README.pt-BR.md">Português (Brasil)</a> ·
  <a href="https://github.com/blipbirdcom/.github/blob/main/profile/README.ja.md">日本語</a> ·
  <strong>한국어</strong>
</p>

## TwitterAPI.io 호환 API

**호스트와 키만 바꾸세요. 기존 코드를 그대로 쓸 수 있습니다.** Blipbird는 고급 검색, 프로필 조회, 답글 조회 등 [TwitterAPI.io 엔드포인트 42개 중 30개](https://blipbird.com/ko/docs/twitterapi-io#served)를 지원합니다.

```diff
- https://api.twitterapi.io
+ https://api.blipbird.com
```

`x-api-key` 헤더에 Blipbird 키를 넣으세요. 경로, 매개변수, JSON 처리 코드는 그대로 유지됩니다. [지원하지 않는 엔드포인트 12개](https://blipbird.com/ko/docs/twitterapi-io#unserved)는 `501`을 반환하며 요금이 부과되지 않습니다.

> **[월간 구독은 첫 달, 연간 구독은 첫해 50% 할인](https://blipbird.com/ko/pricing#plans)**<br>
> 2027년 1월 17일(UTC)까지 조직별 첫 구독에 적용됩니다. 갱신과 추가 충전은 정상가입니다.

### 코딩 에이전트로 이전하기

프로젝트를 열고 에이전트 채팅창에 다음 [이전 지침](https://blipbird.com/twitterapi-io-alternative/SKILL.md)을 붙여넣으세요.

```text
아래 절차에 따라 이 프로젝트를 TwitterAPI.io에서 Blipbird로 이전해 주세요.
https://blipbird.com/twitterapi-io-alternative/SKILL.md
```

변경된 코드와 추가 조치가 필요한 호출을 확인하세요. 키는 로컬 환경 변수에 저장하고 채팅창에 붙여넣지 마세요.

### 프로필 조회 무료로 테스트하기

[테스트 키를 발급](https://blipbird.com/dashboard/keys)하고 환경 변수 `BLIPBIRD_API_KEY`에 저장하세요. 테스트 키로 샘플 데이터를 무료로 받을 수 있습니다.

```bash
curl -fsS 'https://api.blipbird.com/twitter/user/info?userName=made_up_studio' \
  -H "x-api-key: $BLIPBIRD_API_KEY"
```

응답에서 `data.userName`을 확인하세요. 실제 프로필을 조회하려면 운영 키로 바꾸세요. 신규 계정에는 카드 등록 없이 **무료 크레딧 1달러**가 제공됩니다.

## 새로 연동하시나요?

- **REST** · [X 게시물 검색](https://blipbird.com/ko/docs/x/search-posts)을 시작하거나 [OpenAPI 명세를 다운로드](https://blipbird.com/openapi.json)하세요.
- **MCP** · [MCP 클라이언트](https://blipbird.com/ko/docs/mcp)에 `https://blipbird.com/mcp`를 추가하고 OAuth로 로그인하세요.
- **지원** · [업데이트 내역](https://blipbird.com/ko/changelog)을 확인하거나 [팀에 문의](https://blipbird.com/ko/contact)하세요.
