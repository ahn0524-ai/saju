# saju-api Worker

사주 앱(`index.html`)의 AI 풀이와 대화 요청을 받아 Claude API로 전달하는 Cloudflare Worker입니다.
`saju-api.js`가 배포할 코드 전체입니다. 이 저장소에 올려 두기만 해서는 반영되지 않고, Cloudflare에 직접 배포해야 합니다.

## 배포 순서 (Cloudflare 대시보드)

1. Cloudflare 대시보드 → **Workers & Pages** → `saju-api` 선택
2. **코드 편집(Edit code)** → 기존 코드를 전부 지우고 `saju-api.js` 내용을 붙여 넣기 → **배포(Deploy)**
3. 브라우저에서 Worker 주소를 열어 `"version":"v11.0.0"` 과 `"hasKey":true` 가 보이면 배포된 것입니다.
4. 앱을 열어 풀이가 나오는지 확인합니다.

API 키(`ANTHROPIC_KEY`)는 기존에 등록한 값을 그대로 씁니다. 새로 넣을 필요가 없습니다.

## 설정값 (Settings → Variables and Secrets)

| 이름 | 필수 | 설명 |
|---|---|---|
| `ANTHROPIC_KEY` | 필수 (Secret) | Anthropic API 키 |
| `ALLOWED_ORIGINS` | 선택 | 이 서버를 쓸 수 있는 사이트 주소를 더함. 쉼표로 여러 개. 예: `https://example.com`. `https://ahn0524-ai.github.io` 는 항상 허용 |
| `MODEL` | 선택 | 사용할 모델. 비우면 `claude-sonnet-5-6`. `output_config.effort` 를 받는 모델이어야 함 |
| `EFFORT` | 선택 | `low` / `medium` / `high`. 비우면 `medium`. `high` 는 더 느리고 비용이 늘며, 80초 안에 끝나지 않으면 시간 초과가 날 수 있음 |

앱을 다른 주소(자체 도메인 등)에서 열면 풀이 카드에 "이 주소에서는 풀이 서버를 쓸 수 없어요"라는 안내와 함께
추가해야 할 주소가 표시됩니다. 그 주소를 `ALLOWED_ORIGINS`에 넣으면 됩니다.
`index.html` 파일을 컴퓨터에서 직접 열어서는 풀이를 받을 수 없습니다. 배포된 사이트 주소로 열어야 합니다.

## 알아 둘 점

- 허용 주소 확인은 브라우저 기준의 1차 거름망입니다. 브라우저가 아닌 프로그램은 주소를 꾸며 보낼 수 있어서,
  남용을 막으려면 호출 수 제한(Cloudflare Rate Limiting)이나 Turnstile을 따로 걸어야 합니다. 아직 걸려 있지 않습니다.
- 안전 분류기가 요청을 거절했을 때 대체 모델로 한 번 더 처리하는 옵션(`fallbacks`)을 켜 두었습니다.
  이 옵션을 받지 않는 모델이나 계정에서는 자동으로 빼고 다시 보냅니다.
- 오류의 자세한 내용은 응답에 싣지 않고 Worker 로그(대시보드의 Logs)에만 남깁니다.
  답변 거절이나 빈 응답도 원인(중단 사유, 사용량)을 로그에 남깁니다.
- 예전 화면(v10.1)이 보내는 요청도 새 Worker가 받습니다. **Worker를 먼저 배포하세요.**
  화면(`index.html`)만 먼저 반영되면 Worker를 바꿀 때까지 풀이가 나오지 않습니다.
- 결제 문제나 월 사용 한도에 걸리면 화면에 "결제 설정에 문제가 있어요"라고 나옵니다. Anthropic 콘솔에서 확인하세요.
