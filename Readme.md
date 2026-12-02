# 🥗 냠냠코치 (YumYum Coach)

> **AI 기반 개인 맞춤형 식단 분석 & 그룹 경쟁 플랫폼**

---

## 1. 프로젝트 개요

**냠냠코치**는 단순 식단 기록을 넘어, **사용자의 건강 상태(질병, 알레르기)**를 고려한 AI 기반 식단 분석 및 코칭과, **그룹 경쟁(Gamification)** 요소가 결합된 웹 서비스입니다.  
개인 맞춤화, 데이터 기반 리포트, 커뮤니티 동기부여를 바탕으로 건강 습관을 돕습니다.

- **팀:** 정유찬, 김지원 · **김지원 담당:** 백엔드 및 인프라
- **핵심 가치:** 개인화(Personalized), 경쟁(Competition), 데이터 기반(Data-Driven)

---

## 김지원의 기여

백엔드와 인프라를 맡았습니다. 식단 홈에 필요한 데이터를 제공하는 API와, 그 API가 요청을 받는 서버 구성을 함께 다뤘습니다.

- **일간 식단 조회** — `GET /api/diet-logs/me?date=YYYY-MM-DD` 요청에서 로그인한 회원과 날짜를 기준으로 식단과 물 섭취 기록을 조회합니다. 그날의 물 기록이 없으면 섭취량 0잔과 기본 목표 8잔을 반환해 홈 화면에 표시할 수 있게 했습니다. [요청 처리](BAPAI-backend/src/main/java/com/ssafy/bapai/diet/controller/DietRestController.java) · [일간 집계](BAPAI-backend/src/main/java/com/ssafy/bapai/diet/service/DietServiceImpl.java) · [조회 SQL](BAPAI-backend/src/main/resources/mappers/diet/DietMapper.xml)
- **서버 구성과 관측** — Nginx가 `/api/` 요청을 Spring Boot로 전달합니다. Docker Compose로 백엔드와 Redis, Nginx, Prometheus, Grafana를 함께 구성하고, Prometheus가 Actuator 메트릭을 15초마다 수집하도록 설정했습니다. [Compose 구성](BAPAI-backend/docker-compose.yml) · [요청 전달 설정](BAPAI-backend/nginx/conf.d/default.conf) · [메트릭 수집 설정](BAPAI-backend/prometheus/prometheus.yml)

![냠냠코치의 식단 홈 대시보드 · 실제 Vue 컴포넌트에 예시 데이터를 넣은 화면](<docs/images/service-home.webp>)

*냠냠코치의 식단 홈 대시보드 · 실제 Vue 컴포넌트에 예시 데이터를 넣은 화면*

## 2. 핵심 기능 (Key Features)

### 🤖 AI 식단 분석 및 추천
- **이미지 인식:** 식단 사진 업로드 시 AI가 음식 자동 인식 및 분석
- **맞춤 코칭:** 질병/알레르기 정보 기반 위험요소 경고
- **개인화 추천:** 남은 영양소 기반 스마트 음식 추천

### 📊 데이터 기반 심층 리포트
- **적응형 TDEE:** 체중 변화로 실제 대사량 반영
- **갭 분석:** 상위 사용자와 영양섭취 비교
- **주간/월간 리포트:** 체중/영양 데이터 시각화

### 🏆 그룹 경쟁 & 커뮤니티
- **태그 기반 매칭:** #30대, #다이어트 등 관심사 그룹 자동 추천
- **실시간 랭킹:** 건강 점수 기반 순위 경쟁
- **커뮤니케이션:** 그룹 채팅, 식단 공유 게시판

### 🔐 안전한 회원 관리 및 보안
- **이메일 인증:** 회원가입 및 휴면 해제 시 본인 확인
- **보안 강화:** 비밀번호 재설정, 임시비밀번호 관리
- **계정 타입:** 소셜/일반 구분 및 데이터 무결성 확보

---

## 3. 기술 스택 (Tech Stack)

**Infra / DevOps**
- **AWS EC2**: 서비스 서버 호스팅  
- **AWS S3**: 정적 파일 저장 (이미지 등)
- **AWS RDS (MySQL)**: 관계형 DB
- **GitHub Actions**: CI/CD 자동화
- **Docker**: 컨테이너 오케스트레이션

**웹/트래픽 인프라**
- **Cloudflare**: CDN, SSL, DNS, WAF 등
- **Nginx**: Reverse Proxy, HTTPS, 로드 밸런싱

**Backend & 데이터**
- **Java 17, Spring Boot 3.x**
- **Spring Data JPA / MyBatis**
- **Redis**: 세션/캐시
- **Prometheus** & **Grafana**: 모니터링/시각화
- **STOMP WebSocket**: 실시간 통신

**AI/보안/기타**
- **Spring Security / JWT**
- **OAuth2**: 구글/카카오/네이버 등 소셜 로그인

