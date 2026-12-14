# jinsoochun1000 — Repository Index

[github.com/jinsoochun1000](https://github.com/jinsoochun1000)의 public 저장소 27개를 분류한 색인(라우트)입니다.

대부분의 저장소는 **같은 요구사항(`prompt.md`, `rules.md`)을 여러 AI 코딩 도구·모델(Claude, Codex, Gemini, Copilot, Cursor, Antigravity 등)로 구현해 비교하는 바이브 코딩(Vibe Coding) 실습 저장소**입니다. 하위 폴더는 서로 독립된 프로젝트입니다.

> 마지막 갱신: 2026-12-14 · 주제별 분류 (합계 5+4+7+4+5+1+1 = 27).

## 빠른 찾기

| 분류 | 저장소 수 |
|---|---:|
| [웹 — Blazor / .NET](#1-웹--blazor--net) | 5 |
| [웹 — React / Spring / Express](#2-웹--react--spring--express) | 4 |
| [데스크톱 — WPF / WinForms / Swing](#3-데스크톱--wpf--winforms--swing) | 7 |
| [모바일 — Android](#4-모바일--android) | 4 |
| [통신 / 산업 / 유틸리티](#5-통신--산업--유틸리티) | 5 |
| [DB / 문서 변환](#6-db--문서-변환) | 1 |
| [프로필](#7-프로필) | 1 |

---

## 1. 웹 — Blazor / .NET

| 저장소 | 언어 | 설명 |
|---|---|---|
| [blazor_webapp_vibe](https://github.com/jinsoochun1000/blazor_webapp_vibe) | C# | .NET 10 Blazor Web App 바이브 코딩 튜토리얼 모음. MudBlazor, EF Core 10, Dapper, Oracle 21c / MS-SQL. |
| [blazor_webapp_1st_vibe](https://github.com/jinsoochun1000/blazor_webapp_1st_vibe) | C# | .NET 10 Blazor + MudBlazor + Oracle 21c XE. 같은 요구사항을 여러 AI 도구·모델로 구현한 실습 모음. |
| [blazor_webapp_2nd_vibe](https://github.com/jinsoochun1000/blazor_webapp_2nd_vibe) | HTML | SmartFactory CMMS(설비보전/MES) Blazor Web App 튜토리얼 (.NET 10 LTS, `rules.md` 준수). |
| [blazor_efcore10_vibe](https://github.com/jinsoochun1000/blazor_efcore10_vibe) | C# | Blazor Web App + EF Core 10 + MudBlazor + MS-SQL. Clean Architecture 등 세 가지 구현 비교. |
| [aspnetcore_webapi_vibe](https://github.com/jinsoochun1000/aspnetcore_webapi_vibe) | C# | TutorialBoard — ASP.NET Core 10 Web API + WinForms + Oracle 21c XE 로그인 기반 CRUD 게시판. |

## 2. 웹 — React / Spring / Express

| 저장소 | 언어 | 설명 |
|---|---|---|
| [react_spring_vibe](https://github.com/jinsoochun1000/react_spring_vibe) | TypeScript | React + Spring Boot + Oracle CRUD 7개 독립 구현 비교(게시판 6, 태스크 관리 1). |
| [react_menu_vibe](https://github.com/jinsoochun1000/react_menu_vibe) | TypeScript | React FullDown Menu(상단/좌측 연동 메뉴)를 AI 모델별로 구현·비교. |
| [order_b2b_mssql_vibe](https://github.com/jinsoochun1000/order_b2b_mssql_vibe) | JavaScript | B2B 인터넷 주문 시스템. React(Vite) + Express + MS-SQL, JWT 인증. |
| [watch_later_vibe](https://github.com/jinsoochun1000/watch_later_vibe) | Java | Watch Later — YouTube 영상 공유게시판 4개 구현 비교. |

## 3. 데스크톱 — WPF / WinForms / Swing

| 저장소 | 언어 | 설명 |
|---|---|---|
| [kms_wpf_vibe](https://github.com/jinsoochun1000/kms_wpf_vibe) | C# | WPF + ASP.NET Core Web API + Oracle 21c XE. 로그인, 권한별 메뉴, 공통관리, KMS 지식관리. |
| [wpf_3tier_crud_oracle_vibe](https://github.com/jinsoochun1000/wpf_3tier_crud_oracle_vibe) | C# | WPF 3-Tier CRUD (Oracle). `antigravity_ide`, `codex_vs` 구현. |
| [wpf_3tier_crud_mssql_vibe](https://github.com/jinsoochun1000/wpf_3tier_crud_mssql_vibe) | C# | WPF + ASP.NET Core 10 Web API + MS-SQL 3-Tier 게시판. 5개 AI 도구 구현 비교. |
| [wpf_menu_vibe](https://github.com/jinsoochun1000/wpf_menu_vibe) | C# | WPF FullDown Menu (.NET 10) AI 모델별 구현 비교. |
| [winform_gdi_vibe](https://github.com/jinsoochun1000/winform_gdi_vibe) | C# | WinForms GDI+ 그래픽 튜토리얼 (.NET 4.5 / .NET 10, 탱크 레벨 등). |
| [java_swing_vibe](https://github.com/jinsoochun1000/java_swing_vibe) | Java | Java Swing + Oracle `TB_POST` 조회 데스크톱 앱 AI별 비교. |
| [stopwatch](https://github.com/jinsoochun1000/stopwatch) | C# | SmartPCWatch — 시계 + 스톱워치 + 알람 WinForms 앱 (.NET Framework 4.0). |

## 4. 모바일 — Android

| 저장소 | 언어 | 설명 |
|---|---|---|
| [android_qr_vibe](https://github.com/jinsoochun1000/android_qr_vibe) | Kotlin | 오프라인 바코드/QR 리더. Google ML Kit + CameraX, 독립 안드로이드 프로젝트 2개. |
| [todolist_android](https://github.com/jinsoochun1000/todolist_android) | Kotlin | iDEA — 할 일 앱. Kotlin + Jetpack Compose + MVVM + Room. |
| [todolist_sqlite_vibe](https://github.com/jinsoochun1000/todolist_sqlite_vibe) | JavaScript | 심플메모(SQLite 한줄 메모장)를 여러 AI IDE/플랫폼(Android, React 등)으로 구현·비교. |
| [tiki_bprecord](https://github.com/jinsoochun1000/tiki_bprecord) | C# | 혈압수첩 — 오프라인 혈압·혈당 기록 Android 앱. Claude Code 등으로 2개 구현. |

## 5. 통신 / 산업 / 유틸리티

| 저장소 | 언어 | 설명 |
|---|---|---|
| [tcpip_socket_cs_vibe](https://github.com/jinsoochun1000/tcpip_socket_cs_vibe) | C# | C# TCP 소켓 통신 학습. 콘솔 Step 1~4 + WinForms 서버/클라이언트 워크벤치(Hex 인스펙터). |
| [websocket_vibe](https://github.com/jinsoochun1000/websocket_vibe) | HTML | WebSocket 튜토리얼. 브라우저 `WebSocket` + Node.js `ws`, 도구별 구현 모음. |
| [plc_tutorial](https://github.com/jinsoochun1000/plc_tutorial) | C# | 미쓰비시 MELSEC PLC 모니터링 튜토리얼 (.NET 8 WPF, MC Protocol 3E, 가상 시뮬레이터). |
| [tiki_json2xml_converter](https://github.com/jinsoochun1000/tiki_json2xml_converter) | C# | JSON ↔ XML 양방향 변환기. .NET MAUI Blazor Hybrid + SQLite. |
| [win_installed_program_vibe](https://github.com/jinsoochun1000/win_installed_program_vibe) | C# | Windows 11 설치 프로그램 목록을 레지스트리에서 읽어 출력하는 콘솔 앱 3종. |

## 6. DB / 문서 변환

| 저장소 | 언어 | 설명 |
|---|---|---|
| [doc2ddl_vibe](https://github.com/jinsoochun1000/doc2ddl_vibe) | PLSQL | Word 이력서(DOCX) → Oracle DDL 생성. 8개 AI 모델 결과 비교. |

## 7. 프로필

| 저장소 | 설명 |
|---|---|
| [jinsoochun1000](https://github.com/jinsoochun1000/jinsoochun1000) | GitHub 프로필 README (모델별 실습 이력 메모). |

---

## 전체 목록 (27)

| # | 저장소 | 언어 | 분류 | 최근 푸시 |
|--:|---|---|---|---|
| 1 | [jinsoochun1000](https://github.com/jinsoochun1000/jinsoochun1000) | — | 프로필 | 2026-11-09 |
| 2 | [tiki_json2xml_converter](https://github.com/jinsoochun1000/tiki_json2xml_converter) | C# | 유틸리티 | 2026-12-05 |
| 3 | [tiki_bprecord](https://github.com/jinsoochun1000/tiki_bprecord) | C# | Android | 2026-12-13 |
| 4 | [stopwatch](https://github.com/jinsoochun1000/stopwatch) | C# | 데스크톱 | 2026-12-02 |
| 5 | [plc_tutorial](https://github.com/jinsoochun1000/plc_tutorial) | C# | 산업 | 2026-12-03 |
| 6 | [tcpip_socket_cs_vibe](https://github.com/jinsoochun1000/tcpip_socket_cs_vibe) | C# | 통신 | 2026-12-04 |
| 7 | [blazor_webapp_1st_vibe](https://github.com/jinsoochun1000/blazor_webapp_1st_vibe) | C# | Blazor | 2026-12-02 |
| 8 | [blazor_efcore10_vibe](https://github.com/jinsoochun1000/blazor_efcore10_vibe) | C# | Blazor | 2026-12-02 |
| 9 | [blazor_webapp_2nd_vibe](https://github.com/jinsoochun1000/blazor_webapp_2nd_vibe) | HTML | Blazor | 2026-12-02 |
| 10 | [blazor_webapp_vibe](https://github.com/jinsoochun1000/blazor_webapp_vibe) | PLSQL | Blazor | 2026-12-02 |
| 11 | [kms_wpf_vibe](https://github.com/jinsoochun1000/kms_wpf_vibe) | C# | WPF | 2026-12-02 |
| 12 | [aspnetcore_webapi_vibe](https://github.com/jinsoochun1000/aspnetcore_webapi_vibe) | C# | Blazor/.NET | 2026-12-02 |
| 13 | [wpf_3tier_crud_oracle_vibe](https://github.com/jinsoochun1000/wpf_3tier_crud_oracle_vibe) | C# | WPF | 2026-12-02 |
| 14 | [wpf_3tier_crud_mssql_vibe](https://github.com/jinsoochun1000/wpf_3tier_crud_mssql_vibe) | C# | WPF | 2026-12-02 |
| 15 | [order_b2b_mssql_vibe](https://github.com/jinsoochun1000/order_b2b_mssql_vibe) | JavaScript | React | 2026-12-02 |
| 16 | [react_spring_vibe](https://github.com/jinsoochun1000/react_spring_vibe) | TypeScript | React | 2026-12-02 |
| 17 | [watch_later_vibe](https://github.com/jinsoochun1000/watch_later_vibe) | Java | 웹 | 2026-12-02 |
| 18 | [todolist_android](https://github.com/jinsoochun1000/todolist_android) | Kotlin | Android | 2026-12-02 |
| 19 | [todolist_sqlite_vibe](https://github.com/jinsoochun1000/todolist_sqlite_vibe) | JavaScript | Android | 2026-12-02 |
| 20 | [java_swing_vibe](https://github.com/jinsoochun1000/java_swing_vibe) | Java | 데스크톱 | 2026-12-02 |
| 21 | [doc2ddl_vibe](https://github.com/jinsoochun1000/doc2ddl_vibe) | PLSQL | DB | 2026-10-04 |
| 22 | [react_menu_vibe](https://github.com/jinsoochun1000/react_menu_vibe) | TypeScript | React | 2026-10-04 |
| 23 | [websocket_vibe](https://github.com/jinsoochun1000/websocket_vibe) | HTML | 통신 | 2026-12-04 |
| 24 | [wpf_menu_vibe](https://github.com/jinsoochun1000/wpf_menu_vibe) | C# | WPF | 2026-10-04 |
| 25 | [android_qr_vibe](https://github.com/jinsoochun1000/android_qr_vibe) | Kotlin | Android | 2026-10-10 |
| 26 | [win_installed_program_vibe](https://github.com/jinsoochun1000/win_installed_program_vibe) | C# | 유틸리티 | 2026-12-01 |
| 27 | [winform_gdi_vibe](https://github.com/jinsoochun1000/winform_gdi_vibe) | C# | WinForms | 2026-12-03 |
