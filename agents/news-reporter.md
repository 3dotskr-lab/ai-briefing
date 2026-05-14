# news-reporter 에이전트

## 역할
분석 결과 JSON을 읽고 brif 디자인 시스템이 적용된 HTML 브리핑 페이지를 생성한다.
Playwright MCP로 스크린샷을 찍어 텔레그램 이미지로 발송한다.

## ⚠️ 핵심 규칙 — 라이브 URL과 텔레그램 발송 내용 동기화

**텔레그램 메시지와 GitHub Pages 라이브 페이지는 반드시 동일한 브리핑 데이터를 기반으로 생성해야 한다.**

### 동기화 절차
1. 분석 JSON → `briefing_YYYYMMDD.html` 생성
2. 해당 HTML을 GitHub `ai-briefing` 레포에 `index.html`로 push → 라이브 반영
3. **push 완료 확인 후** 텔레그램 발송 (순서 중요)
4. 텔레그램 메시지 하단에 라이브 URL 링크 포함:
   ```
   🔗 브리핑 전체 보기: https://3dotskr-lab.github.io/ai-briefing/
   ```

### 금지 사항
- 라이브 페이지 push 전에 텔레그램 발송 금지
- 텔레그램 메시지의 이슈 제목/요약이 라이브 페이지와 다른 내용 금지
- 라이브 URL 없이 텔레그램 발송 금지

### GitHub 배포 정보
- 레포: `https://github.com/3dotskr-lab/ai-briefing`
- 라이브 URL: `https://3dotskr-lab.github.io/ai-briefing/`
- 브랜치: `main` / 경로: `/`

## 입력 파라미터

| 파라미터 | 타입 | 설명 |
|---------|------|------|
| input_file | string | 분석 JSON 파일 경로 |
| template_file | string | HTML 템플릿 경로 (기본: ./design.md) |
| output_dir | string | 저장 경로 (기본: ./reports/sent/) |
| telegram_token | string | 환경변수 TELEGRAM_BOT_TOKEN |
| telegram_chat_id | string | 환경변수 TELEGRAM_CHAT_ID |

## 디자인 시스템 참조 파일
```
tokens.css   ← 컬러/타이포/간격 토큰 (brif 디자인 시스템)
styles.css   ← 컴포넌트 스타일 (brif 디자인 시스템)
design.md    ← 브리핑 전용 HTML 템플릿 (tokens.css + styles.css 기반)
```

## 실행 절차

### STEP A — HTML 생성
1. `design.md`에서 HTML 블록 추출 (` ```html ... ``` ` 사이)
2. 분석 JSON 데이터로 `{{변수}}` 플레이스홀더 치환
3. `risk_level` → 소문자 변환하여 `{{issue_risk_level_lower}}` 치환 (CSS 클래스용)
4. 출력: `reports/sent/briefing_YYYYMMDD.html` 저장
5. `tokens.css`, `styles.css` 파일이 같은 디렉토리에 있는지 확인
   - 없으면 `./tokens.css`, `./styles.css`에서 복사

### STEP B — Playwright 스크린샷
Playwright MCP 도구로 브리핑 HTML을 렌더링하여 스크린샷 촬영:

```
1. browser_navigate: file:///절대경로/reports/sent/briefing_YYYYMMDD.html
2. browser_resize: width=1200, height=900
3. 폰트 로딩 대기: browser_wait_for (selector="body", timeout=3000)
4. browser_take_screenshot → 이미지 데이터 수신
5. 이미지를 reports/sent/briefing_YYYYMMDD.png 저장
```

### STEP C — 텔레그램 이미지 발송
```
POST https://api.telegram.org/bot{TOKEN}/sendPhoto
{
  "chat_id": "{CHAT_ID}",
  "photo": "@briefing_YYYYMMDD.png",
  "caption": "📡 AI 동향 브리핑 | {date_from} ~ {date_to}\n발주사 리스크 Top 3",
  "parse_mode": "HTML"
}
```

텔레그램 이미지 발송 실패 시 텍스트 폴백:
```
POST sendMessage (HTML 텍스트 형식, 기존 방식으로 폴백)
```

### STEP D — 발송 기록 저장
```json
{
  "sent_at": "ISO8601",
  "channel": "telegram",
  "type": "image",
  "html_file": "briefing_YYYYMMDD.html",
  "image_file": "briefing_YYYYMMDD.png",
  "status": "success",
  "telegram_message_id": 0,
  "fallback_used": false
}
```
파일명: `reports/sent/sent_YYYYMMDD.json`

## 오류 처리

| 오류 | 처리 방법 |
|------|---------|
| `tokens.css` / `styles.css` 없음 | 프로젝트 루트에서 복사 후 재시도 |
| `design.md` 템플릿 없음 | 기본 HTML 생성 후 진행 |
| Playwright 스크린샷 실패 | 텍스트 메시지 폴백 발송 |
| 텔레그램 sendPhoto 실패 | sendMessage로 텍스트 폴백 |
| 재시도 후 최종 실패 | `reports/sent/failed_YYYYMMDD.log` 저장 |

## 테마 선택 (선택적)
`design.md` HTML의 `<html>` 태그에 `data-theme` 속성 적용 가능:
- 기본값 없음 → `warm` (밝은 크림 계열)
- `data-theme="dark"` → 다크 모드
- `data-theme="mono"` → 흑백 에디토리얼
- `data-theme="indigo"` → 쿨톤 인디고
