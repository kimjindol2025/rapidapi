# 🏛️ API Hub — 우리 서버 API 마켓플레이스

우리 서버의 모든 API를 **자동 수집**, **헬스 모니터링**, **문서 자동 생성**하는 통합 관리 시스템.

---

## 🎯 기능

### 1️⃣ **API 자동 발견 (Discovery)**
- 서버 내 모든 엔드포인트 관리
- 메타데이터 자동 추출
- 카테고리 & 태그 분류

### 2️⃣ **헬스 모니터링 (Health Check)**
- 5분마다 자동 체크
- 상태: up/slow/down
- 응답 시간 측정
- 다운시 알림 (Slack/Email)

### 3️⃣ **문서 자동 생성 (Docs Generator)**
- OpenAPI 3.0 스펙 자동 생성
- Swagger UI
- cURL/SDK 예제

### 4️⃣ **마켓플레이스 UI**
- API 검색/필터
- 상세 페이지
- 통계 대시보드
- SDK/Postman 다운로드

---

## 📂 프로젝트 구조

```
rapidapi-proxy/
├── src/
│   ├── main.fl              # 메인 허브 서버
│   ├── discovery.fl         # API 발견 & 검색
│   ├── health-check.fl      # 헬스 모니터링
│   ├── docs-generator.fl    # OpenAPI 생성
│   └── marketplace.fl       # 마켓플레이스 UI (WIP)
│
├── data/
│   ├── apis.json            # API 카탈로그
│   ├── health.db            # 헬스 로그 (SQLite)
│   └── specs/               # OpenAPI 스펙
│
├── config.json              # 설정
├── ARCHITECTURE.md          # 아키텍처 문서
├── README.md                # 이 파일
└── package.json
```

---

## 🚀 빠른 시작

### 1. API 카탈로그 등록

`data/apis.json`에 우리 서버의 API들을 등록:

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
          "summary": "포스트 목록"
        }
      ]
    }
  ]
}
```

### 2. 서버 시작

```bash
# FreeLang으로 실행
node bootstrap.js run src/main.fl

# 또는 웹 서버
node bootstrap.js serve --port 3001
```

### 3. API 접근

```bash
# 모든 API 조회
curl http://localhost:3001/apis

# API 검색
curl http://localhost:3001/search?q=blog

# 헬스 체크
curl http://localhost:3001/health

# OpenAPI 스펙
curl http://localhost:3001/docs

# API 상세
curl http://localhost:3001/apis/blog-api
```

---

## 📋 API 엔드포인트

| 메서드 | 경로 | 설명 |
|--------|------|------|
| `GET` | `/` | 허브 정보 |
| `GET` | `/apis` | 모든 API |
| `GET` | `/apis/:id` | API 상세 |
| `GET` | `/health` | 전체 헬스 체크 |
| `GET` | `/docs` | OpenAPI 스펙 |
| `GET` | `/search?q=...` | API 검색 |
| `GET` | `/category/:name` | 카테고리별 API |

---

## 💾 API 카탈로그 형식

```json
{
  "id": "unique-api-id",
  "name": "API 이름",
  "description": "설명",
  "baseUrl": "https://api.example.com",
  "version": "1.0.0",
  "category": "content|user|analytics|...",
  "endpoints": [
    {
      "path": "/resource",
      "methods": ["GET", "POST"],
      "summary": "설명",
      "params": {
        "GET": [
          {"name": "limit", "type": "number", "default": 20}
        ],
        "POST": [
          {"name": "title", "type": "string"}
        ]
      }
    }
  ],
  "auth": {
    "type": "header|bearer|none",
    "key": "X-API-Key",
    "required": false
  },
  "tags": ["tag1", "tag2"]
}
```

---

## 🔧 사용 예제

### Python
```python
import requests

response = requests.get('http://api-hub.dclub.kr/apis/blog-api')
api_spec = response.json()
print(api_spec['endpoints'])
```

### JavaScript
```javascript
const response = await fetch('http://api-hub.dclub.kr/apis');
const data = await response.json();
console.log(data.apis);
```

### cURL
```bash
curl http://api-hub.dclub.kr/search?q=blog
```

---

## 📊 헬스 체크 응답

```json
{
  "timestamp": 1704067200000,
  "records": [
    {
      "api-id": "blog-api",
      "status": "up",
      "response-time": 142,
      "healthy": true
    },
    {
      "api-id": "user-api",
      "status": "slow",
      "response-time": 2341,
      "healthy": true
    }
  ]
}
```

---

## 🛠️ 다음 단계

- [ ] 마켓플레이스 UI (HTML)
- [ ] 헬스 체크 자동화 (Cron)
- [ ] TypeScript SDK 자동 생성
- [ ] Postman 컬렉션 내보내기
- [ ] API 사용량 통계
- [ ] 접근 제어 (API 키)

---

## 📝 라이센스

MIT

---

**Made with FreeLang v11**
