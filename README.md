# jinsoochun1000 — Public Repository Index

[github.com/jinsoochun1000](https://github.com/jinsoochun1000)의 public 저장소 **27개**를 주제·기술·AI 도구별로 찾아갈 수 있게 정리한 색인(라우트)입니다.

대부분의 저장소는 **바이브 코딩(Vibe Coding) 비교 실습 저장소**입니다. 같은 요구사항(`prompt.md`)과 개발 규칙(`rules.md`)을 여러 AI 코딩 도구·모델(Claude Code, Codex, Gemini·Antigravity, Cursor, GitHub Copilot)에 주고, 결과물을 하위 폴더에 나란히 둡니다. 하위 폴더는 각각 독립된 프로젝트이며 루트에서 한 번에 빌드하지 않습니다. 실행 방법은 각 저장소의 `README.md`에 있습니다.

> 기준일: 2026-12-14 · 각 저장소의 기본 브랜치(`main`)를 받아 루트·하위 README와 폴더 구성을 확인해 작성했습니다.
> 저장소 27개 모두 원본(fork 없음)이며, 기간은 2026-09-07 ~ 2026-12-14입니다.

---

## 목차

1. [분야별 색인](#1-분야별-색인)
   - [1.1 웹 — .NET / Blazor](#11-웹--net--blazor-5) (5)
   - [1.2 웹 — React / Spring Boot / Express](#12-웹--react--spring-boot--express-4) (4)
   - [1.3 데스크톱 — WPF 3-Tier](#13-데스크톱--wpf-3-tier-4) (4)
   - [1.4 데스크톱 — WinForms / Swing / 콘솔](#14-데스크톱--winforms--swing--콘솔-4) (4)
   - [1.5 모바일 / .NET MAUI](#15-모바일--net-maui-5) (5)
   - [1.6 통신 / 산업 제어](#16-통신--산업-제어-3) (3)
   - [1.7 DB 설계](#17-db-설계-1) (1)
   - [1.8 프로필](#18-프로필-1) (1)
2. [AI 도구별 색인](#2-ai-도구별-색인)
3. [데이터베이스별 색인](#3-데이터베이스별-색인)
4. [전체 목록 (생성일 순)](#4-전체-목록-생성일-순)
5. [참고: GitHub 언어 표시](#5-참고-github-언어-표시)

---

## 1. 분야별 색인

### 1.1 웹 — .NET / Blazor (5)

| 저장소 | 내용 | 주요 스택 | DB |
|---|---|---|---|
| [blazor_webapp_vibe](https://github.com/jinsoochun1000/blazor_webapp_vibe) | Blazor Web App 튜토리얼 모음. Smart EAM 설비보전(`38flash`), SmartFactory CMMS(`argon`, `argon2touch`), 회원·게시판 미니(`38flash_mini`, `efcore10_mini`), Oracle 스키마(`argon_db`)와 MS-SQL 변환(`argon_oracle2mssql`) | .NET 10, MudBlazor, EF Core 10 + Dapper, SignalR | Oracle 21c, MS-SQL |
| [blazor_webapp_1st_vibe](https://github.com/jinsoochun1000/blazor_webapp_1st_vibe) | KMS(지식관리) 로그인·공통코드 CRUD·지식문서를 Blazor WASM / Interactive Server 등 여러 방식으로 구현 | .NET 10, MudBlazor 9, EF Core 10, Dapper, Clean Architecture | Oracle 21c XE |
| [blazor_webapp_2nd_vibe](https://github.com/jinsoochun1000/blazor_webapp_2nd_vibe) | SmartFactory CMMS/MES 설비보전 웹앱 (로그인 SSR + 업무 화면 InteractiveServer), 단일 솔루션 | .NET 10, MudBlazor 9, Dapper + EF Core 10, Clean Architecture 4계층, Dockerfile | Oracle |
| [blazor_efcore10_vibe](https://github.com/jinsoochun1000/blazor_efcore10_vibe) | EF Core 10 학습용 구현 3종: Clean Architecture 상품·고객 CRUD, EF Core 기능 실습(Lab), ERP 축소판(부서·사원·주문) | .NET 10, Blazor Interactive Server, MudBlazor, EF Core 10 Code-First | MS-SQL 2022/2025 |
| [aspnetcore_webapi_vibe](https://github.com/jinsoochun1000/aspnetcore_webapi_vibe) | TutorialBoard — 로그인 기반 CRUD 게시판. Web API 서버 + WinForms 클라이언트 | ASP.NET Core 10 Web API, JWT, Swagger, WinForms, EF Core 10 | Oracle 21c XE |

### 1.2 웹 — React / Spring Boot / Express (4)

| 저장소 | 내용 | 주요 스택 | DB |
|---|---|---|---|
| [react_menu_vibe](https://github.com/jinsoochun1000/react_menu_vibe) | FullDown 메뉴(상단 5그룹 × 좌측 하위 5개, 상단 선택 시 소속 메뉴만 좌측 표시) AI 5종 비교 | React 19, Vite, JS/TS, Vitest(일부) | — (DB 연동 대비 구조) |
| [react_spring_vibe](https://github.com/jinsoochun1000/react_spring_vibe) | React + Spring Boot CRUD 독립 구현 7개(게시판 6, 태스크 관리 1) 비교 | React 19, TypeScript, Spring Boot 3.5 / 4.1, JPA 또는 JdbcTemplate, JWT·세션 인증 | Oracle |
| [watch_later_vibe](https://github.com/jinsoochun1000/watch_later_vibe) | Watch Later — YouTube 영상 URL·메모 공유게시판, 구현 4개 비교 | Spring Boot 3.4 / 4.0, JPA + Querydsl + MyBatis, Flyway, React 19, Ant Design, AG Grid | Oracle (`db_sql/`) |
| [order_b2b_mssql_vibe](https://github.com/jinsoochun1000/order_b2b_mssql_vibe) | B2B 인터넷 주문 시스템: ① DDL 설계 → ② 주문 조회 → ③ 거래처 로그인·주문 CRUD | React (Vite) + Express.js, `mssql`, JWT, JavaScript | MS-SQL |

### 1.3 데스크톱 — WPF 3-Tier (4)

| 저장소 | 내용 | 주요 스택 | DB |
|---|---|---|---|
| [kms_wpf_vibe](https://github.com/jinsoochun1000/kms_wpf_vibe) | 로그인, 권한별 풀다운 메뉴, 공통관리, KMS 지식관리. 중견기업 SI 표준(`antigravity_real`)과 SOHO KMS(`kms_codex`, `soho_gemini38flash`) | WPF + ASP.NET Core 10 Web API, CommunityToolkit.Mvvm, WPF-UI, EF Core 10 | Oracle 21c XE |
| [wpf_3tier_crud_mssql_vibe](https://github.com/jinsoochun1000/wpf_3tier_crud_mssql_vibe) | 3-Tier 게시판 CRUD, AI 도구 5종 비교 (Clean Architecture / 실용 3-Tier 등) | WPF (.NET 10) + ASP.NET Core 10 Web API, WPF-UI, FluentValidation, xUnit | MS-SQL |
| [wpf_3tier_crud_oracle_vibe](https://github.com/jinsoochun1000/wpf_3tier_crud_oracle_vibe) | 3-Tier 게시판 CRUD (작성자만 수정·삭제, 동시 수정 충돌 409, 로그인 시도 제한) | WPF (.NET 10) + ASP.NET Core 10 Web API, WPF-UI, BCrypt, Serilog | Oracle 21c XE |
| [wpf_menu_vibe](https://github.com/jinsoochun1000/wpf_menu_vibe) | FullDown 메뉴의 WPF 버전 (react_menu_vibe와 같은 요구사항) | WPF (.NET 10), MVVM, xUnit(일부) | — |

### 1.4 데스크톱 — WinForms / Swing / 콘솔 (4)

| 저장소 | 내용 | 주요 스택 | DB |
|---|---|---|---|
| [winform_gdi_vibe](https://github.com/jinsoochun1000/winform_gdi_vibe) | GDI+ 그리기 학습 튜토리얼 6종 + 산업현장 물탱크 수위 모니터링(SCADA/HMI 스타일) | WinForms, System.Drawing, .NET Framework 4.5 / .NET 10 | — |
| [stopwatch](https://github.com/jinsoochun1000/stopwatch) | SmartPCWatch — 바탕화면용 소형 시계 + 스톱워치 + 알람 (AI 비교 아님, 실행 파일 포함) | WinForms, .NET Framework 4.0, Win32 P/Invoke | — |
| [java_swing_vibe](https://github.com/jinsoochun1000/java_swing_vibe) | `TB_POST` 조회 + 단계별 Swing 튜토리얼 데스크톱 앱, 구현 7개 비교 | Java Swing, FlatLaf/Nimbus, Maven, JDBC | Oracle |
| [win_installed_program_vibe](https://github.com/jinsoochun1000/win_installed_program_vibe) | Windows 11 레지스트리에서 사용자 설치 프로그램 목록을 읽어 콘솔 표로 출력, 3개 버전 | .NET 콘솔, Registry API | — |

### 1.5 모바일 / .NET MAUI (5)

| 저장소 | 내용 | 주요 스택 | 저장소(로컬 DB) |
|---|---|---|---|
| [android_qr_vibe](https://github.com/jinsoochun1000/android_qr_vibe) | 오프라인 바코드·QR 리더 (실시간 인식, 비프음, 클립보드 복사), 구현 2개 | Kotlin, CameraX, Google ML Kit | — |
| [todolist_android](https://github.com/jinsoochun1000/todolist_android) | iDEA — 할 일 입력·완료·삭제 앱 (단일 프로젝트) | Kotlin, Jetpack Compose (Material 3), MVVM, Room, AGP 9 | SQLite (Room) |
| [todolist_sqlite_vibe](https://github.com/jinsoochun1000/todolist_sqlite_vibe) | 심플메모 — SQLite 한 줄 메모장을 Android 앱과 React 웹앱으로 구현 | Kotlin + SQLiteOpenHelper / React 19 + Express 5 + `node:sqlite` | SQLite |
| [tiki_bprecord](https://github.com/jinsoochun1000/tiki_bprecord) | 혈압·혈당 기록 앱 (오프라인 전용, 클라우드 백업 차단), 구현 2개 | .NET MAUI (Android), Clean Architecture, xUnit | SQLite |
| [tiki_json2xml_converter](https://github.com/jinsoochun1000/tiki_json2xml_converter) | JSON ↔ XML 양방향 변환 데스크톱 앱, 작업 이력 저장·재편집 | .NET MAUI Blazor Hybrid (Windows 우선), .NET 10 | SQLite |

### 1.6 통신 / 산업 제어 (3)

| 저장소 | 내용 | 주요 스택 |
|---|---|---|
| [tcpip_socket_cs_vibe](https://github.com/jinsoochun1000/tcpip_socket_cs_vibe) | C# TCP 소켓 단계별 학습. `v1` 동기 에코 콘솔(rev1/rev2), `v2_argon` 비동기 라이브러리 + 콘솔 Step 1~4 + WinForms 워크벤치(Hex 패킷 인스펙터) | .NET Framework 4.7.2 / .NET 8, `TcpListener`/`TcpClient`, 길이 접두 프레이밍 |
| [websocket_vibe](https://github.com/jinsoochun1000/websocket_vibe) | 같은 프롬프트로 만든 WebSocket 에코·채팅 튜토리얼 5종 (+ 기존 예제 `legacy/`) | 브라우저 `WebSocket` + Node.js `ws`, 일부 Python 서버 |
| [plc_tutorial](https://github.com/jinsoochun1000/plc_tutorial) | PC(MES/HMI) ↔ 미쓰비시 MELSEC PLC 실시간 모니터링(M 비트/D 워드)과 작업지시 핸드셰이크. 가상 시뮬레이터 내장 | .NET 8 WPF, MC Protocol 3E Frame (Binary) TCP |

### 1.7 DB 설계 (1)

| 저장소 | 내용 | 주요 스택 |
|---|---|---|
| [doc2ddl_vibe](https://github.com/jinsoochun1000/doc2ddl_vibe) | Word 이력서(`이력서.docx`)를 분석해 Oracle DDL과 데이터 적재 스크립트를 만든 결과 8종 비교 (테이블 7~8개, 정규화 방식 차이) | Oracle SQL, PL/SQL |

### 1.8 프로필 (1)

| 저장소 | 내용 |
|---|---|
| [jinsoochun1000](https://github.com/jinsoochun1000/jinsoochun1000) | GitHub 프로필 저장소. 이 색인 문서(README)와 모델별 작성본(`hydrogen/`, `sonnect55/`)을 둡니다. |

---

## 2. AI 도구별 색인

여러 AI 도구로 같은 요구사항을 구현한 저장소입니다. ●는 해당 도구로 만든 하위 폴더가 있다는 뜻이며, 괄호 안은 폴더 이름입니다.

| 저장소 | Claude | Codex | Gemini · Antigravity | Cursor | Copilot |
|---|:-:|:-:|:-:|:-:|:-:|
| [doc2ddl_vibe](https://github.com/jinsoochun1000/doc2ddl_vibe) | ● (`claude`, `claude_app`, `claude_app_opus55`) | ● (`codex`, `codex_app`) | ● (`gemini`) | ● (`cursor`) | ● (`copilot`) |
| [java_swing_vibe](https://github.com/jinsoochun1000/java_swing_vibe) | ● (`claude_opus55`, `claude_vsc_opus55`) | ● (`codex_gpt6astra`, `codex_vsc_astra`) | ● (`gemini38flash`) | ● (`cursor_grok46`) | ● (`copilot_vsc`) |
| [react_menu_vibe](https://github.com/jinsoochun1000/react_menu_vibe) | ● (`claude_opus55`) | ● (`codex_astra`) | ● (`gemini38flash`) | ● (`cursor_grok47`) | ● (`copilot`) |
| [react_spring_vibe](https://github.com/jinsoochun1000/react_spring_vibe) | ● (`claude_opus55`, `claude_sonnet55`, `claude_vsc_*`) | ● (`codex_gpt6astra`, `codex_vsc_astra`) | ● (`gemini38flash`) | ● (`cursor_grok47`) | ● (`copilot_vsc`) |
| [websocket_vibe](https://github.com/jinsoochun1000/websocket_vibe) | ● (`claudecode_opus55`) | ● (`codex_astra`) | ● (`antigravity_gemini38flash`) | ● (`cursor_grok47`) | ● (`github_copilot`) |
| [wpf_menu_vibe](https://github.com/jinsoochun1000/wpf_menu_vibe) | ● (`claude_opus55`) | ● (`codex_astra`) | ● (`antigravity`, `gemini38flash`) | ● (`cursor_grok47`) | |
| [winform_gdi_vibe](https://github.com/jinsoochun1000/winform_gdi_vibe) | ● (`net45_gdi_tutorial_claude`) | ● (`net10_gdi_codex` 외 2) | ● (`antigravity_net100`, `antigravity_tank_level`) | ● (`net45_gdi_tutorial_cursor`) | |
| [order_b2b_mssql_vibe](https://github.com/jinsoochun1000/order_b2b_mssql_vibe) | ● (`vsc_claude/opus55_medium`) | ● (`vsc_codex/gpt6_astra_medium`) | ● (`antigravity/gemini31pro_high`, `gemini38frash_high`) | ● (`cursor/` 아래 모델 5개) | |
| [wpf_3tier_crud_mssql_vibe](https://github.com/jinsoochun1000/wpf_3tier_crud_mssql_vibe) | | ● (`codex`, `codex_vs`) | ● (`antigravity`, `antigravity_ide`) | | ● (`copilot_vs`) |
| [blazor_efcore10_vibe](https://github.com/jinsoochun1000/blazor_efcore10_vibe) | ● (`opus55`) | | ● (`gemini38f`) | | |
| [tiki_bprecord](https://github.com/jinsoochun1000/tiki_bprecord) | ● (`claudecode/opus55`) | | ● (`gemini4/hydrogen`) | | |
| [kms_wpf_vibe](https://github.com/jinsoochun1000/kms_wpf_vibe) | | ● (`kms_codex`) | ● (`antigravity_real`, `soho_gemini38flash`) | | |
| [watch_later_vibe](https://github.com/jinsoochun1000/watch_later_vibe) | | ● (`codex_astra`, `codex_vs_astra`) | ● (`antigravity_gemini38`, `antigravity_ide_gemini38`) | | |
| [wpf_3tier_crud_oracle_vibe](https://github.com/jinsoochun1000/wpf_3tier_crud_oracle_vibe) | | ● (`codex_vs`) | ● (`antigravity_ide`) | | |
| [win_installed_program_vibe](https://github.com/jinsoochun1000/win_installed_program_vibe) | | ● (`Windows11.PG.List.Codex`) | | ● (`Windows11_Program_List_Cursor`) | |
| [android_qr_vibe](https://github.com/jinsoochun1000/android_qr_vibe) | | | ● (`gemini38flash`) | ● (`cursor_grok47`) | |
| [todolist_sqlite_vibe](https://github.com/jinsoochun1000/todolist_sqlite_vibe) | | | ● (`antigravity_ide_*/gemini38fresh`) | ○ (요구사항 문서만) | |
| [blazor_webapp_1st_vibe](https://github.com/jinsoochun1000/blazor_webapp_1st_vibe) | | | ● (`antigravity_*` 3개) | | |
| [aspnetcore_webapi_vibe](https://github.com/jinsoochun1000/aspnetcore_webapi_vibe) | | | ● (`antigravity_ide/gemini38`) | | |
| [tiki_json2xml_converter](https://github.com/jinsoochun1000/tiki_json2xml_converter) | ● (`v1_opus55`, 채택본) | | | | |

- 폴더 이름에 도구가 드러나지 않는 구현(예: `blazor_webapp_vibe`의 `argon*`, `tcpip_socket_cs_vibe`의 `v2_argon`, `win_installed_program_vibe`의 `Windows11.PG.List`)은 표에서 뺐습니다.
- 폴더 이름의 모델 표기(`opus55`, `gpt6astra`, `gemini38flash`, `grok47` 등)는 저장소에 적힌 그대로입니다.

---

## 3. 데이터베이스별 색인

| DB | 저장소 |
|---|---|
| **Oracle 21c XE** | [blazor_webapp_vibe](https://github.com/jinsoochun1000/blazor_webapp_vibe), [blazor_webapp_1st_vibe](https://github.com/jinsoochun1000/blazor_webapp_1st_vibe), [blazor_webapp_2nd_vibe](https://github.com/jinsoochun1000/blazor_webapp_2nd_vibe), [aspnetcore_webapi_vibe](https://github.com/jinsoochun1000/aspnetcore_webapi_vibe), [kms_wpf_vibe](https://github.com/jinsoochun1000/kms_wpf_vibe), [wpf_3tier_crud_oracle_vibe](https://github.com/jinsoochun1000/wpf_3tier_crud_oracle_vibe), [react_spring_vibe](https://github.com/jinsoochun1000/react_spring_vibe), [watch_later_vibe](https://github.com/jinsoochun1000/watch_later_vibe), [java_swing_vibe](https://github.com/jinsoochun1000/java_swing_vibe), [doc2ddl_vibe](https://github.com/jinsoochun1000/doc2ddl_vibe) |
| **MS-SQL Server** | [blazor_efcore10_vibe](https://github.com/jinsoochun1000/blazor_efcore10_vibe), [wpf_3tier_crud_mssql_vibe](https://github.com/jinsoochun1000/wpf_3tier_crud_mssql_vibe), [order_b2b_mssql_vibe](https://github.com/jinsoochun1000/order_b2b_mssql_vibe), [blazor_webapp_vibe](https://github.com/jinsoochun1000/blazor_webapp_vibe) (`argon_oracle2mssql`) |
| **SQLite** | [todolist_android](https://github.com/jinsoochun1000/todolist_android), [todolist_sqlite_vibe](https://github.com/jinsoochun1000/todolist_sqlite_vibe), [tiki_bprecord](https://github.com/jinsoochun1000/tiki_bprecord), [tiki_json2xml_converter](https://github.com/jinsoochun1000/tiki_json2xml_converter) |
| **DB 없음** | [react_menu_vibe](https://github.com/jinsoochun1000/react_menu_vibe), [wpf_menu_vibe](https://github.com/jinsoochun1000/wpf_menu_vibe), [winform_gdi_vibe](https://github.com/jinsoochun1000/winform_gdi_vibe), [stopwatch](https://github.com/jinsoochun1000/stopwatch), [win_installed_program_vibe](https://github.com/jinsoochun1000/win_installed_program_vibe), [android_qr_vibe](https://github.com/jinsoochun1000/android_qr_vibe), [tcpip_socket_cs_vibe](https://github.com/jinsoochun1000/tcpip_socket_cs_vibe), [websocket_vibe](https://github.com/jinsoochun1000/websocket_vibe), [plc_tutorial](https://github.com/jinsoochun1000/plc_tutorial) |

---

## 4. 전체 목록 (생성일 순)

| # | 저장소 | 분야 | GitHub 언어 | 생성일 | 최근 푸시 |
|--:|---|---|---|---|---|
| 1 | [jinsoochun1000](https://github.com/jinsoochun1000/jinsoochun1000) | 프로필 | — | 2026-09-07 | 2026-12-14 |
| 2 | [winform_gdi_vibe](https://github.com/jinsoochun1000/winform_gdi_vibe) | WinForms | C# | 2026-09-16 | 2026-12-03 |
| 3 | [wpf_menu_vibe](https://github.com/jinsoochun1000/wpf_menu_vibe) | WPF | C# | 2026-09-16 | 2026-10-04 |
| 4 | [react_menu_vibe](https://github.com/jinsoochun1000/react_menu_vibe) | React | TypeScript | 2026-09-16 | 2026-10-04 |
| 5 | [win_installed_program_vibe](https://github.com/jinsoochun1000/win_installed_program_vibe) | 콘솔 | C# | 2026-09-16 | 2026-12-01 |
| 6 | [todolist_sqlite_vibe](https://github.com/jinsoochun1000/todolist_sqlite_vibe) | Android / React | JavaScript | 2026-09-18 | 2026-12-02 |
| 7 | [order_b2b_mssql_vibe](https://github.com/jinsoochun1000/order_b2b_mssql_vibe) | React + Express | JavaScript | 2026-09-29 | 2026-12-02 |
| 8 | [tcpip_socket_cs_vibe](https://github.com/jinsoochun1000/tcpip_socket_cs_vibe) | 통신 | C# | 2026-10-01 | 2026-12-04 |
| 9 | [websocket_vibe](https://github.com/jinsoochun1000/websocket_vibe) | 통신 | HTML | 2026-10-03 | 2026-12-04 |
| 10 | [doc2ddl_vibe](https://github.com/jinsoochun1000/doc2ddl_vibe) | DB 설계 | PLSQL | 2026-10-04 | 2026-10-04 |
| 11 | [android_qr_vibe](https://github.com/jinsoochun1000/android_qr_vibe) | Android | Kotlin | 2026-10-05 | 2026-10-10 |
| 12 | [react_spring_vibe](https://github.com/jinsoochun1000/react_spring_vibe) | React + Spring | TypeScript | 2026-10-05 | 2026-12-02 |
| 13 | [java_swing_vibe](https://github.com/jinsoochun1000/java_swing_vibe) | Swing | Java | 2026-10-06 | 2026-12-02 |
| 14 | [watch_later_vibe](https://github.com/jinsoochun1000/watch_later_vibe) | React + Spring | Java | 2026-10-08 | 2026-12-02 |
| 15 | [stopwatch](https://github.com/jinsoochun1000/stopwatch) | WinForms | C# | 2026-10-08 | 2026-12-02 |
| 16 | [wpf_3tier_crud_mssql_vibe](https://github.com/jinsoochun1000/wpf_3tier_crud_mssql_vibe) | WPF 3-Tier | C# | 2026-10-09 | 2026-12-02 |
| 17 | [wpf_3tier_crud_oracle_vibe](https://github.com/jinsoochun1000/wpf_3tier_crud_oracle_vibe) | WPF 3-Tier | C# | 2026-10-10 | 2026-12-02 |
| 18 | [kms_wpf_vibe](https://github.com/jinsoochun1000/kms_wpf_vibe) | WPF 3-Tier | C# | 2026-10-10 | 2026-12-02 |
| 19 | [blazor_webapp_1st_vibe](https://github.com/jinsoochun1000/blazor_webapp_1st_vibe) | Blazor | C# | 2026-10-14 | 2026-12-02 |
| 20 | [aspnetcore_webapi_vibe](https://github.com/jinsoochun1000/aspnetcore_webapi_vibe) | Web API | C# | 2026-10-15 | 2026-12-02 |
| 21 | [blazor_webapp_vibe](https://github.com/jinsoochun1000/blazor_webapp_vibe) | Blazor | PLSQL | 2026-10-16 | 2026-12-02 |
| 22 | [blazor_efcore10_vibe](https://github.com/jinsoochun1000/blazor_efcore10_vibe) | Blazor | C# | 2026-10-18 | 2026-12-02 |
| 23 | [blazor_webapp_2nd_vibe](https://github.com/jinsoochun1000/blazor_webapp_2nd_vibe) | Blazor | HTML | 2026-10-21 | 2026-12-02 |
| 24 | [todolist_android](https://github.com/jinsoochun1000/todolist_android) | Android | Kotlin | 2026-11-02 | 2026-12-02 |
| 25 | [plc_tutorial](https://github.com/jinsoochun1000/plc_tutorial) | 산업 제어 | C# | 2026-12-02 | 2026-12-03 |
| 26 | [tiki_json2xml_converter](https://github.com/jinsoochun1000/tiki_json2xml_converter) | .NET MAUI | C# | 2026-12-03 | 2026-12-05 |
| 27 | [tiki_bprecord](https://github.com/jinsoochun1000/tiki_bprecord) | .NET MAUI (Android) | C# | 2026-12-10 | 2026-12-13 |

---

## 5. 참고: GitHub 언어 표시

GitHub의 언어 표시는 파일 용량 기준이라 실제 주 언어와 다른 경우가 있습니다.

| 저장소 | GitHub 표시 | 실제 주 언어 | 이유 |
|---|---|---|---|
| [blazor_webapp_vibe](https://github.com/jinsoochun1000/blazor_webapp_vibe) | PLSQL | C# | `argon_db` 등의 대용량 Oracle 스크립트 |
| [blazor_webapp_2nd_vibe](https://github.com/jinsoochun1000/blazor_webapp_2nd_vibe) | HTML | C# (Blazor) | `.razor` 파일이 GitHub에서 HTML 계열로 집계됨 |
| [websocket_vibe](https://github.com/jinsoochun1000/websocket_vibe) | HTML | JavaScript + HTML | 클라이언트가 `index.html` 단일 파일 |
| [watch_later_vibe](https://github.com/jinsoochun1000/watch_later_vibe) | Java | Java + TypeScript | Spring Boot 백엔드 + React 프론트엔드 |
| [todolist_sqlite_vibe](https://github.com/jinsoochun1000/todolist_sqlite_vibe) | JavaScript | JavaScript + Kotlin | Android 앱과 React 웹앱이 함께 있음 |
| [tiki_bprecord](https://github.com/jinsoochun1000/tiki_bprecord) | C# | C# (.NET MAUI) | Kotlin이 아닌 MAUI로 만든 Android 앱 |

언어 분포(GitHub 표시 기준): C# 14 · TypeScript 2 · JavaScript 2 · Java 2 · Kotlin 2 · HTML 2 · PLSQL 2 · 없음 1
