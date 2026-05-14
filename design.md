# 브리핑 디자인 템플릿 — brif 디자인 시스템 기반

## 용도
news-reporter가 이 파일을 읽어 brif 디자인 시스템이 적용된 HTML 브리핑 페이지를 생성한다.
Playwright로 스크린샷 → 텔레그램 이미지 발송 플로우에 사용된다.

## 참조 파일
- `tokens.css` — 컬러/타이포/간격 디자인 토큰
- `styles.css` — 컴포넌트 스타일

---

## HTML 템플릿

```html
<!doctype html>
<html lang="ko">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>AI 동향 브리핑 — {{date_from}} ~ {{date_to}}</title>

<link rel="preconnect" href="https://cdn.jsdelivr.net" crossorigin />
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/orioncactus/pretendard@v1.3.9/dist/web/variable/pretendardvariable.min.css" />
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;600&family=Noto+Serif+KR:wght@400;600;700&display=swap" />

<link rel="stylesheet" href="tokens.css" />
<link rel="stylesheet" href="styles.css" />

<style>
  /* ── 브리핑 전용 오버라이드 ── */
  .risk-badge {
    display: inline-block;
    font-family: var(--font-mono);
    font-size: 11px;
    font-weight: var(--fw-semi);
    letter-spacing: var(--tracking-wide);
    text-transform: uppercase;
    padding: 3px 8px;
    border-radius: var(--radius-pill);
  }
  .risk-badge--high   { background: oklch(0.95 0.06 25); color: oklch(0.45 0.18 25); }
  .risk-badge--medium { background: oklch(0.96 0.05 70); color: oklch(0.50 0.15 70); }
  .risk-badge--low    { background: var(--color-surface-alt); color: var(--color-text-muted); }

  .view-pair {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: var(--space-4);
    margin-top: var(--space-4);
  }
  .view-card {
    padding: var(--space-4) var(--space-5);
    border-radius: var(--radius-md);
    border: 1px solid var(--color-line);
  }
  .view-card--pro { border-left: 3px solid oklch(0.6 0.13 150); background: oklch(0.98 0.01 150); }
  .view-card--con { border-left: 3px solid var(--color-accent); background: var(--color-accent-soft); }
  .view-card__label {
    font-family: var(--font-mono);
    font-size: 10px;
    font-weight: var(--fw-semi);
    text-transform: uppercase;
    letter-spacing: var(--tracking-wide);
    margin-bottom: var(--space-2);
    display: block;
  }
  .view-card--pro .view-card__label { color: oklch(0.5 0.13 150); }
  .view-card--con .view-card__label { color: var(--color-accent); }
  .view-card p { font-size: var(--fs-caption); color: var(--color-text-muted); line-height: 1.6; margin: 0; }

  .issue-section {
    max-width: var(--content-width);
    margin: 0 auto var(--space-8);
  }
  .issue-rank {
    font-family: var(--font-mono);
    font-size: 11px;
    color: var(--color-text-subtle);
    letter-spacing: var(--tracking-wide);
    text-transform: uppercase;
    margin-bottom: var(--space-2);
  }
  .issue-title {
    font-family: var(--font-display);
    font-size: var(--fs-h3);
    font-weight: var(--fw-bold);
    letter-spacing: var(--tracking-tight);
    line-height: var(--lh-snug);
    margin-bottom: var(--space-3);
  }
  .issue-meta {
    display: flex;
    align-items: center;
    gap: var(--space-3);
    margin-bottom: var(--space-4);
  }
  .issue-summary {
    font-size: var(--fs-body);
    line-height: var(--lh-body);
    color: var(--color-text);
    margin-bottom: var(--space-3);
  }
  .key-fact {
    font-size: var(--fs-meta);
    color: var(--color-text-muted);
    padding: var(--space-3) var(--space-4);
    background: var(--color-surface-alt);
    border-radius: var(--radius-sm);
    border-left: 3px solid var(--color-line-strong);
    font-style: italic;
  }

  .summary-intro {
    max-width: var(--content-width);
    margin: 0 auto var(--space-8);
  }
  .summary-intro p {
    font-size: var(--fs-lead);
    color: var(--color-text-muted);
    line-height: var(--lh-body);
  }

  .stat-row {
    display: flex;
    gap: var(--space-6);
    max-width: var(--content-width);
    margin: 0 auto var(--space-5);
    padding: var(--space-5) 0;
    border-top: 1px solid var(--color-line);
    border-bottom: 1px solid var(--color-line);
  }
  .stat-item { text-align: center; }
  .stat-item .stat__num { display: block; font-size: var(--fs-h3); margin-bottom: 4px; }
  .stat-item span:last-child { font-size: var(--fs-caption); color: var(--color-text-subtle); }
</style>
</head>
<body>

<!-- ── TOP BAR ── -->
<header class="topbar">
  <div class="topbar__inner">
    <a class="brand" href="#">
      <span class="brand__mark" aria-hidden="true"></span>
      <span>AI 동향 브리핑</span>
    </a>
    <nav class="nav">
      <a href="#">발주사 리스크</a>
      <a href="#">AI 동향</a>
    </nav>
    <div class="topbar__actions">
      <span style="font-size:var(--fs-caption);color:var(--color-text-subtle);">
        {{date_from}} ~ {{date_to}}
      </span>
    </div>
  </div>
</header>

<!-- ── ARTICLE ── -->
<article class="article">

  <div class="crumbs">
    <span class="chip">AI · 인공지능 · AX</span>
    <span class="chip chip--accent">발주사 리스크 관점</span>
  </div>

  <section class="hero">
    <h1>이번 주 AI 동향 브리핑</h1>
    <p class="hero__deck">{{brief_summary}}</p>

    <div class="meta-row">
      <div class="author">
        <div class="author__avatar" aria-hidden="true">AI</div>
        <div>
          <span class="author__name">heygom AI 브리핑 시스템</span>
          <span class="author__role">자동 발행 · {{date_to}}</span>
        </div>
      </div>
      <div class="stats">
        <span><span class="stat__num">{{total_articles}}</span>건 분석</span>
        <span><span class="stat__num">Top 3</span> 리스크</span>
      </div>
    </div>
  </section>

  <!-- ── 이슈 1 ── -->
  <div class="issue-section">
    <div class="section-anchor">RISK 01</div>
    <div class="issue-rank">1위 리스크 이슈</div>
    <h2 class="issue-title">{{issue1_title}}</h2>
    <div class="issue-meta">
      <span class="chip">{{issue1_risk_type}}</span>
      <span class="risk-badge risk-badge--{{issue1_risk_level_lower}}">{{issue1_risk_level}}</span>
    </div>
    <p class="issue-summary">{{issue1_summary}}</p>
    <p class="key-fact">💡 {{issue1_key_fact}}</p>
    <div class="view-pair">
      <div class="view-card view-card--pro">
        <span class="view-card__label">낙관론</span>
        <p>{{issue1_pro}}</p>
      </div>
      <div class="view-card view-card--con">
        <span class="view-card__label">우려론</span>
        <p>{{issue1_con}}</p>
      </div>
    </div>
  </div>

  <!-- ── 이슈 2 ── -->
  <div class="issue-section">
    <div class="section-anchor">RISK 02</div>
    <div class="issue-rank">2위 리스크 이슈</div>
    <h2 class="issue-title">{{issue2_title}}</h2>
    <div class="issue-meta">
      <span class="chip">{{issue2_risk_type}}</span>
      <span class="risk-badge risk-badge--{{issue2_risk_level_lower}}">{{issue2_risk_level}}</span>
    </div>
    <p class="issue-summary">{{issue2_summary}}</p>
    <p class="key-fact">💡 {{issue2_key_fact}}</p>
    <div class="view-pair">
      <div class="view-card view-card--pro">
        <span class="view-card__label">낙관론</span>
        <p>{{issue2_pro}}</p>
      </div>
      <div class="view-card view-card--con">
        <span class="view-card__label">우려론</span>
        <p>{{issue2_con}}</p>
      </div>
    </div>
  </div>

  <!-- ── 이슈 3 ── -->
  <div class="issue-section">
    <div class="section-anchor">RISK 03</div>
    <div class="issue-rank">3위 리스크 이슈</div>
    <h2 class="issue-title">{{issue3_title}}</h2>
    <div class="issue-meta">
      <span class="chip">{{issue3_risk_type}}</span>
      <span class="risk-badge risk-badge--{{issue3_risk_level_lower}}">{{issue3_risk_level}}</span>
    </div>
    <p class="issue-summary">{{issue3_summary}}</p>
    <p class="key-fact">💡 {{issue3_key_fact}}</p>
    <div class="view-pair">
      <div class="view-card view-card--pro">
        <span class="view-card__label">낙관론</span>
        <p>{{issue3_pro}}</p>
      </div>
      <div class="view-card view-card--con">
        <span class="view-card__label">우려론</span>
        <p>{{issue3_con}}</p>
      </div>
    </div>
  </div>

</article>

<footer class="footer">
  AI 동향 브리핑 · heygom AI system · {{date_to}} 자동 발행
</footer>

</body>
</html>
```

