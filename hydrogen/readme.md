# jinsoochun1000 — GitHub Public Repository Index

> **GitHub Profile**: [https://github.com/jinsoochun1000](https://github.com/jinsoochun1000)  
> **분석 기준일**: 2026-12-14  
> **총 공개 저장소 수**: 27개 (모두 원본 저장소, Fork 없음)

이 문서는 [`jinsoochun1000`](https://github.com/jinsoochun1000) 계정의 공개 저장소 27개를 전수 조사하여 정리한 **색인(Index) 문서**입니다.  
다수의 저장소가 동일한 요구사항(`prompt.md`, `rules.md`)을 여러 AI 코딩 도구·모델(Antigravity, Claude Code, Codex, Cursor, GitHub Copilot 등)로 구현·비교하는 **바이브 코딩(Vibe Coding) 벤치마크 및 학습 아카이브** 성격을 띠며, 그 외에도 실무형 데스크톱·웹·PLC·모바일 앱 프로젝트들이 포함되어 있습니다.

---

## 목차

1. [요약 통계](#1-요약-통계)
2. [분야별 저장소 색인](#2-분야별-저장소-색인)
   - [2.1 .NET / Blazor 웹 & API (5개)](#21-net--blazor-웹--api-5개)
   - [2.2 Windows 데스크톱 & 3-Tier 아키텍처 (8개)](#22-windows-데스크톱--3-tier-아키텍처-8개)
   - [2.3 산업 제어(PLC) & 네트워크 통신 (3개)](#23-산업-제어plc--네트워크-통신-3개)
   - [2.4 Java / Spring Boot / React 풀스택 & 웹 (5개)](#24-java--spring-boot--react-풀스택--웹-5개)
   - [2.5 모바일(Android) & 메모 앱 (4개)](#25-모바일android--메모-앱-4개)
   - [2.6 데이터베이스 모델링 / SQL (1개)](#26-데이터베이스-모델링--sql-1개)
   - [2.7 GitHub 프로필 (1개)](#27-github-프로필-1개)
3. [전체 저장소 일람 (최신 푸시 순)](#3-전체-저장소-일람-최신-푸시-순)

---

## 1. 요약 통계

### 분야별 분포

| 분야 | 저장소 수 | 주요 키워드 |
|---|---:|---|
| .NET / Blazor 웹 & API | 5 | `.NET 10`, `Blazor`, `MudBlazor`, `EF Core 10`, `Dapper`, `ASP.NET Core Web API` |
| Windows 데스크톱 & 3-Tier | 8 | `WPF`, `WinForms`, `GDI+`, `.NET MAUI Blazor Hybrid`, `Oracle 21c`, `MS-SQL` |
| 산업 제어(PLC) & 네트워크 | 3 | `MELSEC PLC`, `MC Protocol 3E`, `TCP Socket`, `WebSocket` |
| Java / Spring Boot / React | 5 | `React`, `TypeScript`, `Spring Boot`, `Express.js`, `Java Swing` |
| 모바일(Android) & 메모 앱 | 4 | `Kotlin`, `Jetpack Compose`, `Room`, `ML Kit`, `CameraX`, `SQLite` |
| 데이터베이스 모델링 / SQL | 1 | `Oracle DDL`, `PL/SQL`, `문서→스키마 변환` |
| GitHub 프로필 | 1 | `Profile README` |
| **합계** | **27** | |

### GitHub 주 사용 언어 표기 기준

| 언어 (GitHub API 기준) | 저장소 수 |
|---|---:|
| C# | 14 |
| Java | 2 |
| JavaScript | 2 |
| TypeScript | 2 |
| Kotlin | 2 |
| PLSQL | 2 |
| HTML | 2 |
| 미지정 (`-`) | 1 |

> *참고: `blazor_webapp_2nd_vibe`(HTML), `blazor_webapp_vibe`(PLSQL), `tiki_bprecord`(C#), `websocket_vibe`(HTML) 등은 실제 주 코드 외에 포함된 마크업·SQL 스크립트·솔루션 비중 때문에 GitHub 자동 언어 분류가 다르게 표기된 경우가 있습니다.*

---

## 2. 분야별 저장소 색인

### 2.1 .NET / Blazor 웹 & API (5개)

| 저장소 | 언어 | 최근 푸시 | 핵심 내용 및 기술 스택 |
|---|---|---|---|
| [blazor_webapp_1st_vibe](https://github.com/jinsoochun1000/blazor_webapp_1st_vibe) | C# | 2026-12-02 | **.NET 10 Blazor + MudBlazor + Oracle 21c XE** 기반 KMS(지식관리시스템: 로그인, 공통코드, 지식문서)를 여러 AI 코딩 도구/모델로 구현해 비교한 실습 모음 (`db/`, `antigravity_gemini38flash/`, `antigravity_ide_gemini38/` 등 독립 솔루션 포함). |
| [blazor_webapp_2nd_vibe](https://github.com/jinsoochun1000/blazor_webapp_2nd_vibe) | HTML | 2026-12-02 | **SmartFactory CMMS (설비보전/MES)** 웹 앱 튜토리얼. `.NET 10` Blazor Web App 하이브리드 렌더링(로그인 SSR + 업무 화면 InteractiveServer), `MudBlazor 9`, `Dapper` + `EF Core 10` 하이브리드 데이터 접근 적용. |
| [blazor_webapp_vibe](https://github.com/jinsoochun1000/blazor_webapp_vibe) | PLSQL | 2026-12-02 | `.NET 10` Blazor Web App + `MudBlazor` + `EF Core 10` + `Dapper` + `Oracle 21c / MS-SQL` 기반 **Smart EAM / CMMS 설비보전** 튜토리얼 모음 (`38flash`, `argon`, `argon2touch` 등 독립 솔루션 포함). |
| [blazor_efcore10_vibe](https://github.com/jinsoochun1000/blazor_efcore10_vibe) | C# | 2026-12-02 | `.NET 10` Blazor Web App(Interactive Server) + `EF Core 10` + `MudBlazor 9.11` + `MS-SQL Server` 학습용 저장소. Clean Architecture(`clean_blazor_efcore`), 기능 실습(`gemini38f`), 실무형 ERP 축소판(`opus55`) 3종 비교. |
| [aspnetcore_webapi_vibe](https://github.com/jinsoochun1000/aspnetcore_webapi_vibe) | C# | 2026-12-02 | `ASP.NET Core 10 Web API`(JWT Bearer 인증, Swagger) + `WinForms` 클라이언트 + `Oracle 21c XE`(`EF Core 10`) 기반 로그인 및 CRUD 게시판 튜토리얼(`TutorialBoard`). |

---

### 2.2 Windows 데스크톱 & 3-Tier 아키텍처 (8개)

| 저장소 | 언어 | 최근 푸시 | 핵심 내용 및 기술 스택 |
|---|---|---|---|
| [tiki_json2xml_converter](https://github.com/jinsoochun1000/tiki_json2xml_converter) | C# | 2026-12-05 | **.NET MAUI Blazor Hybrid**(`.NET 10`, Windows WinUI 1차 타깃)로 제작한 **JSON ↔ XML 양방향 변환** 데스크톱 앱. 변환 작업을 로컬 SQLite에 저장·재편집 지원. |
| [kms_wpf_vibe](https://github.com/jinsoochun1000/kms_wpf_vibe) | C# | 2026-12-02 | **WPF + ASP.NET Core Web API + Oracle 21c XE** 기반 로그인, 권한별 풀다운 메뉴, 공통관리, KMS 지식관리 시스템을 AI 도구별로 구현 비교 (`antigravity_real`, `kms_codex`, `soho_gemini38flash`). |
| [wpf_3tier_crud_oracle_vibe](https://github.com/jinsoochun1000/wpf_3tier_crud_oracle_vibe) | C# | 2026-12-02 | **WPF(.NET 10) + ASP.NET Core 10 Web API + Oracle 21c XE** 3-Tier 게시판 튜토리얼 (`antigravity_ide`, `codex_vs` 2개 하위 프로젝트로 구성). |
| [wpf_3tier_crud_mssql_vibe](https://github.com/jinsoochun1000/wpf_3tier_crud_mssql_vibe) | C# | 2026-12-02 | **WPF(.NET 10) + ASP.NET Core 10 Web API + MS-SQL Server** 3-Tier 게시판 애플리케이션을 5가지 AI 어시스턴트/환경(Antigravity, Codex, Copilot 등)으로 구현·비교 분석. |
| [wpf_menu_vibe](https://github.com/jinsoochun1000/wpf_menu_vibe) | C# | 2026-10-04 | `.NET 10` **WPF FullDown Menu** (상단 5개 그룹 × 좌측 5개 하위 메뉴 연동) 사양을 다양한 AI 모델로 구현·비교 분석한 저장소. |
| [winform_gdi_vibe](https://github.com/jinsoochun1000/winform_gdi_vibe) | C# | 2026-12-03 | C# **WinForms + GDI+(`System.Drawing`)** 학습용 대화형 튜토리얼 및 산업현장 **물탱크 수위 모니터링(SCADA/HMI)** 샘플을 AI 코딩 도구별로 생성·비교. |
| [stopwatch](https://github.com/jinsoochun1000/stopwatch) | C# | 2026-12-02 | `.NET Framework 4.0` WinForms 기반 바탕화면 상주형 미니 **시계 + 스톱워치 + 알람** 앱(`SmartPCWatch`). 타이틀바 없는 소형 창(184×161) 및 P/Invoke 활용. |
| [win_installed_program_vibe](https://github.com/jinsoochun1000/win_installed_program_vibe) | C# | 2026-12-01 | Windows 11 레지스트리에서 **설치된 프로그램 목록**을 읽어 콘솔 표로 출력하는 .NET 콘솔 앱 3종 비교 저장소. |

---

### 2.3 산업 제어(PLC) & 네트워크 통신 (3개)

| 저장소 | 언어 | 최근 푸시 | 핵심 내용 및 기술 스택 |
|---|---|---|---|
| [plc_tutorial](https://github.com/jinsoochun1000/plc_tutorial) | C# | 2026-12-03 | `.NET 8` WPF 기반 **미쓰비시 MELSEC PLC 실시간 모니터링(M 비트 / D 워드)** 및 작업지시 핸드셰이크 튜토리얼. 가상 시뮬레이터와 **MC Protocol 3E Frame (Binary) TCP** 드라이버 전환 지원. |
| [tcpip_socket_cs_vibe](https://github.com/jinsoochun1000/tcpip_socket_cs_vibe) | C# | 2026-12-04 | C# TCP 소켓 통신 단계별 학습 저장소. `v1`(.NET Framework 4.7.2 동기 블로킹 `Socket`)과 `v2_argon`(.NET 8 비동기 `TcpListener`/`TcpClient`, 길이 접두 프레이밍, WinForms 패킷 인스펙터) 제공. |
| [websocket_vibe](https://github.com/jinsoochun1000/websocket_vibe) | HTML | 2026-12-04 | 브라우저 내장 `WebSocket` API + Node.js(`ws`)/Python 서버 기반 **WebSocket 튜토리얼**(에코, 채팅, 인스펙터 등)을 Cursor, Antigravity, Claude Code, Codex, Copilot 별로 구현 비교. |

---

### 2.4 Java / Spring Boot / React 풀스택 & 웹 (5개)

| 저장소 | 언어 | 최근 푸시 | 핵심 내용 및 기술 스택 |
|---|---|---|---|
| [order_b2b_mssql_vibe](https://github.com/jinsoochun1000/order_b2b_mssql_vibe) | JavaScript | 2026-12-02 | **React (Vite) + Express.js + `mssql` + MS-SQL Server** (CRUD 과제 JWT 인증 포함) 기반 B2B 인터넷 주문 시스템을 여러 AI 도구/모델별로 구현 비교. |
| [react_spring_vibe](https://github.com/jinsoochun1000/react_spring_vibe) | TypeScript | 2026-12-02 | **React + Java Spring Boot + Oracle** 기반 7개 독립 CRUD 프로젝트(게시판 6개 + 태스크 관리 1개) 비교 저장소. JPA, MyBatis, JDBC, JWT/세션 등 다양한 백엔드 패턴 포함. |
| [watch_later_vibe](https://github.com/jinsoochun1000/watch_later_vibe) | Java | 2026-12-02 | **YouTube 영상 공유게시판(Watch Later)** 요구사항을 Spring Boot(Flyway/MyBatis 등) + 프론트엔드 기반 4개 독립 프로젝트로 구현 비교. |
| [java_swing_vibe](https://github.com/jinsoochun1000/java_swing_vibe) | Java | 2026-12-02 | **Java Swing + Oracle(`TB_POST`)** 조회 데스크톱 애플리케이션을 Claude, Codex, Copilot, Cursor, Gemini 등 다양한 AI 모델로 구현해 아키텍처·UI를 비교 분석. |
| [react_menu_vibe](https://github.com/jinsoochun1000/react_menu_vibe) | TypeScript | 2026-10-04 | **React FullDown Menu** (상단 5개 그룹 × 좌측 5개 하위 메뉴 연동) 사양을 다양한 AI 모델로 구현·비교 분석한 저장소. |

---

### 2.5 모바일(Android) & 메모 앱 (4개)

| 저장소 | 언어 | 최근 푸시 | 핵심 내용 및 기술 스택 |
|---|---|---|---|
| [tiki_bprecord](https://github.com/jinsoochun1000/tiki_bprecord) | C# | 2026-12-13 | **오프라인 전용 혈압·혈당 기록 Android 앱**. `claudecode/opus55`(`com.bprecord.app`)와 `gemini4/hydrogen`(`com.tikibp.healthlog`) 두 AI 에이전트 구현체와 비교 문서 수록. |
| [todolist_android](https://github.com/jinsoochun1000/todolist_android) | Kotlin | 2026-12-02 | **Kotlin + Jetpack Compose(Material 3) + MVVM + Room(SQLite)** 기반 오프라인 할 일/아이디어 메모 Android 앱(`iDEA`). |
| [android_qr_vibe](https://github.com/jinsoochun1000/android_qr_vibe) | Kotlin | 2026-10-10 | **Google ML Kit + Jetpack CameraX** 기반 오프라인 바코드/QR 코드 리더 Android 앱 2종(`cursor_grok47`, `gemini38flash`) 구현 및 아키텍처 비교. |
| [todolist_sqlite_vibe](https://github.com/jinsoochun1000/todolist_sqlite_vibe) | JavaScript | 2026-12-02 | **"심플메모(simplememo)"** SQLite 한줄 메모장 요구사항을 Android 네이티브(`Kotlin + SQLiteOpenHelper`)와 React 웹앱(`Vite + Express + node:sqlite`)으로 구현 비교. |

---

### 2.6 데이터베이스 모델링 / SQL (1개)

| 저장소 | 언어 | 최근 푸시 | 핵심 내용 및 기술 스택 |
|---|---|---|---|
| [doc2ddl_vibe](https://github.com/jinsoochun1000/doc2ddl_vibe) | PLSQL | 2026-10-04 | 비정형 Word 이력서(`이력서.docx`)를 분석해 **Oracle DBMS용 DDL 스키마 및 데이터 적재 스크립트**를 작성한 8개 AI 모델/어시스턴트 결과물 비교 저장소. |

---

### 2.7 GitHub 프로필 (1개)

| 저장소 | 언어 | 최근 푸시 | 핵심 내용 |
|---|---|---|---|
| [jinsoochun1000](https://github.com/jinsoochun1000/jinsoochun1000) | - | 2026-11-09 | GitHub 프로필 페이지(`README.md`)용 특수 루트 저장소. |

---

## 3. 전체 저장소 일람 (최신 푸시 순)

| # | 저장소명 | 분야 | 언어 | 생성일 | 최근 푸시 |
|---:|---|---|---|---|---|
| 1 | [tiki_bprecord](https://github.com/jinsoochun1000/tiki_bprecord) | 모바일(Android) | C# | 2026-12-10 | 2026-12-13 |
| 2 | [tiki_json2xml_converter](https://github.com/jinsoochun1000/tiki_json2xml_converter) | 데스크톱 (MAUI) | C# | 2026-12-03 | 2026-12-05 |
| 3 | [tcpip_socket_cs_vibe](https://github.com/jinsoochun1000/tcpip_socket_cs_vibe) | 네트워크 통신 | C# | 2026-10-01 | 2026-12-04 |
| 4 | [websocket_vibe](https://github.com/jinsoochun1000/websocket_vibe) | 네트워크 통신 | HTML | 2026-10-03 | 2026-12-04 |
| 5 | [plc_tutorial](https://github.com/jinsoochun1000/plc_tutorial) | 산업 제어(PLC) | C# | 2026-12-02 | 2026-12-03 |
| 6 | [winform_gdi_vibe](https://github.com/jinsoochun1000/winform_gdi_vibe) | 데스크톱 (WinForms) | C# | 2026-09-16 | 2026-12-03 |
| 7 | [stopwatch](https://github.com/jinsoochun1000/stopwatch) | 데스크톱 (WinForms) | C# | 2026-10-08 | 2026-12-02 |
| 8 | [blazor_webapp_1st_vibe](https://github.com/jinsoochun1000/blazor_webapp_1st_vibe) | .NET / Blazor | C# | 2026-10-14 | 2026-12-02 |
| 9 | [blazor_efcore10_vibe](https://github.com/jinsoochun1000/blazor_efcore10_vibe) | .NET / Blazor | C# | 2026-10-18 | 2026-12-02 |
| 10 | [blazor_webapp_2nd_vibe](https://github.com/jinsoochun1000/blazor_webapp_2nd_vibe) | .NET / Blazor | HTML | 2026-10-21 | 2026-12-02 |
| 11 | [blazor_webapp_vibe](https://github.com/jinsoochun1000/blazor_webapp_vibe) | .NET / Blazor | PLSQL | 2026-10-16 | 2026-12-02 |
| 12 | [kms_wpf_vibe](https://github.com/jinsoochun1000/kms_wpf_vibe) | 데스크톱 & 3-Tier | C# | 2026-10-10 | 2026-12-02 |
| 13 | [aspnetcore_webapi_vibe](https://github.com/jinsoochun1000/aspnetcore_webapi_vibe) | .NET / Web API | C# | 2026-10-15 | 2026-12-02 |
| 14 | [wpf_3tier_crud_oracle_vibe](https://github.com/jinsoochun1000/wpf_3tier_crud_oracle_vibe) | 데스크톱 & 3-Tier | C# | 2026-10-10 | 2026-12-02 |
| 15 | [wpf_3tier_crud_mssql_vibe](https://github.com/jinsoochun1000/wpf_3tier_crud_mssql_vibe) | 데스크톱 & 3-Tier | C# | 2026-10-09 | 2026-12-02 |
| 16 | [order_b2b_mssql_vibe](https://github.com/jinsoochun1000/order_b2b_mssql_vibe) | React / Express | JavaScript | 2026-09-29 | 2026-12-02 |
| 17 | [react_spring_vibe](https://github.com/jinsoochun1000/react_spring_vibe) | React / Spring | TypeScript | 2026-10-05 | 2026-12-02 |
| 18 | [watch_later_vibe](https://github.com/jinsoochun1000/watch_later_vibe) | Java / Spring | Java | 2026-10-08 | 2026-12-02 |
| 19 | [todolist_android](https://github.com/jinsoochun1000/todolist_android) | 모바일(Android) | Kotlin | 2026-11-02 | 2026-12-02 |
| 20 | [todolist_sqlite_vibe](https://github.com/jinsoochun1000/todolist_sqlite_vibe) | 모바일 & 웹 메모 | JavaScript | 2026-09-18 | 2026-12-02 |
| 21 | [java_swing_vibe](https://github.com/jinsoochun1000/java_swing_vibe) | 데스크톱 (Java) | Java | 2026-10-06 | 2026-12-02 |
| 22 | [win_installed_program_vibe](https://github.com/jinsoochun1000/win_installed_program_vibe) | 데스크톱 (Console) | C# | 2026-09-16 | 2026-12-01 |
| 23 | [jinsoochun1000](https://github.com/jinsoochun1000/jinsoochun1000) | GitHub 프로필 | - | 2026-09-07 | 2026-11-09 |
| 24 | [android_qr_vibe](https://github.com/jinsoochun1000/android_qr_vibe) | 모바일(Android) | Kotlin | 2026-10-05 | 2026-10-10 |
| 25 | [doc2ddl_vibe](https://github.com/jinsoochun1000/doc2ddl_vibe) | DB 모델링 / SQL | PLSQL | 2026-10-04 | 2026-10-04 |
| 26 | [react_menu_vibe](https://github.com/jinsoochun1000/react_menu_vibe) | React 웹 | TypeScript | 2026-09-16 | 2026-10-04 |
| 27 | [wpf_menu_vibe](https://github.com/jinsoochun1000/wpf_menu_vibe) | 데스크톱 (WPF) | C# | 2026-09-16 | 2026-10-04 |
