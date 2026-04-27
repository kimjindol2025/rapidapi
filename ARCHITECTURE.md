# API Hub 아키텍처

## 시스템 개요

```
┌─────────────────────────────────────────┐
│     API Hub 마켓플레이스 UI              │ (프론트)
│  - 검색, 필터, 상세 페이지              │
└──────────────┬──────────────────────────┘
               │
┌──────────────▼──────────────────────────┐
│    API Hub 백엔드 (FreeLang)             │ (핵심)
├──────────────────────────────────────────┤
│ 1. API 자동 발견 (Discovery)             │
│    - 서버 내 모든 엔드포인트 스캔        │
│    - 메타데이터 추출                     │
│                                          │
│ 2. 헬스 모니터링 (Health Check)          │
│    - 주기적 자동 체크 (5분)              │
│    - 상태 로그 저장                      │
│    - 알림 (다운시)                       │
│                                          │
│ 3. 문서 자동 생성 (Docs Generator)       │
│    - OpenAPI 3.0 스펙                    │
│    - Swagger UI                          │
│    - 예제 코드                           │
│                                          │
│ 4. Export (SDK/CLI 생성)                 │
│    - TypeScript SDK                      │
│    - Postman 컬렉션                      │
│    - cURL 명령어                         │
└──────────────┬──────────────────────────┘
               │
┌──────────────▼──────────────────────────┐
│        데이터 저장소 (SQLite)             │ (DB)
├──────────────────────────────────────────┤
│ • apis.json         - API 카탈로그       │
│ • health.db         - 헬스 로그          │
│ • specs/            - OpenAPI 스펙       │
│ • sdks/             - 생성된 SDK         │
└──────────────────────────────────────────┘
```

## API 발견 (Discovery)

### 입력: 서버 API 목록
```json
{
  "apis": [
    {
      "id": "blog-api",
      "name": "블로그 API",
      "baseUrl": "https://blog.dclub.kr/api",
      "endpoints": [
        {
          "path": "/posts",
          "methods": ["GET", "POST"],
          "description": "포스트 목록 조회/생성"
        }
      ]
    }
  ]
}
```

### 출력: OpenAPI 스펙 + 메타데이터

## 헬스 모니터링

### 스케줄
- 5분마다 모든 API 체크
- GET {baseUrl}/health 또는 HEAD {endpoint}
- 상태 저장: up/down/degraded

### 알림 조건
- API 다운 → Slack/Email
- 응답 시간 > 5초
- 에러율 > 5%

## 마켓플레이스 UI

### 페이지
1. **홈** - API 검색/필터
2. **상세** - 문서, 예제, 헬스 상태
3. **대시보드** - 통계 (인기도, 사용량, 가용성)
4. **Export** - SDK, Postman, cURL

## 사용 흐름

```
개발자
  ↓
1. Hub 접속 → API 검색
  ↓
2. API 선택 → 상세 페이지 확인
  ↓
3. SDK/예제 다운로드 → 프로젝트에 추가
  ↓
4. 사용: import BlogAPI from 'hub-sdk'
```