---

## 변수 목록

| 변수 | 출처 |
|------|------|
| `{{date_from}}` / `{{date_to}}` | metadata |
| `{{brief_summary}}` | brief_summary |
| `{{total_articles}}` | metadata.total_articles_reviewed |
| `{{issue1_title}}` ~ `{{issue3_title}}` | top3_issues[n].title |
| `{{issue1_risk_type}}` ~ | top3_issues[n].risk_type |
| `{{issue1_risk_level}}` ~ | top3_issues[n].risk_level (HIGH/MEDIUM/LOW) |
| `{{issue1_risk_level_lower}}` ~ | risk_level를 소문자로 변환 (CSS 클래스용) |
| `{{issue1_summary}}` ~ | top3_issues[n].summary |
| `{{issue1_key_fact}}` ~ | top3_issues[n].key_fact |
| `{{issue1_pro}}` / `{{issue1_con}}` ~ | top3_issues[n].opposing_views.pro/con |

---

## 출력 파일 경로
```
reports/sent/briefing_YYYYMMDD.html   ← 렌더링용 HTML
reports/sent/briefing_YYYYMMDD.png    ← Playwright 스크린샷
```

## 테마 변경
`tokens.css` 기반으로 `<html data-theme="dark">` 등으로 테마 교체 가능:
- `dark` — 다크 모드
- `mono` — 흑백 에디토리얼
- `indigo` — 쿨톤 인디고
