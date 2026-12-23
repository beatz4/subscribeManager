# Subscribe Manager

구독 서비스와 결제 금액을 관리하는 웹앱입니다. https://subscribe-mng.com/

- 서버와 로그인이 없습니다. 구독 목록은 각 사용자의 브라우저(`localStorage`)에만 저장됩니다.
- 다른 기기로 옮길 때는 **내보내기**로 받은 JSON 파일을 **가져오기**로 불러옵니다.
- 브라우저의 사이트 데이터를 지우면 목록도 사라지므로, 필요하면 파일로 백업하세요.

## 구조

- `public/index.html`: 앱 전체(HTML, CSS, JavaScript)
- `wrangler.toml`: Cloudflare Pages 설정

## 로컬 실행

```bash
npx wrangler pages dev
```

## 금액 계산

연간 금액은 결제 주기별 횟수(월간 12회, 연간 1회, 주간 52회)로 계산하고, 월간 금액은 연간 금액을 12로 나눕니다. 비활성 구독은 제외합니다.
