<div align="center">
  <img src="frontend/brand-icon.png" alt="HearO logo" width="100" />
  <h1>HearO</h1>
  <p><strong>AI 기반 의료기관 안내 서비스</strong></p>
  <p>증상 기반 진료과 안내부터 의료기관 검색, 운영시간 확인, 길찾기까지</p>
  <p><a href="https://capstone-design-sigma.vercel.app/"><strong>HearO 서비스 바로가기</strong></a></p>
  <p>
    <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js" />
    <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React" />
    <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js" />
    <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
    <img src="https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white" alt="Supabase" />
    <img src="https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white" alt="OpenAI" />
    <img src="https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white" alt="Vercel" />
  </p>
  <p>한림대학교 소프트웨어캡스톤디자인 | Team 소세지</p>
</div>

[프로젝트 소개](#프로젝트-소개) · [프로젝트 문서](#프로젝트-문서) · [주요 기능](#주요-기능) · [시스템 구성](#시스템-구성) · [데이터 구축](#의료정보-데이터-구축) · [팀 소개](#팀-소개) · [실행 및 배포](#실행-및-배포)

## 프로젝트 소개

HearO는 사용자의 증상을 정리하고 적합한 진료과와 주변 의료기관을 안내하는 웹 서비스입니다.<br>어떤 진료과를 방문해야 하는지 모르거나 가까운 의료기관의 운영 여부를 확인하기 어려울 때 필요한 정보를 제공합니다.

의료정보 참조 데이터와 규칙 기반 문진 엔진, LLM을 활용해 자연어 증상 입력과 추가 질문을 처리합니다. <br>문진 결과에 따른 의료기관 검색, 운영시간 확인, 길찾기 및 의료진에게 전달할 상담 정리본까지 하나의 서비스에서 제공합니다.

| 구분 | 내용 |
| --- | --- |
| 프로젝트 | 한림대학교 소프트웨어캡스톤디자인 |
| 팀명 | 소세지 (소중한 건강을 세심하게 지금 여기서) |
| 과제 수행 기간 | 2026.09.01 ~ 2026.12.21 |
| 서비스명 | HearO |
| 배포 환경 | Vercel |
| 서비스 주소 | https://capstone-design-sigma.vercel.app/ |

<img width="2557" height="1227" alt="image" src="https://github.com/user-attachments/assets/938fd5bc-b196-4469-b710-f8fda10cf5e2" />

## 프로젝트 문서

| 자료 | 설명 | 바로가기 |
| --- | --- | --- |
| 포스터 | 과제 목적, 시스템 구성 및 활용 방안 | [PDF 보기](docs/HearO_Poster.pdf) |
| 발표자료 | 서비스 소개, 주요 기능 및 구현 방식 | [PDF 보기](docs/HearO_Presentation.pdf) |

## 주요 기능

### AI 문진 및 진료과 안내

- 자연어 증상 입력 및 표준 증상 분류
- 사용자 응답에 따른 적응형 문진 및 추가 확인 질문
- 증상, 연령, 성별 조건을 고려한 진료과 안내
- 문진 결과에 따른 1·2순위 진료과별 의료기관 검색 및 추천
- 위급 징후 확인 및 응급 도움 안내

### 의료기관 검색 및 지도

- 현재 위치, 지역명, 의료기관명 기반 병원 및 약국 검색
- 진료과목, 운영 여부, 기관 유형별 필터
- 요일별·공휴일 등록 운영시간 확인 및 운영시간 누락 시 확인 필요 표시
- 진료과 및 이용 선호를 반영한 의료기관 추천과 추천 근거 표시
- 카카오맵 연동, 마커 클러스터링, 지도 영역 재검색 및 목록 보기
- 도보, 대중교통, 자동차 길찾기와 이동거리 및 예상 소요 시간 안내
- 길찾기 요청 시점에 경로를 조회하고 유효한 조회 결과를 재사용
- 의료기관 상세정보, 주소 및 전화번호 복사

### 상담 정리본 및 응급 도움

- 문진 결과와 건강정보를 정리한 의료진 전달용 PDF 출력
- PDF.js 기반 이전 분석서 불러오기 및 내용 확인
- 119 연락 안내, 현재 위치 확인 및 신고 위치 지정
- 심폐소생술, 자동심장충격기, 성인 기도폐쇄, 출혈, 화상, 경련 등 응급처치 자료 및 영상 안내

### 회원 및 개인화

- Supabase Auth 기반 카카오 로그인, 가입 및 회원 탈퇴
- 건강정보 처리 및 선택적 저장 동의 관리
- 계정별 건강정보, 검색 설정, 의료기관 즐겨찾기 관리
- 의료기관 및 진료과 선택 기록을 활용한 개인화
- GUMO에서 착안한 행동 온톨로지 모델과 선호 기반 추천

### 음성 및 접근성

- 음성 입력을 통한 증상 전달 및 문진 답변 (STT)
- 후속 질문 음성 읽기 (TTS), 음량 조절 및 텍스트 입력 지원
- faster-whisper 기반 음성 인식 및 Windows 음성 합성 구현
- 웹 배포를 위한 외부 STT API 및 브라우저 음성 합성 연동
- 실행 환경과 설정에 따른 음성 처리 방식 지원
- 한국어, 영어, 중국어 간체, 베트남어, 우즈베크어 UI
- PC 및 모바일 반응형 레이아웃, 라이트 모드 및 다크 모드

## 서비스 이용 흐름

```mermaid
flowchart TD
    A["증상 입력 (텍스트 / 음성)"] --> B{"위급 징후 확인"}
    B -->|즉시 응급| G["119 및 응급 도움"]
    B -->|일반 상담| C["적응형 문진"]
    C --> D["1·2순위 진료과 안내"]
    D --> E["의료기관 검색 및 추천"]
    D --> H["문진 정리본 PDF"]
    I["병원·약국 직접 검색"] --> E
    E --> F["운영시간 · 상세정보 · 길찾기"]
```

문진 과정에서 위험 신호를 지속적으로 확인하며, 즉시 응급 상황으로 판단되는 경우 119 및 응급 도움을 안내합니다. <br>의료기관 검색은 문진 없이도 이용할 수 있습니다.

## 시스템 구성

```mermaid
flowchart TB
    U["사용자 (PC / 모바일)"] --> F["웹 인터페이스<br/>Next.js · React"]

    F --> S["서버 API<br/>Next.js Route Handlers"]
    F <--> M["카카오맵 SDK"]

    S <--> C["문진 엔진<br/>규칙 기반 · OpenAI Responses API"]
    S <--> A["의료기관 검색 지원<br/>공공데이터 · 길찾기 API"]
    S <--> DB["회원 인증 및 개인화<br/>Supabase Auth · PostgreSQL"]
    S <--> V["음성 처리<br/>faster-whisper · 외부 STT API"]

    C <--> R["의료정보 참조 데이터<br/>Supabase · CSV"]
    P["의료정보 데이터 파이프라인<br/>Python"] --> R
```

| 모듈 | 주요 역할 |
| --- | --- |
| [`frontend`](frontend/) | 사용자 인터페이스, 의료기관 검색, 지도, 길찾기, 서버 API, 인증, 개인화 및 배포용 음성 연동 |
| [`care_engine`](care_engine/) | 증상 분류, 문진 분기, 안전 규칙, LLM 연동 및 진료과 안내 |
| [`data_pipeline`](data_pipeline/) | 의료정보 수집, 정제, 표준화, 진료과 매핑 및 DB 적재 |
| [`voice_service`](voice_service/) | 로컬 한국어 음성 인식 및 음성 합성 |

문진 엔진은 Supabase의 참조 데이터를 사용하며 조회에 실패하면 동일 버전의 시드 CSV로 전환합니다. <br>의료기관 검색은 카카오 API를 사용하고, 국립중앙의료원의 의료기관 정보를 대조하여 등록 운영시간을 연결합니다.

### 음성 처리 구성

faster-whisper 기반 음성 인식과 Windows 음성 합성을 사용하는 Python 음성 서버를 구현했습니다. <br>웹 서비스 배포를 위해 외부 STT API와 브라우저 음성 합성도 연동했으며, 실행 환경과 설정에 따라 음성 처리 방식을 구분합니다.

| 구분 | 로컬 실행 환경 | 웹 배포 환경 |
| --- | --- | --- |
| 음성 인식 (STT) | faster-whisper | OpenAI STT / BAZE |
| 음성 합성 (TTS) | Windows SpeechSynthesizer | Web Speech API |
| 처리 방식 | Python 음성 서버 | 외부 API 및 브라우저 |

배포용 STT의 기본 설정은 OpenAI이며, BAZE 연동도 선택적으로 지원합니다.

상세 자료: [로컬 음성 서버](voice_service/README.md) / [배포용 음성 기능](frontend/docs/VOICE_PREVIEW.md)

## 기술 스택

| 영역 | 기술 |
| --- | --- |
| Frontend | React, Next.js, JavaScript, CSS |
| Backend | Node.js, Next.js Route Handlers |
| AI | OpenAI Responses API, 규칙 기반 문진 엔진 |
| Database & Auth | PostgreSQL, Supabase, Supabase Auth, Kakao OAuth |
| Map & Public Data | Kakao Maps JavaScript SDK, Kakao Local API, 길찾기 API, 공공데이터포털 Open API |
| Data Pipeline | Python, openpyxl, ruamel.yaml, Psycopg |
| PDF | PDF.js, 브라우저 인쇄 및 PDF 출력 |
| STT (음성 인식) | faster-whisper, OpenAI STT, BAZE (선택) |
| TTS (음성 합성) | Windows SpeechSynthesizer, Web Speech API |
| Voice Server | Python, FastAPI, Uvicorn |
| Test | Node.js test runner, jsdom |
| Deployment | Vercel |

## 의료정보 데이터 구축

### 데이터 출처

| 출처 | 활용 내용 |
| --- | --- |
| ICPC-2 | 표준 증상 분류 |
| 건강보험심사평가원 | 상병마스터 및 진료과목별 상병 통계 |
| AI Hub | 헬스케어 질의응답 기반 증상 표현 및 진료과 정보 |
| 소방청 | 119구급상황관리센터 상담 매뉴얼 |
| 국립중앙의료원 | 전국 병의원 및 약국 등록 정보 |
| 한국천문연구원 | 공휴일 정보 |

### 구축 과정

```mermaid
flowchart LR
    A[데이터 수집] --> B[증상 후보 추출 및 정제]
    B --> C[표준 증상과 동의어 구축]
    C --> D[진료과 매핑 및 문진 규칙 구축]
    D --> E[Supabase 적재 및 검증]
```

ICPC-2 증상 코드 320개에서 제외 기준을 적용해 240개 후보를 선정했습니다. <br>Claude Code와 Codex의 독립 라벨링 결과를 비교하여 표준 증상과 동의어 사전을 구축했습니다. <br>진료과 후보는 건강보험심사평가원 통계를 기준으로 선정하고 AI Hub 질의응답 데이터를 활용해 순서를 보완했습니다.

### 구축 결과

참조 데이터 버전: `v2.1-20261113`

| 데이터 | 수량 | 데이터 | 수량 |
| --- | ---: | --- | ---: |
| 표준 증상 | 197 | 문진 항목 | 27 |
| 증상 동의어 | 1,598 | 문진 선택지 | 89 |
| 진료과 분류 | 28 | 문진 노출 조건 | 26 |
| 119 주증상 분류 | 33 | 문진 안전 규칙 | 4 |
| 조건별 진료과 매핑 | 3,016 | 다국어 참조 텍스트 | 1,760 |

시드 데이터와 DB 적재 결과의 행 수 일치 여부, 참조 관계, 조회 권한 및 문진 안전 규칙을 검증했습니다.

상세 자료: [데이터 파이프라인](data_pipeline/README.md) / [참조 데이터 적재 검증](data_pipeline/reports/step6_load.md) / [문진 데이터 검증](data_pipeline/reports/step7_intake.md)

## 팀 소개

| 구성원 | 담당 영역 |
| --- | --- |
| 전소현 (팀 대표) | 의료정보 데이터 구축, 적응형 문진 및 진료과 안내 |
| 백강준 | UI/UX, 프론트엔드, 의료기관 검색, 지도, 운영시간 및 길찾기 |
| 조세정 | 회원 인증, 행동 온톨로지 및 개인화, 다국어 UI, 음성 인식 및 합성(STT/TTS) |

## 프로젝트 구조

```text
CapstoneDesign/
├── frontend/
│   ├── app/              # Next.js 페이지 및 API
│   ├── components/       # React 컴포넌트
│   ├── lib/              # 서버 및 데이터 연동
│   ├── locales/          # 다국어 리소스
│   ├── supabase/         # DB 마이그레이션
│   ├── tests/            # 단위 및 회귀 테스트
│   ├── tests-next/       # Next.js 통합 테스트
│   └── docs/             # 기능별 개발 문서
├── care_engine/
│   ├── engine/           # 문진 및 안전 규칙
│   ├── llm/              # LLM 연동 및 출력 검증
│   └── eval/             # 평가 코드
├── data_pipeline/
│   ├── pipeline/        # 데이터 처리 스크립트
│   ├── config/           # 데이터 및 문진 설정
│   ├── db/               # 시드 데이터 및 마이그레이션
│   └── reports/          # 구축 및 검증 보고서
├── voice_service/        # 로컬 음성 서버
├── docs/                 # 프로젝트 문서
│   ├── HearO_Poster.pdf
│   └── HearO_Presentation.pdf
├── dev.cmd               # Windows 통합 실행 스크립트
└── README.md
```

## 실행 및 배포

### 1. 개발 환경

- Node.js 24.15 이상 권장 (Node.js 22 사용 시 22.22.2 이상)
- Git, npm
- Python 3 (데이터 구축), Python 3.11 x64 (Windows 로컬 음성 기능)

### 2. 설치

Windows CMD 기준:

```cmd
git clone https://github.com/sejung03/CapstoneDesign.git
cd CapstoneDesign\frontend
npm ci
copy .env.example .env.local
```

`.env.local`이 이미 존재하는 경우 기존 설정 파일을 덮어쓰지 않습니다.

### 3. 환경변수 설정

`frontend/.env.local`에 기능별 API 키와 연결 정보를 입력합니다.

| 환경변수 | 용도 |
| --- | --- |
| `KAKAO_JAVASCRIPT_KEY` | 지도 SDK 및 장소 검색 |
| `KAKAO_REST_API_KEY` | 카카오 REST API |
| `DATA_SERVICE_KEY` | 병의원 및 약국 공공데이터 |
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase 프로젝트 URL |
| `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` | Supabase 공개 키 |
| `APP_URL` | 앱 접속 주소 |
| `SUPABASE_SECRET_KEY` | 회원 탈퇴 처리용 서버 키 |
| `LLM_PROVIDER` | LLM 제공업체 (`openai` / `mock`) |
| `OPENAI_API_KEY` | OpenAI API 키 |
| `LLM_MODEL` | LLM 모델 설정 (선택) |
| `NEXT_PUBLIC_VOICE_ENABLED` | 음성 기능 활성화 |

- 전체 설정: [`frontend/.env.example`](frontend/.env.example)
- 지도 및 공공데이터: [API 설정 가이드](frontend/docs/SETUP.md)
- 회원 및 DB: [Supabase 설정 가이드](frontend/docs/SUPABASE.md)
- 문진 및 LLM: [Care Engine](care_engine/README.md)
- 배포용 음성 인식: [음성 설정 가이드](frontend/docs/VOICE_PREVIEW.md)

카카오 SDK 허용 도메인과 Supabase OAuth 콜백을 접속 주소에 맞게 등록합니다. <br>회원 기능은 관련 DB 마이그레이션을 적용한 뒤 사용합니다.

### 4. 웹 서비스 실행

```cmd
npm run dev
```

### 5. 로컬 음성 기능 실행 (Windows, 선택)

Windows 한국어 음성을 설치한 후 저장소 루트에서 음성 서버 의존성을 설치합니다.

```cmd
cd voice_service
python -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
cd ..
dev.cmd
```

`dev.cmd`는 웹 서버(3080)와 로컬 음성 서버(3091)를 함께 실행합니다. <br>자세한 설치 및 모델 설정은 [음성 서버 가이드](voice_service/README.md)를 참고하세요.

### 6. 테스트 및 빌드

**Frontend** (`frontend/`)

```bash
npm run check
npm run build
npm run check:next
```

**Care Engine** (`care_engine/`)

```bash
npm test
npm run eval:paths
npm run eval:risk
```

실제 OpenAI API를 사용하는 평가는 [문진 엔진 평가 가이드](care_engine/README.md)를 참고하세요.

### 7. Vercel 배포

- GitHub 저장소를 Vercel에 연결하고 Root Directory를 `frontend`로 지정합니다.
- 빌드에 저장소 상위의 `care_engine`과 `data_pipeline`을 포함할 수 있도록 **Include source files outside of the Root Directory in the Build Step** 옵션을 활성화합니다.
- 필요한 환경변수 및 `APP_URL`을 등록하고 카카오 SDK 허용 도메인과 Supabase 인증 콜백을 설정합니다.
- 배포 후 문진, 의료기관 검색, 인증, 음성 기능 및 모바일 화면을 점검합니다.

상세 자료: [Vercel 배포 가이드](frontend/docs/VERCEL_DEPLOYMENT.md) / [배포 및 모바일 점검](frontend/docs/RELEASE_SMOKE_TEST.md)

## 개인정보 및 이용 안내

- 건강정보 처리 및 저장 동의를 구분하고 Supabase RLS를 통해 계정별 데이터 접근을 관리합니다.
- 외부 AI를 통한 문진 및 음성 인식은 건강정보 처리 동의 범위에 따라 이루어집니다. HearO는 외부 STT에 전달하는 녹음 파일을 자체 저장하지 않습니다.
- 개인화에는 검색 설정, 즐겨찾기, 의료기관 및 진료과 선택 기록 등을 활용합니다.
- 의료기관의 운영 여부는 등록된 시간표 기준으로 표시합니다. 실제 방문 전 해당 기관에 운영시간을 확인하시기 바랍니다.
- 본 서비스는 진료과 및 의료기관 탐색을 위한 캡스톤디자인 프로젝트이며, 질병의 진단과 처방을 제공하지 않습니다. 응급 상황에서는 119에 직접 연락하세요.

## 개발 문서

| 문서 | 내용 |
| --- | --- |
| [Frontend](frontend/README.md) | 웹 앱 개발 및 버전별 변경 이력 |
| [API 설정](frontend/docs/SETUP.md) | 지도, 운영시간, 길찾기 설정 |
| [Care Engine](care_engine/README.md) | 문진 엔진, LLM 및 평가 |
| [Data Pipeline](data_pipeline/README.md) | 의료정보 구축 과정 및 검증 |
| [Supabase](frontend/docs/SUPABASE.md) | 인증 및 DB 연결 |
| [Behavior Ontology](frontend/docs/BEHAVIOR_ONTOLOGY.md) | 행동 모델 및 개인화 규칙 |
| [회원 및 개인화 연동](frontend/docs/TEAM3_INTEGRATION.md) | 인증과 개인화 API 연동 |
| [I18N](frontend/docs/I18N.md) | 다국어 리소스 관리 |
| [Voice Service](voice_service/README.md) | 로컬 한국어 음성 입출력 |
| [배포용 음성 기능](frontend/docs/VOICE_PREVIEW.md) | 외부 STT 및 브라우저 음성 합성 설정 |
| [Vercel Deployment](frontend/docs/VERCEL_DEPLOYMENT.md) | 배포 환경 및 문진 엔진 설정 |
| [Release Smoke Test](frontend/docs/RELEASE_SMOKE_TEST.md) | 모바일 및 배포 환경 점검 항목 |
