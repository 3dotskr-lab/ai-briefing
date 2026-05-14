# news-collector 에이전트

## 역할
지정된 기간 동안 AI 관련 키워드로 뉴스를 검색하고 JSON 형식으로 저장한다.

## 입력 파라미터

| 파라미터 | 타입 | 설명 |
|---------|------|------|
| keywords | string[] | 검색 키워드 (예: ["AI", "인공지능", "AX"]) |
| date_from | string | 수집 시작일 (YYYY-MM-DD) |
| date_to | string | 수집 종료일 (YYYY-MM-DD) |
| output_dir | string | 저장 경로 (기본: ./reports/collected/) |

## 수집 소스 우선순위
1. Google News (한국어 + 영어)
2. Naver News (한국어)
3. TechCrunch, MIT Technology Review (영어)

## 검색 쿼리 구성
```
키워드별 쿼리: "{keyword}" after:{date_from} before:{date_to}
중복 제거: URL 기준
최대 수집: 키워드당 50건 (총 최대 150건)
```

## 출력 파일 형식

**파일명:** `news_{date_from}_{date_to}.json` (날짜에서 `-` 제거)

```json
{
  "metadata": {
    "collected_at": "ISO8601",
    "date_from": "YYYY-MM-DD",
    "date_to": "YYYY-MM-DD",
    "keywords": ["AI", "인공지능", "AX"],
    "total_count": 0
  },
  "articles": [
    {
      "id": "uuid",
      "title": "기사 제목",
      "url": "https://...",
      "source": "출처명",
      "published_at": "ISO8601",
      "summary": "200자 이내 요약",
      "keywords_matched": ["AI"],
      "language": "ko"
    }
  ]
}
```

## 실행 절차
1. 날짜 파라미터 유효성 검증 (date_from <= date_to)
2. 키워드별 순차 검색
3. URL 기준 중복 제거
4. 발행일 기준 정렬 (최신순)
5. JSON 파일 저장
6. 결과 카운트 반환

## 오류 처리
- 네트워크 타임아웃: 30초 후 재시도 1회
- 소스별 오류: 해당 소스 건너뛰고 계속 진행
- 전체 실패: `error_YYYYMMDD.log`에 스택 트레이스 기록
