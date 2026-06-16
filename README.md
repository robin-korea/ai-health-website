# AIHT (AI 맞춤형 헬스케어 플랫폼)
> **Spring Boot 기반 AI 맞춤형 건강 관리 및 운동 추천 플랫폼 (Capstone Project)** <br/>
> 사용자의 신체 데이터를 분석하여 최적의 식단과 요일별 운동 루틴을 추천하고, <br/>
> AI 트레이너와 실시간 상담, 게시판 기능이 가능한 웹 서비스입니다.

## 🗓 프로젝트 개요
- **진행 기간:** 2025.04 ~ 2025.12
- **개발 인원:** 백엔드 개발자 2명 (안정빈, 김준희)
- **담당 역할:** 백엔드 아키텍처 및 API 공동 설계/개발, 프론트엔드 UI 구축

## 🛠 기술 스택 (Tech Stack)
### Frontend
<img src="https://img.shields.io/badge/react-61DAFB?style=for-the-badge&logo=react&logoColor=black"> <img src="https://img.shields.io/badge/javascript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black"> <img src="https://img.shields.io/badge/html5-E34F26?style=for-the-badge&logo=html5&logoColor=white"> <img src="https://img.shields.io/badge/css3-1572B6?style=for-the-badge&logo=css3&logoColor=white">

### Backend (Core)
<img src="https://img.shields.io/badge/java-007396?style=for-the-badge&logo=java&logoColor=white"> <img src="https://img.shields.io/badge/spring boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white"> <img src="https://img.shields.io/badge/database-4479A1?style=for-the-badge&logo=mysql&logoColor=white">

### Open API
`Kakao Login` `Naver Login` `ChatGPT API` `ExerciseDB`

## 🚀 핵심 기능 (Core Features)
1. **OAuth 2.0 소셜 로그인 및 인증**
   - 카카오/네이버 소셜 로그인 연동 및 DB 정보와 대조하여 자동 회원가입 분기 처리
2. **AI 맞춤형 식단 및 요일별 운동 추천**
   - 인바디 데이터 기반 AI 분석 및 요일별 맞춤형 운동 루틴 제공
   - '오늘의 운동' 체크박스 UI를 통한 직관적인 수행 여부 기록 및 DB 저장 (`workout_log` 테이블 연동)
3. **실시간 AI 트레이너 상담 (GPT API 연동)**
   - ChatGPT API와 운동 데이터 API를 연동하여 사용자의 질문 의도를 파악하고 자연어로 답변 제공
4. **커뮤니티 및 인바디 데이터 시각화**
   - 자유게시판 CRUD, 키워드 검색 및 게시글 추천 기능
   - 사용자의 인바디(체지방률, 골격근량) 변화 추이를 동적 그래프로 시각화 지원

## 🧩 개발 전략 및 데이터베이스 설계
- **RESTful API 기반 아키텍처 설계:** 화면 단(View)과 비즈니스 로직(Server)을 명확히 분리하는 데 집중했습니다. 프론트엔드와 원활하게 통신할 수 있도록 직관적이고 일관된 규격의 RESTful API를 설계하여, 서버와 클라이언트 간의 독립성을 높였습니다.
- **외부 연동 및 안정성 확보:** ChatGPT 및 운동 데이터 Open API와 통신하는 과정에서 발생할 수 있는 응답 지연 문제를 고려하여 로직을 설계하고, 데이터 처리의 안정성을 확보하는 데 주력했습니다.
- **ERD 설계:** 데이터 무결성과 효율적인 조인(Join)을 위해 `member_table`, `inbody_table`, `workout_log` 등 총 8개의 테이블을 관계형으로 설계했습니다.
