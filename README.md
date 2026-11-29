# zipsa-site

[zipsa.xyz](https://zipsa.xyz) 홈페이지입니다. ZIPSA는 온체인 AI 에이전트의 실행을 인증된 소유자에게 묶고, 한도를 컨트랙트로 강제하는 책임 레이어입니다. 이 저장소는 그 소개 페이지 한 장을 담은 정적 사이트로, 빌드 도구 없이 `public/` 을 그대로 올립니다. 한국어·영어 전환이 들어 있고 서체(Pretendard)는 저장소 안의 파일을 씁니다.

## 로컬에서 보기

```bash
python3 -m http.server 8080 --directory public
```

또는

```bash
npx serve public
```

`_headers` 와 `_redirects` 는 Cloudflare Pages 에서만 적용됩니다.

## Cloudflare Pages 설정

| 항목 | 값 |
|---|---|
| Build command | 비움 (빌드 없음) |
| Build output directory | `public` |
| Production branch | `main` |

## 도메인

- `zipsa.xyz` — 사이트 주소
- `www.zipsa.xyz` — 루트(`zipsa.xyz`)로 리디렉션. `_redirects` 가 아니라 Cloudflare 리디렉션 규칙으로 처리

## 관련 링크

- 라이브 데모: https://demo.zipsa.xyz
- 컨트랙트: https://github.com/nrstyle14/zipsa-contracts