**Frontend**
- **Vue.js 3 (Composition API)**

**Collaboration**
- **Git / GitLab**
- **Notion**

---

## 4. 🛠 주요 기술적 의사결정 & 리팩토링

#### ① 로그인 ID 필드 표준화 (`loginId` → `username`)
- 전 계층(DB, DTO, Controller) 모두 `username`으로 일원화  
(Sprint Security `UserDetails` 표준 준수, 프론트와 명칭 통일)

#### ② 안전한 비밀번호 찾기
- 과거: 이메일 인증 뒤 바로 비밀번호 입력(보안 취약)
- 개편: 8자리 임시비밀번호 발급, 암호화 저장, `isTempPassword` 플래그 관리

#### ③ 임시 비밀번호 관리
- 로그인 시 `isTempPassword: true`이면 비번 변경 필수

#### ④ 데이터 무결성 & 소셜/일반 계정 구분
- `provider` 필드로 계정 구분, 소셜 계정은 로컬 비번 찾기 차단

---

## 5. 시스템 아키텍처 및 테이블(엔티티) 요약

### 🗄 주요 테이블/엔티티 (Swagger/OpenAPI 기반 추출)

- **회원(Member):**
    - userId, username, password, email, name, nickname, provider, birthYear, gender, height, weight, activityLevel, dietGoal, diseaseIds, allergyIds, tempPassword
    - (Role, 소셜로그인/이메일유형 구분)
- **식단(Diet):**
    - dietId, eatDate, mealType, dietImg, memo, foodList(DietDetailDto)
    - 총영양소(totalKcal, totalCarbs, totalProtein, totalFat), 점수, AI분석
- **음식 상세(DietDetail):**
    - detailId, foodCode, foodName, amount, kcal, carbs, protein, fat
- **모임(Group):**
    - groupId, ownerId, name, description, imgUrl, maxMember, type, 태그(tags), 멤버수, 역할
- **모임 게시판(GroupBoard):**
    - boardId, groupId, userId, type, title, content, createdAt, writer
- **챌린지(Challenge):**
    - challengeId, groupId, title, content, 기간, 목표타입(goalType), 목표횟수(targetCount), 인정최소점수(minScore), status
- **챌린지 프리셋(ChallengePreset):**
    - presetId, keyword, title, content, goalType, targetCount
- **그룹 랭킹(GroupRank):**
    - rank, userId, nickname, totalScore, reportCount
- **식단 인증(챌린지 연동) (MealLog):**
    - mealId, userId, challengeId, imgUrl, menuName, calories, carbs, protein, fat, score
- **댓글(Comment):**
    - commentId, boardId, userId, content, likeCount, dislikeCount, parentId, children(대댓글)
- **게시판(Board):**
    - boardId, userId, category, title, content, imgUrl, viewCount, like/dislike, 작성자, 댓글수
- **AI 리포트(AIReport):**
    - type, 날짜구간, aiAnalysis(코멘트), scoreTrend(점수변화), dailyMeals
- **GapReport:** (AI 비교분석)
    - myAvgScore, myTotalKcal, goalKcal, rankerAvgScore, rankerTotalKcal, aiAnalysis
- **기타:**  
    - 스트릭(Streak: current/longest),  
    - 물 섭취·목표(WaterRequestDto),  
    - 실시간 채팅(ChatMessage),  
    - 반응(Reaction: 좋아요/싫어요),  
    - 그룹 태그, 랭킹, 초대/가입/탈퇴/승인 관리 등

> **총 28개 테이블 구조**로,  
> 회원, 식단, 챌린지/모임, 식단AI, 그룹게시판, 댓글, 랭킹 등  
> 개인화 건강·식단 서비스의 모든 유스케이스를 지원합니다.


---

## 2. 핵심 기능 및 도메인(요약)

- **회원 회원가입/로그인/소셜로그인/인증/탈퇴/정보수정**
- **식단 기록, 상세/커뮤니티 피드, 이미지 인식/AI분석, 스트릭, 개인/그룹 리포트**
- **음식 카테고리/영양소 관리, 목표물섭취, 도전(챌린지), 모임 참가/승인/위임/탈퇴/멤버관리**
- **그룹/자유게시판, 댓글·대댓글, 좋아요/싫어요 등 인터랙션**
- **챗, 실시간 랭킹·점수, TDEE 분석, Gap 리포트 등 AI 기반 코칭**
- **다층의 Role, 인증, OAuth2, JWT, API 보안 일체화**
- **API 및 데이터 구조는 Swagger 문서와 100% 연동**

---

```mermaid
flowchart TD
  User[Web/Mobile User] --> CF[Cloudflare<br>CDN/SSL]
  CF --> Nginx[Nginx<br>Reverse Proxy]
  Nginx --> Spring[Spring Boot]
  subgraph Docker
    Spring --> Redis
    Spring -->|STOMP| Websocket[WebSocket Server]
    Spring --> RDS[(AWS RDS<br>MySQL)]
    Spring --> S3[(AWS S3)]
    Spring --> OAuth[OAuth2 Provider]
    Spring --> Prometheus
    Prometheus --> Grafana
  end
  Spring <-- GitHubActions[GitHub Actions]
  Spring -.-> AI[(AI/LLM 서비스)]
```

> **설명:**  
> EC2 위에서 Docker로 컨테이너 배포. Cloudflare-Nginx-Spring으로 트래픽 라우팅.  
> DB는 AWS RDS, 파일은 S3, 실시간/인증/보안/모니터링 등 포함.

---

### 주요 테이블 설계 (Member & Auth)

- `member`: `username`, `password`, `is_temp_password`, `provider` 등  
- `email_auth`: 인증코드, 만료 시간 등  


---

## 6. 📅 개발 일지 (Dev Log)

- **2025.11.21:** 상세 설계 & 데이터/아키텍처 1차 확정  
    - 16개 테이블, API 35개, 적응형 TDEE 공식  
- **2025.12.01 ~ 12.07:** 회원/인증 리팩토링  
    - ID 표준화, 임시 비번 로직, 소셜계정/예외, Swagger 최신화


---

### 프론트엔드/AI 개발 관련 주요 일지

- **2025.12.08:** [사용자 관련 UI 개발 시작](https://www.notion.so/UI-2c71d98a55b1807e8440cbae63d0826b?pvs=21)
    - 회원가입/로그인/비밀번호 찾기 화면 설계 및 컴포넌트 작업

- **2025.12.09:** [게시판 관련 UI 개발](https://www.notion.so/UI-2c71d98a55b1807e8440cbae63d0826b?pvs=21)
    - 식단 공유 게시판, 그룹 채팅 UI 프로토타입 구현

- **2025.12.10:** [음식 분류 AI 모델 테스팅 및 학습](https://www.notion.so/AI-2c71d98a55b18005a5fdea2f10fb0489?pvs=21)
    - 식단 사진부터 음식 카테고리 분류 AI 성능 검증/시범 데이터 수집

- **2025.12.11:** [식단 관련 UI 개발](https://www.notion.so/UI-2c71d98a55b1805d8bc7f1f854a81bd5?pvs=21)
    - 식단 기록/수정 기능 및 통계 차트 UI 구현

- **2025.12.12:** [그룹 CRUD UI 개발](https://www.notion.so/CRUD-UI-2c71d98a55b180b9bec4ea9bc8715c8f?pvs=21)
    - 그룹 생성, 수정, 가입/탈퇴 등 UI/UX 작업

- **2025.12.13:** TDEE 분석 · 데이터 리포트 차트 라이브러리 검토  
    - Chart.js 적용 검토, 회원별 맞춤 리포트 시나리오 설계

- **2025.12.14:** CI/CD 파이프라인 구축 (GitHub Actions - S3, EC2 배포 자동화)  
    - 자동 테스트/배포 스크립트 작성, 환경변수 및 보안 키 관리

## 7. 📂 프로젝트 구조

```text
com.ssafy.bapai
├── common
│   ├── config          # Security, Swagger, WebMvc 설정
│   ├── exception       # 전역 예외 처리 (GlobalExceptionHandler)
│   ├── security        # JWT 필터 및 인증 로직
│   └── util            # JWT 유틸리티 (JwtUtil)
├── member
│   ├── controller      # MemberRestController (회원/인증 API)
│   ├── service         # 비즈니스 로직 (회원/이메일/소셜)
│   ├── dao             # MyBatis Mapper
│   └── dto             # MemberDto, RefreshTokenDto 등
└── resources
    └── mappers         # SQL Mapper XML 파일
```

---

## 🚦 API 응답 및 에러 코드 규칙

| HTTP Status | 의미 | 발생 상황 예시 |
| :--- | :--- | :--- |
| **200 OK** | 성공 | 로그인/조회 등 정상 완료 |
| **201 Created** | 생성 | 회원가입 성공 등 |
| **400 Bad Request** | 유효성 오류 | 입력 검증, 인증번호 불일치 |
| **401 Unauthorized** | 인증 실패 | 토큰 만료, 로그인 필요 |
| **403 Forbidden** | 권한 없음 | 관리자/타인 데이터 등 |
| **409 Conflict** | 충돌 | 중복 ID/이메일, 같은 비번 재설정 |
| **500 Internal Error** | 서버 오류 | DB 연결, 메일 발송 실패 등 |

---

## 📮 문의·협업

- **Contact:** [issue 또는 팀 메일로 문의]
- 협업툴: Notion, GitLab

---
![alt text](냠냠코치WBS.png)