**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 데이터베이스 설계 연구실 — 15회차 해설

강남대학교 「데이터베이스 설계」(2025년 2학기) 강의를 회차별 **연구실 해설 페이지**로 만든 사이트입니다.
박사·조수 하루·초파리 연구원·주판봇이 회차마다 개념을 4칸 사다리로 풀고, 초파리와 주판봇의 대결로 판단 기준을 보여 줍니다.
SQL 실습은 노션 실습 페이지의 예제를 **설치 없이 브라우저 안 실습실(MariaDB 흉내 엔진)**에서 바로 실행합니다.

- **저자** 안상선 ((주)M-Robo 대표)
- **교재** 김연희, 『데이터베이스 개론』(3판), 한빛아카데미 — 출판 연도 확인 필요
- **노션 강의 페이지** https://mrobo2016.notion.site/2025-2-1ab17a4520ed81cd9040dbae826a48ad
- **라이선스** CC BY-NC 4.0 (비상업적 이용, 출처 표기)

## 언어

이 시리즈는 한국어 원본과 외국어판 6개로 볼 수 있다.

- 고르는 방법: 화면 최상단 메뉴의 🌐 언어 선택 상자나 오른쪽 아래 🌐 배너에서 고른다. 고른 언어는 브라우저에 기억된다.
- 자동 전환: 한국어 페이지에 처음 들어오면, 브라우저 언어가 지원 언어일 때 그 언어판으로 옮겨 간다. 번역판 주소로 들어오면 그대로 연다.
- 주소 끝에 `?lang=en`처럼 붙이면 그 언어로 바로 연다.
- 언어판 파일은 `이름.언어코드.html` 꼴이다.

<!-- i18n:langtable -->
| 언어 | 파일 이름 | 바로 보기 |
|---|---|---|
| 한국어 | `index.html` | [바로 보기](https://adminmrobo.github.io/data_base_design/index.html) |
| English | `index.en.html` | [바로 보기](https://adminmrobo.github.io/data_base_design/index.en.html) |
| 中文 | `index.zh.html` | [바로 보기](https://adminmrobo.github.io/data_base_design/index.zh.html) |
| 日本語 | `index.ja.html` | [바로 보기](https://adminmrobo.github.io/data_base_design/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [바로 보기](https://adminmrobo.github.io/data_base_design/index.uz.html) |
| Русский | `index.ru.html` | [바로 보기](https://adminmrobo.github.io/data_base_design/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [바로 보기](https://adminmrobo.github.io/data_base_design/index.vi.html) |
<!-- /i18n:langtable -->

## 보기

- 첫 화면 — https://adminmrobo.github.io/data_base_design/ (GitHub Pages를 켠 뒤)
- 파일을 내려받았다면 `index.html`을 브라우저로 열면 됩니다. 페이지마다 CSS·JS·그림이 한 파일에 들어 있습니다.

## 15회차

| 회차 | 페이지 | 교재 | 대결 |
|---|---|---|---|
| 1 | [과목 사용 설명서](weeks/w01_course_guide.html) | — | 초파리 승 |
| 2 | [데이터와 데이터베이스](weeks/w02_data_and_database.html) | 1장 | 주판봇 승 |
| 3 | [DBMS](weeks/w03_dbms.html) | 2장 | 조건부 |
| 4 | [데이터베이스 시스템](weeks/w04_database_system.html) | 3장 | 주판봇 실격 |
| 5 | [데이터 모델링 (E-R)](weeks/w05_er_modeling.html) | 4장 | 초파리 승 |
| 6 | [관계 데이터 모델](weeks/w06_relational_model.html) | 5장 | 무승부 |
| 7 | [관계 데이터 연산](weeks/w07_relational_operations.html) | 6장 | 초파리 승 |
| 8 | [**중간 REVIEW**](weeks/w08_midterm_review.html) | 1~6장 | 주판봇 승 |
| 9 | [SQL ① 데이터 정의](weeks/w09_sql_ddl.html) | 7장 | 주판봇 승 |
| 10 | [SQL ② 데이터 조작](weeks/w10_sql_dml.html) | 7장 | 무승부 |
| 11 | [데이터베이스 설계 5단계](weeks/w11_database_design_process.html) | 8장 | 초파리 승 |
| 12 | [정규화](weeks/w12_normalization.html) | 9장 | 조건부 |
| 13 | [트랜잭션 · 회복 · 병행 제어](weeks/w13_transaction_recovery_concurrency.html) | 10장 | 초파리 승 |
| 14 | [데이터베이스 응용 기술](weeks/w14_database_applications.html) | — | 주판봇 승 |
| 15 | [**기말 REVIEW**](weeks/w15_final_review.html) | 7~10장 | 무승부 |

노션 일정표의 주차 번호(예: 10주차 정규화)는 이 사이트와 다릅니다. 각 회차의 N 상자가 해당 노션 페이지를 가리킵니다.

## 구성

```
index.html                  첫 화면 (15회차 목차, 도구 안내, 보관함)
weeks/w01~w15_*.html        회차 페이지 (단일 파일)
data/KG_00_registry.json    시리즈 지식 그래프 등록부
cover_manifest.json         표지 그림 현황 (16장 모두 반영, 2026-11-22)
assets/img/                 표지 WebP (1600·960) · src/ 원본 PNG
docs/
  COVER_PROMPTS_data_base_design.md   표지 16장 생성 지시문
  REVIEW_supoja_persona.md            수포자 기준(P1~P7)·페르소나 감사 보고서
build/
  build.py                  빌드 (python3 build/build.py)
  pages/index.py, w01~w15.py  회차별 원고
  lab.css, lab.js, kgx.js   공통 스타일·위젯·지식 색인
  minisql.js                SQL 실습실 엔진 (MariaDB 문법 일부를 흉내 냄)
  sprites/                  캐릭터 표정 (96px)
archive/database_01of04/    이전 판 (보관, 더 이상 고치지 않음)
```

## 빌드

```bash
python3 build/build.py
```

`build/pages/wNN.py`를 고친 뒤 실행하면 `weeks/`와 `index.html`, `data/`, `cover_manifest.json`이 다시 만들어집니다.

## SQL 실습실에 대해

실습실은 실제 MariaDB가 아니라 이 강의에 필요한 문법(CREATE·ALTER·DROP, 제약 조건, SELECT·JOIN·GROUP BY·부속 질의, 뷰, 트랜잭션)을 흉내 낸 작은 엔진입니다.
오류 메시지는 MariaDB의 오류 번호를 따르지만, 색인(`CREATE INDEX`, `EXPLAIN`)과 실제 권한(GRANT·REVOKE)은 지원하지 않습니다.
과제·시험 전에는 실제 MariaDB에서 한 번 더 실행해 보세요(설치: 1주차 안내).

## 이전 저장소

이 저장소는 [adminmrobo/database_01of04](https://github.com/adminmrobo/database_01of04)(「데이터베이스 설계 — 야간 연구실」, 1~4주)를 흡수했습니다.
이전 판의 파일과 커밋 기록은 `archive/database_01of04/`에 보관하며 더 이상 고치지 않습니다.

---

<a id="en"></a>

# Database Design Lab — Session 15 Commentary

This site turns the lectures of Gangnam University's "Database Design" (Fall 2025) into a **lab commentary page** for each session.
Doctor, assistant Haru, the Fruit Fly Researcher, and AbaBot explain each concept over a four-step ladder, and a Fruit Fly vs. AbaBot showdown shows the criteria for judgment.
SQL exercises from the Notion practice pages run **directly in the in-browser SQL lab (a MariaDB-like engine)** with no installation.

- **Author** Ahn Sangsun (CEO, M-Robo Inc.)
- **Textbook** Kim Yeonhee, *Introduction to Database* (3rd ed.), Hanbit Academy — publication year needs checking
- **Notion lecture page** https://mrobo2016.notion.site/2025-2-1ab17a4520ed81cd9040dbae826a48ad
- **License** CC BY-NC 4.0 (non-commercial use, attribution required)

## Languages

This series is available in the Korean original and six translations.

- To choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to a Korean page, if your browser language is supported, the page moves to that language version. Opening a translated address keeps that version.
- Append `?lang=en` (for example) to the address to open that language directly.
- Language files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/data_base_design/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/data_base_design/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/data_base_design/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/data_base_design/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/data_base_design/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/data_base_design/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/data_base_design/index.vi.html) |
<!-- /i18n:langtable -->

## Viewing

- Home page — https://adminmrobo.github.io/data_base_design/index.en.html (after enabling GitHub Pages)
- If you downloaded the files, open `index.html` in a browser. Each page includes its CSS, JS, and figures in a single file.

## Week 15

| Session | Page | Textbook | Showdown |
|---|---|---|---|
| 1 | [Course user guide](weeks/w01_course_guide.en.html) | — | Fruit Fly wins |
| 2 | [Data and databases](weeks/w02_data_and_database.en.html) | Ch. 1 | AbaBot wins |
| 3 | [DBMS](weeks/w03_dbms.en.html) | Ch. 2 | Conditional |
| 4 | [Database systems](weeks/w04_database_system.en.html) | Ch. 3 | AbaBot disqualified |
| 5 | [Data modeling (E-R)](weeks/w05_er_modeling.en.html) | Ch. 4 | Fruit Fly wins |
| 6 | [Relational data model](weeks/w06_relational_model.en.html) | Ch. 5 | Draw |
| 7 | [Relational operations](weeks/w07_relational_operations.en.html) | Ch. 6 | Fruit Fly wins |
| 8 | [**Midterm REVIEW**](weeks/w08_midterm_review.en.html) | Ch. 1–6 | AbaBot wins |
| 9 | [SQL ① Data definition](weeks/w09_sql_ddl.en.html) | Chapter 7 | AbaBot wins |
| 10 | [SQL ② Data manipulation](weeks/w10_sql_dml.en.html) | Chapter 7 | Draw |
| 11 | [Five-step database design process](weeks/w11_database_design_process.en.html) | Chapter 8 | Fruit Fly wins |
| 12 | [Normalization](weeks/w12_normalization.en.html) | Chapter 9 | Conditional |
| 13 | [Transactions · recovery · concurrency control](weeks/w13_transaction_recovery_concurrency.en.html) | Chapter 10 | Fruit Fly wins |
| 14 | [Database application technologies](weeks/w14_database_applications.en.html) | — | AbaBot wins |
| 15 | [**Final REVIEW**](weeks/w15_final_review.en.html) | Ch. 7–10 | Draw |

Week numbers in the Notion schedule (for example, Week 10 normalization) do not match this site. The N box in each session links to the corresponding Notion page.

## Structure

```
index.html                  첫 화면 (15회차 목차, 도구 안내, 보관함)
weeks/w01~w15_*.html        회차 페이지 (단일 파일)
data/KG_00_registry.json    시리즈 지식 그래프 등록부
cover_manifest.json         표지 그림 현황 (16장 모두 반영, 2026-11-22)
assets/img/                 표지 WebP (1600·960) · src/ 원본 PNG
docs/
  COVER_PROMPTS_data_base_design.md   표지 16장 생성 지시문
  REVIEW_supoja_persona.md            수포자 기준(P1~P7)·페르소나 감사 보고서
build/
  build.py                  빌드 (python3 build/build.py)
  pages/index.py, w01~w15.py  회차별 원고
  lab.css, lab.js, kgx.js   공통 스타일·위젯·지식 색인
  minisql.js                SQL 실습실 엔진 (MariaDB 문법 일부를 흉내 냄)
  sprites/                  캐릭터 표정 (96px)
archive/database_01of04/    이전 판 (보관, 더 이상 고치지 않음)
```

## Build

```bash
python3 build/build.py
```

After editing `build/pages/wNN.py`, run the build to regenerate `weeks/`, `index.html`, `data/`, and `cover_manifest.json`.

## About the SQL lab

The lab is not a real MariaDB. It is a small engine that imitates the syntax needed for this course (CREATE·ALTER·DROP, constraints, SELECT·JOIN·GROUP BY·subqueries, views, transactions).
Error messages follow MariaDB's error numbers, but indexes (`CREATE INDEX`, `EXPLAIN`) and real privileges (GRANT·REVOKE) are not supported.
Before assignments or exams, run your queries once more on a real MariaDB (installation: see the Week 1 guide).

## Previous repository

This repository absorbed [adminmrobo/database_01of04](https://github.com/adminmrobo/database_01of04) ("Database Design — Night Lab", Weeks 1–4).
Files and commit history from the previous version are kept in `archive/database_01of04/` and are no longer edited.

---

<a id="zh"></a>

# 数据库设计研究室 — 第15次讲解

这是把江南大学《数据库设计》（2025 学年第 2 学期）课程按每次讲课做成**研究室讲解页面**的网站。
博士、助手 Haru、果蝇研究员、算盘宝每次用 4 格阶梯讲解概念，并通过果蝇与算盘宝的对决展示判断标准。
SQL 实践直接在浏览器内的**实验室（模拟 MariaDB 的引擎）**中运行 Notion 实践页面的示例，无需安装。

- **作者** 安相善（M-Robo 公司 CEO）
- **教材** 金妍熙，《数据库概论》（第 3 版），Hanbit Academy — 出版年份待核实
- **Notion 课程页面** https://mrobo2016.notion.site/2025-2-1ab17a4520ed81cd9040dbae826a48ad
- **许可** CC BY-NC 4.0（非商业使用，需署名）

## 语言

本系列有韩语原版和 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言受支持，会切换到该语言版本。通过翻译版网址进入则直接打开。
- 在网址末尾加上 `?lang=en` 等即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/data_base_design/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/data_base_design/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/data_base_design/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/data_base_design/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/data_base_design/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/data_base_design/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/data_base_design/index.vi.html) |
<!-- /i18n:langtable -->

## 查看

- 首页 — https://adminmrobo.github.io/data_base_design/（开启 GitHub Pages 后）
- 如果下载了文件，用浏览器打开 `index.html` 即可。每个页面的 CSS、JS 和图片都包含在同一文件中。

## 第15讲

| 次 | 页面 | 教材 | 对决 |
|---|---|---|---|
| 1 | [课程使用说明](weeks/w01_course_guide.zh.html) | — | 果蝇胜 |
| 2 | [数据与数据库](weeks/w02_data_and_database.zh.html) | 第1章 | 算盘宝胜 |
| 3 | [DBMS](weeks/w03_dbms.zh.html) | 第2章 | 有条件 |
| 4 | [数据库系统](weeks/w04_database_system.zh.html) | 第3章 | 算盘宝失格 |
| 5 | [数据建模 (E-R)](weeks/w05_er_modeling.zh.html) | 第4章 | 果蝇胜 |
| 6 | [关系数据模型](weeks/w06_relational_model.zh.html) | 第5章 | 平局 |
| 7 | [关系数据运算](weeks/w07_relational_operations.zh.html) | 第6章 | 果蝇胜 |
| 8 | [**期中 REVIEW**](weeks/w08_midterm_review.zh.html) | 第1~6章 | 算盘宝胜 |
| 9 | [SQL ① 数据定义](weeks/w09_sql_ddl.zh.html) | 第7章 | 算盘宝胜 |
| 10 | [SQL ② 数据操作](weeks/w10_sql_dml.zh.html) | 第7章 | 平局 |
| 11 | [数据库设计五阶段](weeks/w11_database_design_process.zh.html) | 第8章 | 果蝇胜 |
| 12 | [规范化](weeks/w12_normalization.zh.html) | 第9章 | 有条件 |
| 13 | [事务 · 恢复 · 并发控制](weeks/w13_transaction_recovery_concurrency.zh.html) | 第10章 | 果蝇胜 |
| 14 | [数据库应用技术](weeks/w14_database_applications.zh.html) | — | 算盘宝胜 |
| 15 | [**期末 REVIEW**](weeks/w15_final_review.zh.html) | 第7~10章 | 平局 |

Notion 日程表中的周次编号（例如第10周 规范化）与本网站不同。每次课的 N 方框指向对应的 Notion 页面。

## 结构

```
index.html                  첫 화면 (15회차 목차, 도구 안내, 보관함)
weeks/w01~w15_*.html        회차 페이지 (단일 파일)
data/KG_00_registry.json    시리즈 지식 그래프 등록부
cover_manifest.json         표지 그림 현황 (16장 모두 반영, 2026-11-22)
assets/img/                 표지 WebP (1600·960) · src/ 원본 PNG
docs/
  COVER_PROMPTS_data_base_design.md   표지 16장 생성 지시문
  REVIEW_supoja_persona.md            수포자 기준(P1~P7)·페르소나 감사 보고서
build/
  build.py                  빌드 (python3 build/build.py)
  pages/index.py, w01~w15.py  회차별 원고
  lab.css, lab.js, kgx.js   공통 스타일·위젯·지식 색인
  minisql.js                SQL 실습실 엔진 (MariaDB 문법 일부를 흉내 냄)
  sprites/                  캐릭터 표정 (96px)
archive/database_01of04/    이전 판 (보관, 더 이상 고치지 않음)
```

## 构建

```bash
python3 build/build.py
```

修改 `build/pages/wNN.py` 后运行，将重新生成 `weeks/`、`index.html`、`data/` 和 `cover_manifest.json`。

## 关于 SQL 实验室

实验室不是真正的 MariaDB，而是模拟本课程所需语法（CREATE·ALTER·DROP、约束条件、SELECT·JOIN·GROUP BY·子查询、视图、事务）的小型引擎。
错误信息遵循 MariaDB 的错误编号，但不支持索引（`CREATE INDEX`、`EXPLAIN`）和实际权限（GRANT·REVOKE）。
作业或考试前，请在真实的 MariaDB 中再运行一次（安装方法见第1周说明）。

## 之前的仓库

本仓库已合并 [adminmrobo/database_01of04](https://github.com/adminmrobo/database_01of04)（「数据库设计 — 夜间研究室」，第1~4周）。
旧版本的文件与提交记录保存在 `archive/database_01of04/` 中，不再修改。

---

<a id="ja"></a>

# データベース設計研究室 — 第15回解説

江南大学「データベース設計」（2025年2学期）の講義を回ごとの**研究室解説ページ**にしたサイトです。
博士・助手のハル・ショウジョウバエ研究員・アバボットが回ごとに概念を4マスのはしごで解き、ショウジョウバエとアバボットの対決で判断基準を示します。
SQL実習はNotionの実習ページの例題を、**インストール不要のブラウザ内実習室（MariaDB風エンジン）**でそのまま実行できます。

- **著者** アン・サンソン（(株)M-Robo 代表）
- **教材** キム・ヨンヒ『データベース概論』（第3版）、ハンビット・アカデミー — 出版年は要確認
- **Notion講義ページ** https://mrobo2016.notion.site/2025-2-1ab17a4520ed81cd9040dbae826a48ad
- **ライセンス** CC BY-NC 4.0（非営利利用、出典表示）

## 言語

このシリーズは韓国語の原本と外国語版6つで見ることができます。

- 選び方：画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて来ると、ブラウザの言語が対応言語の場合、その言語版に移ります。翻訳版のアドレスで来た場合はそのまま開きます。
- アドレスの最後に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐに見る |
|---|---|---|
| 한국어 | `index.html` | [すぐに見る](https://adminmrobo.github.io/data_base_design/index.html) |
| English | `index.en.html` | [すぐに見る](https://adminmrobo.github.io/data_base_design/index.en.html) |
| 中文 | `index.zh.html` | [すぐに見る](https://adminmrobo.github.io/data_base_design/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐに見る](https://adminmrobo.github.io/data_base_design/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐに見る](https://adminmrobo.github.io/data_base_design/index.uz.html) |
| Русский | `index.ru.html` | [すぐに見る](https://adminmrobo.github.io/data_base_design/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐに見る](https://adminmrobo.github.io/data_base_design/index.vi.html) |
<!-- /i18n:langtable -->

## 表示

- トップ画面 — https://adminmrobo.github.io/data_base_design/（GitHub Pagesを有効にした後）
- ファイルをダウンロードした場合は `index.html` をブラウザで開けばOKです。各ページのCSS・JS・図は1つのファイルに入っています。

## 第15回

| 回 | ページ | 教科書 | 対決 |
|---|---|---|---|
| 1 | [科目の利用説明書](weeks/w01_course_guide.ja.html) | — | ショウジョウバエの勝ち |
| 2 | [データとデータベース](weeks/w02_data_and_database.ja.html) | 1章 | アバボットの勝ち |
| 3 | [DBMS](weeks/w03_dbms.ja.html) | 2章 | 条件付き |
| 4 | [データベースシステム](weeks/w04_database_system.ja.html) | 3章 | アバボット失格 |
| 5 | [データモデリング (E-R)](weeks/w05_er_modeling.ja.html) | 4章 | ショウジョウバエの勝ち |
| 6 | [関係データモデル](weeks/w06_relational_model.ja.html) | 5章 | 引き分け |
| 7 | [関係データ演算](weeks/w07_relational_operations.ja.html) | 6章 | ショウジョウバエの勝ち |
| 8 | [**中間REVIEW**](weeks/w08_midterm_review.ja.html) | 1〜6章 | アバボットの勝ち |
| 9 | [SQL① データ定義](weeks/w09_sql_ddl.ja.html) | 7章 | アバボットの勝ち |
| 10 | [SQL② データ操作](weeks/w10_sql_dml.ja.html) | 7章 | 引き分け |
| 11 | [データベース設計 5段階](weeks/w11_database_design_process.ja.html) | 8章 | ショウジョウバエの勝ち |
| 12 | [正規化](weeks/w12_normalization.ja.html) | 9章 | 条件付き |
| 13 | [トランザクション・回復・並行制御](weeks/w13_transaction_recovery_concurrency.ja.html) | 10章 | ショウジョウバエの勝ち |
| 14 | [データベース応用技術](weeks/w14_database_applications.ja.html) | — | アバボットの勝ち |
| 15 | [**期末REVIEW**](weeks/w15_final_review.ja.html) | 7〜10章 | 引き分け |

Notionの日程表の週番号（例：10週目 正規化）はこのサイトとは異なります。各回のNマスが該当するNotionページを指しています。

## 構成

```
index.html                  첫 화면 (15회차 목차, 도구 안내, 보관함)
weeks/w01~w15_*.html        회차 페이지 (단일 파일)
data/KG_00_registry.json    시리즈 지식 그래프 등록부
cover_manifest.json         표지 그림 현황 (16장 모두 반영, 2026-11-22)
assets/img/                 표지 WebP (1600·960) · src/ 원본 PNG
docs/
  COVER_PROMPTS_data_base_design.md   표지 16장 생성 지시문
  REVIEW_supoja_persona.md            수포자 기준(P1~P7)·페르소나 감사 보고서
build/
  build.py                  빌드 (python3 build/build.py)
  pages/index.py, w01~w15.py  회차별 원고
  lab.css, lab.js, kgx.js   공통 스타일·위젯·지식 색인
  minisql.js                SQL 실습실 엔진 (MariaDB 문법 일부를 흉내 냄)
  sprites/                  캐릭터 표정 (96px)
archive/database_01of04/    이전 판 (보관, 더 이상 고치지 않음)
```

## ビルド

```bash
python3 build/build.py
```

`build/pages/wNN.py` を直してから実行すると、`weeks/`・`index.html`・`data/`・`cover_manifest.json` が作り直されます。

## SQL実習室について

実習室は実際のMariaDBではなく、この講義に必要な文法（CREATE・ALTER・DROP、制約、SELECT・JOIN・GROUP BY・副問い合わせ、ビュー、トランザクション）を真似た小さなエンジンです。
エラーメッセージはMariaDBのエラー番号に従いますが、索引（`CREATE INDEX`・`EXPLAIN`）と実際の権限（GRANT・REVOKE）には対応していません。
課題・試験の前には、実際のMariaDBでもう一度実行してみてください（インストール：1週目の案内）。

## 以前のリポジトリ

このリポジトリは [adminmrobo/database_01of04](https://github.com/adminmrobo/database_01of04)（「データベース設計 — 夜間研究室」、1〜4週）を取り込みました。
以前の版のファイルとコミット履歴は `archive/database_01of04/` に保管しており、これ以上は修正しません。

---

<a id="uz"></a>

# Ma'lumotlar bazasi loyihalash laboratoriyasi — 15-dars sharhi

Kangnam universiteti «Ma'lumotlar bazasini loyihalash» (2025-yil 2-semestr) kursi har bir dars uchun **laboratoriya sharhi sahifasi** sifatida tayyorlangan sayt.
Doktor, yordamchi Haru, Meva pashshasi tadqiqotchisi va AbaBot har darsda tushunchani 4 pog'onali zinapoyada yechadi va Fruit fly bilan AbaBot bellashuvi orqali mezonni ko'rsatadi.
SQL mashqlari Notion mashq sahifasidagi misollarni **o'rnatishsiz brauzerdagi mashq xonasida (MariaDB'ga o'xshash mexanizm)** bevosita ishga tushiradi.

- **Muallif** Ahn Sangsun (M-Robo kompaniyasi rahbari)
- **Darslik** Kim Yonhi, «Ma'lumotlar bazasi asoslari» (3-nashr), Hanbit Academy — nashr yili tekshirilishi kerak
- **Notion kurs sahifasi** https://mrobo2016.notion.site/2025-2-1ab17a4520ed81cd9040dbae826a48ad
- **Litsenziya** CC BY-NC 4.0 (tijoriy bo'lmagan foydalanish, manbani ko'rsatish)

## Tillar

Bu seriya koreyscha asl nusxa va 6 ta chet tilidagi nusxa bilan o'qilishi mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro'yxatidan yoki o'ng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreyscha sahifaga birinchi kirganingizda, brauzer tili qo'llab-quvvatlanadigan bo'lsa, o'sha tildagi nusxaga o'tadi. Tarjima manzili orqali kirsangiz, o'sha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shsangiz, o'sha tilda to'g'ridan-to'g'ri ochiladi.
- Tilli nusxa fayli `nom.til_kodi.html` ko'rinishida bo'ladi.

<!-- i18n:langtable -->
| Tillar | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/data_base_design/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/data_base_design/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/data_base_design/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/data_base_design/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/data_base_design/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/data_base_design/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/data_base_design/index.vi.html) |
<!-- /i18n:langtable -->

## Ko'rish

- Bosh sahifa — https://adminmrobo.github.io/data_base_design/index.uz.html (GitHub Pages yoqilgandan keyin)
- Fayllarni yuklab olgan bo'lsangiz, `index.html` faylini brauzerda oching. Har bir sahifada CSS, JS va rasmlar bitta faylga joylashgan.

## 15-dars

| Dars | Sahifa | Darslik | Bellashuv |
|---|---|---|---|
| 1 | [Kurs qo'llanmasi](weeks/w01_course_guide.uz.html) | — | Fruit fly g'olib |
| 2 | [Ma'lumotlar va ma'lumotlar bazasi](weeks/w02_data_and_database.uz.html) | 1-bob | AbaBot g'olib |
| 3 | [DBMS](weeks/w03_dbms.uz.html) | 2-bob | Shartli |
| 4 | [Ma'lumotlar bazasi tizimi](weeks/w04_database_system.uz.html) | 3-bob | AbaBot diskvalifikatsiya |
| 5 | [Ma'lumotlar modellashtirish (E-R)](weeks/w05_er_modeling.uz.html) | 4-bob | Fruit fly g'olib |
| 6 | [Munosabatli ma'lumotlar modeli](weeks/w06_relational_model.uz.html) | 5-bob | Durrang |
| 7 | [Munosabatli ma'lumotlar amallari](weeks/w07_relational_operations.uz.html) | 6-bob | Fruit fly g'olib |
| 8 | [**Oraliq TAKRORI**](weeks/w08_midterm_review.uz.html) | 1–6-boblar | AbaBot g'olib |
| 9 | [SQL ① Ma'lumotlarni aniqlash](weeks/w09_sql_ddl.uz.html) | 7-bob | AbaBot g'olib |
| 10 | [SQL ② Ma'lumotlar bilan ishlash](weeks/w10_sql_dml.uz.html) | 7-bob | Durrang |
| 11 | [Ma'lumotlar bazasini loyihalash 5 bosqich](weeks/w11_database_design_process.uz.html) | 8-bob | Fruit fly g'olib |
| 12 | [Normallashtirish](weeks/w12_normalization.uz.html) | 9-bob | Shartli |
| 13 | [Tranzaksiya · tiklash · parallel boshqarish](weeks/w13_transaction_recovery_concurrency.uz.html) | 10-bob | Fruit fly g'olib |
| 14 | [Ma'lumotlar bazasi ilovalari texnologiyalari](weeks/w14_database_applications.uz.html) | — | AbaBot g'olib |
| 15 | [**Yakuniy TAKRORI**](weeks/w15_final_review.uz.html) | 7–10-boblar | Durrang |

Notion jadvalidagi hafta raqamlari (masalan, 10-hafta normallashtirish) bu saytdan farq qiladi. Har bir dars N katagi tegishli Notion sahifasiga olib boradi.

## Tuzilma

```
index.html                  첫 화면 (15회차 목차, 도구 안내, 보관함)
weeks/w01~w15_*.html        회차 페이지 (단일 파일)
data/KG_00_registry.json    시리즈 지식 그래프 등록부
cover_manifest.json         표지 그림 현황 (16장 모두 반영, 2026-11-22)
assets/img/                 표지 WebP (1600·960) · src/ 원본 PNG
docs/
  COVER_PROMPTS_data_base_design.md   표지 16장 생성 지시문
  REVIEW_supoja_persona.md            수포자 기준(P1~P7)·페르소나 감사 보고서
build/
  build.py                  빌드 (python3 build/build.py)
  pages/index.py, w01~w15.py  회차별 원고
  lab.css, lab.js, kgx.js   공통 스타일·위젯·지식 색인
  minisql.js                SQL 실습실 엔진 (MariaDB 문법 일부를 흉내 냄)
  sprites/                  캐릭터 표정 (96px)
archive/database_01of04/    이전 판 (보관, 더 이상 고치지 않음)
```

## Yig'ish

```bash
python3 build/build.py
```

`build/pages/wNN.py` faylini o'zgartirib ishga tushirsangiz, `weeks/`, `index.html`, `data/` va `cover_manifest.json` qayta yaratiladi.

## SQL mashq xonasi haqida

Mashq xonasi haqiqiy MariaDB emas, balki bu kurs uchun kerakli sintaksisni (CREATE·ALTER·DROP, cheklovlar, SELECT·JOIN·GROUP BY·ichki so'rov, ko'rinish, tranzaksiya) taqlid qiluvchi kichik mexanizm.
Xato xabarlari MariaDB xato raqamlariga mos, lekin indekslar (`CREATE INDEX`, `EXPLAIN`) va haqiqiy huquqlar (GRANT·REVOKE) qo'llab-quvvatlanmaydi.
Vazifa va imtihondan oldin haqiqiy MariaDB'da bir marta ham sinab ko'ring (o'rnatish: 1-hafta yo'riqnomasi).

## Oldingi repozitoriy

Bu repozitoriy [adminmrobo/database_01of04](https://github.com/adminmrobo/database_01of04) («Ma'lumotlar bazasini loyihalash — kechki laboratoriya», 1–4-haftalar) ni o'z ichiga oldi.
Oldingi nusxaning fayllari va commit tarixi `archive/database_01of04/` da saqlanadi va endi o'zgartirilmaydi.

---

<a id="ru"></a>

# Лаборатория проектирования баз данных — разбор 15-го занятия

Сайт с разбором занятий курса «Проектирование баз данных» (Ганнамский университет, осень 2025) в виде **страниц лаборатории** по каждому занятию.
Доктор, ассистентка Хару, Исследователь-дрозофила и АбаБот на каждом занятии разбирают понятие по четырёхклеточной лестнице и показывают критерии через поединок дрозофилы и АбаБота.
Практика SQL: примеры из страниц занятий Notion запускаются **прямо в браузере, в учебной среде (имитация MariaDB)**, без установки.

- **Автор** Ан Сансун (генеральный директор M-Robo)
- **Учебник** Ким Ёнхи, «Введение в базы данных» (3-е изд.), Hanbit Academy — год издания требует проверки
- **Страница курса в Notion** https://mrobo2016.notion.site/2025-2-1ab17a4520ed81cd9040dbae826a48ad
- **Лицензия** CC BY-NC 4.0 (некоммерческое использование, с указанием авторства)

## Языки

Эта серия доступна на корейском оригинале и на 6 иностранных языках.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбор запоминается в браузере.
- Автоматический переход: при первом входе на корейскую страницу, если язык браузера поддерживается, страница откроется в этом языке. Если вы открыли адрес перевода, он откроется как есть.
- Можно дописать к адресу, например `?lang=en`, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Языки | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/data_base_design/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/data_base_design/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/data_base_design/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/data_base_design/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/data_base_design/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/data_base_design/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/data_base_design/index.vi.html) |
<!-- /i18n:langtable -->

## Открыть

- Главная страница — https://adminmrobo.github.io/data_base_design/index.ru.html (после включения GitHub Pages)
- Если вы скачали файлы, откройте `index.html` в браузере. CSS, JS и изображения каждой страницы находятся в одном файле.

## 15 занятий

| Занятие | Страница | Учебник | Поединок |
|---|---|---|---|
| 1 | [Руководство по курсу](weeks/w01_course_guide.ru.html) | — | Победила дрозофила |
| 2 | [Данные и базы данных](weeks/w02_data_and_database.ru.html) | Глава 1 | Победил АбаБот |
| 3 | [DBMS](weeks/w03_dbms.ru.html) | Глава 2 | С условием |
| 4 | [Система баз данных](weeks/w04_database_system.ru.html) | Глава 3 | АбаБот дисквалифицирован |
| 5 | [Моделирование данных (E-R)](weeks/w05_er_modeling.ru.html) | Глава 4 | Победила дрозофила |
| 6 | [Реляционная модель данных](weeks/w06_relational_model.ru.html) | Глава 5 | Ничья |
| 7 | [Реляционные операции](weeks/w07_relational_operations.ru.html) | Глава 6 | Победила дрозофила |
| 8 | [**ПОВТОРЕНИЕ к середине семестра**](weeks/w08_midterm_review.ru.html) | Главы 1–6 | Победил АбаБот |
| 9 | [SQL ① Определение данных](weeks/w09_sql_ddl.ru.html) | Глава 7 | Победил АбаБот |
| 10 | [SQL ② Манипулирование данными](weeks/w10_sql_dml.ru.html) | Глава 7 | Ничья |
| 11 | [Пять этапов проектирования БД](weeks/w11_database_design_process.ru.html) | Глава 8 | Победила дрозофила |
| 12 | [Нормализация](weeks/w12_normalization.ru.html) | Глава 9 | С условием |
| 13 | [Транзакции · восстановление · управление конкурентным доступом](weeks/w13_transaction_recovery_concurrency.ru.html) | Глава 10 | Победила дрозофила |
| 14 | [Прикладные технологии баз данных](weeks/w14_database_applications.ru.html) | — | Победил АбаБот |
| 15 | [**ПОВТОРЕНИЕ к экзамену**](weeks/w15_final_review.ru.html) | Главы 7–10 | Ничья |

Номера недель в расписании Notion (например, «10-я неделя — нормализация») не совпадают с этим сайтом. Блок N в каждом занятии ведёт на соответствующую страницу Notion.

## Структура

```
index.html                  첫 화면 (15회차 목차, 도구 안내, 보관함)
weeks/w01~w15_*.html        회차 페이지 (단일 파일)
data/KG_00_registry.json    시리즈 지식 그래프 등록부
cover_manifest.json         표지 그림 현황 (16장 모두 반영, 2026-11-22)
assets/img/                 표지 WebP (1600·960) · src/ 원본 PNG
docs/
  COVER_PROMPTS_data_base_design.md   표지 16장 생성 지시문
  REVIEW_supoja_persona.md            수포자 기준(P1~P7)·페르소나 감사 보고서
build/
  build.py                  빌드 (python3 build/build.py)
  pages/index.py, w01~w15.py  회차별 원고
  lab.css, lab.js, kgx.js   공통 스타일·위젯·지식 색인
  minisql.js                SQL 실습실 엔진 (MariaDB 문법 일부를 흉내 냄)
  sprites/                  캐릭터 표정 (96px)
archive/database_01of04/    이전 판 (보관, 더 이상 고치지 않음)
```

## Сборка

```bash
python3 build/build.py
```

После изменения `build/pages/wNN.py` запустите сборку: пересоздадутся `weeks/`, `index.html`, `data/` и `cover_manifest.json`.

## О среде SQL

Среда — не настоящий MariaDB, а небольшой движок, имитирующий синтаксис курса (CREATE·ALTER·DROP, ограничения, SELECT·JOIN·GROUP BY·подзапросы, представления, транзакции).
Сообщения об ошибках следуют номерам ошибок MariaDB, но индексы (`CREATE INDEX`, `EXPLAIN`) и реальные права доступа (GRANT·REVOKE) не поддерживаются.
Перед заданиями и экзаменом проверьте запросы ещё раз в настоящем MariaDB (установка — инструкция 1-й недели).

## Предыдущий репозиторий

Этот репозиторий объединил [adminmrobo/database_01of04](https://github.com/adminmrobo/database_01of04) («Лаборатория проектирования баз данных — вечерний класс», занятия 1–4).
Файлы и история коммитов прежней версии хранятся в `archive/database_01of04/` и больше не редактируются.

---

<a id="vi"></a>

# Phòng thí nghiệm Thiết kế Cơ sở dữ liệu — Giải thích buổi 15

Trang web biến bài giảng «Thiết kế cơ sở dữ liệu» (Đại học Gangnam, học kỳ 2 năm 2025) thành **trang giải thích phòng thí nghiệm** theo từng buổi.
Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm và AbaBot giải khái niệm qua thang 4 bậc trong mỗi buổi, và qua trận đối đầu Ruồi giấm với AbaBot cho thấy tiêu chí đánh giá.
Bài thực hành SQL chạy ngay trên **phòng thực hành trong trình duyệt (động cơ mô phỏng MariaDB)** với ví dụ trong trang Notion, không cần cài đặt.

- **Tác giả** Ahn Sangsun (Giám đốc điều hành M-Robo)
- **Giáo trình** Kim Yeonhui, 『Nhập môn cơ sở dữ liệu』 (ấn bản 3), Hanbit Academy — cần kiểm tra năm xuất bản
- **Trang bài giảng Notion** https://mrobo2016.notion.site/2025-2-1ab17a4520ed81cd9040dbae826a48ad
- **Giấy phép** CC BY-NC 4.0 (không dùng vì mục đích thương mại, ghi nguồn)

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 ngôn ngữ ở menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào trực tiếp địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Mở ngay |
|---|---|---|
| 한국어 | `index.html` | [Mở ngay](https://adminmrobo.github.io/data_base_design/index.html) |
| English | `index.en.html` | [Mở ngay](https://adminmrobo.github.io/data_base_design/index.en.html) |
| 中文 | `index.zh.html` | [Mở ngay](https://adminmrobo.github.io/data_base_design/index.zh.html) |
| 日本語 | `index.ja.html` | [Mở ngay](https://adminmrobo.github.io/data_base_design/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Mở ngay](https://adminmrobo.github.io/data_base_design/index.uz.html) |
| Русский | `index.ru.html` | [Mở ngay](https://adminmrobo.github.io/data_base_design/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Mở ngay](https://adminmrobo.github.io/data_base_design/index.vi.html) |
<!-- /i18n:langtable -->

## Xem

- Trang đầu — https://adminmrobo.github.io/data_base_design/index.vi.html (sau khi bật GitHub Pages)
- Nếu tải tệp về, chỉ cần mở `index.html` bằng trình duyệt. Mỗi trang đã gộp CSS·JS·hình ảnh vào một tệp.

## Buổi 15

| Buổi | Trang | Giáo trình | Đối đầu |
|---|---|---|---|
| 1 | [Hướng dẫn sử dụng môn học](weeks/w01_course_guide.vi.html) | — | Ruồi giấm thắng |
| 2 | [Dữ liệu và cơ sở dữ liệu](weeks/w02_data_and_database.vi.html) | Chương 1 | AbaBot thắng |
| 3 | [DBMS](weeks/w03_dbms.vi.html) | Chương 2 | Có điều kiện |
| 4 | [Hệ thống cơ sở dữ liệu](weeks/w04_database_system.vi.html) | Chương 3 | AbaBot bị loại |
| 5 | [Mô hình hóa dữ liệu (E-R)](weeks/w05_er_modeling.vi.html) | Chương 4 | Ruồi giấm thắng |
| 6 | [Mô hình dữ liệu quan hệ](weeks/w06_relational_model.vi.html) | Chương 5 | Hòa |
| 7 | [Phép toán dữ liệu quan hệ](weeks/w07_relational_operations.vi.html) | Chương 6 | Ruồi giấm thắng |
| 8 | [**ÔN GIỮA KỲ**](weeks/w08_midterm_review.vi.html) | Chương 1~6 | AbaBot thắng |
| 9 | [SQL ① Định nghĩa dữ liệu](weeks/w09_sql_ddl.vi.html) | Chương 7 | AbaBot thắng |
| 10 | [SQL ② Thao tác dữ liệu](weeks/w10_sql_dml.vi.html) | Chương 7 | Hòa |
| 11 | [5 bước thiết kế cơ sở dữ liệu](weeks/w11_database_design_process.vi.html) | Chương 8 | Ruồi giấm thắng |
| 12 | [Chuẩn hóa](weeks/w12_normalization.vi.html) | Chương 9 | Có điều kiện |
| 13 | [Giao dịch · phục hồi · kiểm soát đồng thời](weeks/w13_transaction_recovery_concurrency.vi.html) | Chương 10 | Ruồi giấm thắng |
| 14 | [Kỹ thuật ứng dụng cơ sở dữ liệu](weeks/w14_database_applications.vi.html) | — | AbaBot thắng |
| 15 | [**ÔN CUỐI KỲ**](weeks/w15_final_review.vi.html) | Chương 7~10 | Hòa |

Số tuần trong lịch Notion (ví dụ tuần 10 chuẩn hóa) không khớp với trang này. Ô N của mỗi buổi trỏ đến trang Notion tương ứng.

## Cấu trúc

```
index.html                  첫 화면 (15회차 목차, 도구 안내, 보관함)
weeks/w01~w15_*.html        회차 페이지 (단일 파일)
data/KG_00_registry.json    시리즈 지식 그래프 등록부
cover_manifest.json         표지 그림 현황 (16장 모두 반영, 2026-11-22)
assets/img/                 표지 WebP (1600·960) · src/ 원본 PNG
docs/
  COVER_PROMPTS_data_base_design.md   표지 16장 생성 지시문
  REVIEW_supoja_persona.md            수포자 기준(P1~P7)·페르소나 감사 보고서
build/
  build.py                  빌드 (python3 build/build.py)
  pages/index.py, w01~w15.py  회차별 원고
  lab.css, lab.js, kgx.js   공통 스타일·위젯·지식 색인
  minisql.js                SQL 실습실 엔진 (MariaDB 문법 일부를 흉내 냄)
  sprites/                  캐릭터 표정 (96px)
archive/database_01of04/    이전 판 (보관, 더 이상 고치지 않음)
```

## Build

```bash
python3 build/build.py
```

Sau khi sửa `build/pages/wNN.py` và chạy lại, `weeks/`, `index.html`, `data/`, `cover_manifest.json` sẽ được tạo lại.

## Về phòng thực hành SQL

Phòng thực hành không phải MariaDB thật mà là động cơ nhỏ mô phỏng các cú pháp cần cho môn học (CREATE·ALTER·DROP, ràng buộc, SELECT·JOIN·GROUP BY·truy vấn con, view, giao dịch).
Thông báo lỗi theo mã lỗi của MariaDB, nhưng không hỗ trợ chỉ mục (`CREATE INDEX`, `EXPLAIN`) và quyền thực tế (GRANT·REVOKE).
Trước bài tập và kỳ thi, hãy chạy thử thêm một lần trên MariaDB thật (cài đặt: hướng dẫn tuần 1).

## Kho lưu trữ trước đây

Kho này đã gộp [adminmrobo/database_01of04](https://github.com/adminmrobo/database_01of04) («Thiết kế cơ sở dữ liệu — phòng thí nghiệm ban đêm», tuần 1~4).
Tệp và lịch sử commit của bản cũ được lưu trong `archive/database_01of04/` và không còn được chỉnh sửa.

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Database Design Lab — Session 15 Commentary

This site turns the lectures of Gangnam University's "Database Design" (Fall 2025) into a **lab commentary page** for each session.
Doctor, assistant Haru, the Fruit Fly Researcher, and AbaBot explain each concept over a four-step ladder, and a Fruit Fly vs. AbaBot showdown shows the criteria for judgment.
SQL exercises from the Notion practice pages run **directly in the in-browser SQL lab (a MariaDB-like engine)** with no installation.

- **Author** Ahn Sangsun (CEO, M-Robo Inc.)
- **Textbook** Kim Yeonhee, *Introduction to Database* (3rd ed.), Hanbit Academy — publication year needs checking
- **Notion lecture page** https://mrobo2016.notion.site/2025-2-1ab17a4520ed81cd9040dbae826a48ad
- **License** CC BY-NC 4.0 (non-commercial use, attribution required)

## Languages

This series is available in the Korean original and six translations.

- To choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to a Korean page, if your browser language is supported, the page moves to that language version. Opening a translated address keeps that version.
- Append `?lang=en` (for example) to the address to open that language directly.
- Language files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/data_base_design/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/data_base_design/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/data_base_design/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/data_base_design/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/data_base_design/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/data_base_design/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/data_base_design/index.vi.html) |
<!-- /i18n:langtable -->

## Viewing

- Home page — https://adminmrobo.github.io/data_base_design/index.en.html (after enabling GitHub Pages)
- If you downloaded the files, open `index.html` in a browser. Each page includes its CSS, JS, and figures in a single file.

## Week 15

| Session | Page | Textbook | Showdown |
|---|---|---|---|
| 1 | [Course user guide](weeks/w01_course_guide.en.html) | — | Fruit Fly wins |
| 2 | [Data and databases](weeks/w02_data_and_database.en.html) | Ch. 1 | AbaBot wins |
| 3 | [DBMS](weeks/w03_dbms.en.html) | Ch. 2 | Conditional |
| 4 | [Database systems](weeks/w04_database_system.en.html) | Ch. 3 | AbaBot disqualified |
| 5 | [Data modeling (E-R)](weeks/w05_er_modeling.en.html) | Ch. 4 | Fruit Fly wins |
| 6 | [Relational data model](weeks/w06_relational_model.en.html) | Ch. 5 | Draw |
| 7 | [Relational operations](weeks/w07_relational_operations.en.html) | Ch. 6 | Fruit Fly wins |
| 8 | [**Midterm REVIEW**](weeks/w08_midterm_review.en.html) | Ch. 1–6 | AbaBot wins |
| 9 | [SQL ① Data definition](weeks/w09_sql_ddl.en.html) | Chapter 7 | AbaBot wins |
| 10 | [SQL ② Data manipulation](weeks/w10_sql_dml.en.html) | Chapter 7 | Draw |
| 11 | [Five-step database design process](weeks/w11_database_design_process.en.html) | Chapter 8 | Fruit Fly wins |
| 12 | [Normalization](weeks/w12_normalization.en.html) | Chapter 9 | Conditional |
| 13 | [Transactions · recovery · concurrency control](weeks/w13_transaction_recovery_concurrency.en.html) | Chapter 10 | Fruit Fly wins |
| 14 | [Database application technologies](weeks/w14_database_applications.en.html) | — | AbaBot wins |
| 15 | [**Final REVIEW**](weeks/w15_final_review.en.html) | Ch. 7–10 | Draw |

Week numbers in the Notion schedule (for example, Week 10 normalization) do not match this site. The N box in each session links to the corresponding Notion page.

## Structure

```
index.html                  첫 화면 (15회차 목차, 도구 안내, 보관함)
weeks/w01~w15_*.html        회차 페이지 (단일 파일)
data/KG_00_registry.json    시리즈 지식 그래프 등록부
cover_manifest.json         표지 그림 현황 (16장 모두 반영, 2026-11-22)
assets/img/                 표지 WebP (1600·960) · src/ 원본 PNG
docs/
  COVER_PROMPTS_data_base_design.md   표지 16장 생성 지시문
  REVIEW_supoja_persona.md            수포자 기준(P1~P7)·페르소나 감사 보고서
build/
  build.py                  빌드 (python3 build/build.py)
  pages/index.py, w01~w15.py  회차별 원고
  lab.css, lab.js, kgx.js   공통 스타일·위젯·지식 색인
  minisql.js                SQL 실습실 엔진 (MariaDB 문법 일부를 흉내 냄)
  sprites/                  캐릭터 표정 (96px)
archive/database_01of04/    이전 판 (보관, 더 이상 고치지 않음)
```

## Build

```bash
python3 build/build.py
```

After editing `build/pages/wNN.py`, run the build to regenerate `weeks/`, `index.html`, `data/`, and `cover_manifest.json`.

## About the SQL lab

The lab is not a real MariaDB. It is a small engine that imitates the syntax needed for this course (CREATE·ALTER·DROP, constraints, SELECT·JOIN·GROUP BY·subqueries, views, transactions).
Error messages follow MariaDB's error numbers, but indexes (`CREATE INDEX`, `EXPLAIN`) and real privileges (GRANT·REVOKE) are not supported.
Before assignments or exams, run your queries once more on a real MariaDB (installation: see the Week 1 guide).

## Previous repository

This repository absorbed [adminmrobo/database_01of04](https://github.com/adminmrobo/database_01of04) ("Database Design — Night Lab", Weeks 1–4).
Files and commit history from the previous version are kept in `archive/database_01of04/` and are no longer edited.

---

<a id="en"></a>

# Database Design Lab — Session 15 Commentary

This site turns the lectures of Gangnam University's "Database Design" (Fall 2025) into a **lab commentary page** for each session.
Doctor, assistant Haru, the Fruit Fly Researcher, and AbaBot explain each concept over a four-step ladder, and a Fruit Fly vs. AbaBot showdown shows the criteria for judgment.
SQL exercises from the Notion practice pages run **directly in the in-browser SQL lab (a MariaDB-like engine)** with no installation.

- **Author** Ahn Sangsun (CEO, M-Robo Inc.)
- **Textbook** Kim Yeonhee, *Introduction to Database* (3rd ed.), Hanbit Academy — publication year needs checking
- **Notion lecture page** https://mrobo2016.notion.site/2025-2-1ab17a4520ed81cd9040dbae826a48ad
- **License** CC BY-NC 4.0 (non-commercial use, attribution required)

## Languages

This series is available in the Korean original and six translations.

- To choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to a Korean page, if your browser language is supported, the page moves to that language version. Opening a translated address keeps that version.
- Append `?lang=en` (for example) to the address to open that language directly.
- Language files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/data_base_design/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/data_base_design/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/data_base_design/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/data_base_design/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/data_base_design/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/data_base_design/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/data_base_design/index.vi.html) |
<!-- /i18n:langtable -->

## Viewing

- Home page — https://adminmrobo.github.io/data_base_design/index.en.html (after enabling GitHub Pages)
- If you downloaded the files, open `index.html` in a browser. Each page includes its CSS, JS, and figures in a single file.

## Week 15

| Session | Page | Textbook | Showdown |
|---|---|---|---|
| 1 | [Course user guide](weeks/w01_course_guide.en.html) | — | Fruit Fly wins |
| 2 | [Data and databases](weeks/w02_data_and_database.en.html) | Ch. 1 | AbaBot wins |
| 3 | [DBMS](weeks/w03_dbms.en.html) | Ch. 2 | Conditional |
| 4 | [Database systems](weeks/w04_database_system.en.html) | Ch. 3 | AbaBot disqualified |
| 5 | [Data modeling (E-R)](weeks/w05_er_modeling.en.html) | Ch. 4 | Fruit Fly wins |
| 6 | [Relational data model](weeks/w06_relational_model.en.html) | Ch. 5 | Draw |
| 7 | [Relational operations](weeks/w07_relational_operations.en.html) | Ch. 6 | Fruit Fly wins |
| 8 | [**Midterm REVIEW**](weeks/w08_midterm_review.en.html) | Ch. 1–6 | AbaBot wins |
| 9 | [SQL ① Data definition](weeks/w09_sql_ddl.en.html) | Chapter 7 | AbaBot wins |
| 10 | [SQL ② Data manipulation](weeks/w10_sql_dml.en.html) | Chapter 7 | Draw |
| 11 | [Five-step database design process](weeks/w11_database_design_process.en.html) | Chapter 8 | Fruit Fly wins |
| 12 | [Normalization](weeks/w12_normalization.en.html) | Chapter 9 | Conditional |
| 13 | [Transactions · recovery · concurrency control](weeks/w13_transaction_recovery_concurrency.en.html) | Chapter 10 | Fruit Fly wins |
| 14 | [Database application technologies](weeks/w14_database_applications.en.html) | — | AbaBot wins |
| 15 | [**Final REVIEW**](weeks/w15_final_review.en.html) | Ch. 7–10 | Draw |

Week numbers in the Notion schedule (for example, Week 10 normalization) do not match this site. The N box in each session links to the corresponding Notion page.

## Structure

```
index.html                  첫 화면 (15회차 목차, 도구 안내, 보관함)
weeks/w01~w15_*.html        회차 페이지 (단일 파일)
data/KG_00_registry.json    시리즈 지식 그래프 등록부
cover_manifest.json         표지 그림 현황 (16장 모두 반영, 2026-11-22)
assets/img/                 표지 WebP (1600·960) · src/ 원본 PNG
docs/
  COVER_PROMPTS_data_base_design.md   표지 16장 생성 지시문
  REVIEW_supoja_persona.md            수포자 기준(P1~P7)·페르소나 감사 보고서
build/
  build.py                  빌드 (python3 build/build.py)
  pages/index.py, w01~w15.py  회차별 원고
  lab.css, lab.js, kgx.js   공통 스타일·위젯·지식 색인
  minisql.js                SQL 실습실 엔진 (MariaDB 문법 일부를 흉내 냄)
  sprites/                  캐릭터 표정 (96px)
archive/database_01of04/    이전 판 (보관, 더 이상 고치지 않음)
```

## Build

```bash
python3 build/build.py
```

After editing `build/pages/wNN.py`, run the build to regenerate `weeks/`, `index.html`, `data/`, and `cover_manifest.json`.

## About the SQL lab

The lab is not a real MariaDB. It is a small engine that imitates the syntax needed for this course (CREATE·ALTER·DROP, constraints, SELECT·JOIN·GROUP BY·subqueries, views, transactions).
Error messages follow MariaDB's error numbers, but indexes (`CREATE INDEX`, `EXPLAIN`) and real privileges (GRANT·REVOKE) are not supported.
Before assignments or exams, run your queries once more on a real MariaDB (installation: see the Week 1 guide).

## Previous repository

This repository absorbed [adminmrobo/database_01of04](https://github.com/adminmrobo/database_01of04) ("Database Design — Night Lab", Weeks 1–4).
Files and commit history from the previous version are kept in `archive/database_01of04/` and are no longer edited.

---

<a id="zh"></a>

# 数据库设计研究室 — 第15次讲解

这是把江南大学《数据库设计》（2025 学年第 2 学期）课程按每次讲课做成**研究室讲解页面**的网站。
博士、助手 Haru、果蝇研究员、算盘宝每次用 4 格阶梯讲解概念，并通过果蝇与算盘宝的对决展示判断标准。
SQL 实践直接在浏览器内的**实验室（模拟 MariaDB 的引擎）**中运行 Notion 实践页面的示例，无需安装。

- **作者** 安相善（M-Robo 公司 CEO）
- **教材** 金妍熙，《数据库概论》（第 3 版），Hanbit Academy — 出版年份待核实
- **Notion 课程页面** https://mrobo2016.notion.site/2025-2-1ab17a4520ed81cd9040dbae826a48ad
- **许可** CC BY-NC 4.0（非商业使用，需署名）

## 语言

本系列有韩语原版和 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言受支持，会切换到该语言版本。通过翻译版网址进入则直接打开。
- 在网址末尾加上 `?lang=en` 等即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/data_base_design/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/data_base_design/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/data_base_design/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/data_base_design/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/data_base_design/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/data_base_design/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/data_base_design/index.vi.html) |
<!-- /i18n:langtable -->

## 查看

- 首页 — https://adminmrobo.github.io/data_base_design/（开启 GitHub Pages 后）
- 如果下载了文件，用浏览器打开 `index.html` 即可。每个页面的 CSS、JS 和图片都包含在同一文件中。

## 第15讲

| 次 | 页面 | 教材 | 对决 |
|---|---|---|---|
| 1 | [课程使用说明](weeks/w01_course_guide.zh.html) | — | 果蝇胜 |
| 2 | [数据与数据库](weeks/w02_data_and_database.zh.html) | 第1章 | 算盘宝胜 |
| 3 | [DBMS](weeks/w03_dbms.zh.html) | 第2章 | 有条件 |
| 4 | [数据库系统](weeks/w04_database_system.zh.html) | 第3章 | 算盘宝失格 |
| 5 | [数据建模 (E-R)](weeks/w05_er_modeling.zh.html) | 第4章 | 果蝇胜 |
| 6 | [关系数据模型](weeks/w06_relational_model.zh.html) | 第5章 | 平局 |
| 7 | [关系数据运算](weeks/w07_relational_operations.zh.html) | 第6章 | 果蝇胜 |
| 8 | [**期中 REVIEW**](weeks/w08_midterm_review.zh.html) | 第1~6章 | 算盘宝胜 |
| 9 | [SQL ① 数据定义](weeks/w09_sql_ddl.zh.html) | 第7章 | 算盘宝胜 |
| 10 | [SQL ② 数据操作](weeks/w10_sql_dml.zh.html) | 第7章 | 平局 |
| 11 | [数据库设计五阶段](weeks/w11_database_design_process.zh.html) | 第8章 | 果蝇胜 |
| 12 | [规范化](weeks/w12_normalization.zh.html) | 第9章 | 有条件 |
| 13 | [事务 · 恢复 · 并发控制](weeks/w13_transaction_recovery_concurrency.zh.html) | 第10章 | 果蝇胜 |
| 14 | [数据库应用技术](weeks/w14_database_applications.zh.html) | — | 算盘宝胜 |
| 15 | [**期末 REVIEW**](weeks/w15_final_review.zh.html) | 第7~10章 | 平局 |

Notion 日程表中的周次编号（例如第10周 规范化）与本网站不同。每次课的 N 方框指向对应的 Notion 页面。

## 结构

```
index.html                  첫 화면 (15회차 목차, 도구 안내, 보관함)
weeks/w01~w15_*.html        회차 페이지 (단일 파일)
data/KG_00_registry.json    시리즈 지식 그래프 등록부
cover_manifest.json         표지 그림 현황 (16장 모두 반영, 2026-11-22)
assets/img/                 표지 WebP (1600·960) · src/ 원본 PNG
docs/
  COVER_PROMPTS_data_base_design.md   표지 16장 생성 지시문
  REVIEW_supoja_persona.md            수포자 기준(P1~P7)·페르소나 감사 보고서
build/
  build.py                  빌드 (python3 build/build.py)
  pages/index.py, w01~w15.py  회차별 원고
  lab.css, lab.js, kgx.js   공통 스타일·위젯·지식 색인
  minisql.js                SQL 실습실 엔진 (MariaDB 문법 일부를 흉내 냄)
  sprites/                  캐릭터 표정 (96px)
archive/database_01of04/    이전 판 (보관, 더 이상 고치지 않음)
```

## 构建

```bash
python3 build/build.py
```

修改 `build/pages/wNN.py` 后运行，将重新生成 `weeks/`、`index.html`、`data/` 和 `cover_manifest.json`。

## 关于 SQL 实验室

实验室不是真正的 MariaDB，而是模拟本课程所需语法（CREATE·ALTER·DROP、约束条件、SELECT·JOIN·GROUP BY·子查询、视图、事务）的小型引擎。
错误信息遵循 MariaDB 的错误编号，但不支持索引（`CREATE INDEX`、`EXPLAIN`）和实际权限（GRANT·REVOKE）。
作业或考试前，请在真实的 MariaDB 中再运行一次（安装方法见第1周说明）。

## 之前的仓库

本仓库已合并 [adminmrobo/database_01of04](https://github.com/adminmrobo/database_01of04)（「数据库设计 — 夜间研究室」，第1~4周）。
旧版本的文件与提交记录保存在 `archive/database_01of04/` 中，不再修改。

---

<a id="ja"></a>

# データベース設計研究室 — 第15回解説

江南大学「データベース設計」（2025年2学期）の講義を回ごとの**研究室解説ページ**にしたサイトです。
博士・助手のハル・ショウジョウバエ研究員・アバボットが回ごとに概念を4マスのはしごで解き、ショウジョウバエとアバボットの対決で判断基準を示します。
SQL実習はNotionの実習ページの例題を、**インストール不要のブラウザ内実習室（MariaDB風エンジン）**でそのまま実行できます。

- **著者** アン・サンソン（(株)M-Robo 代表）
- **教材** キム・ヨンヒ『データベース概論』（第3版）、ハンビット・アカデミー — 出版年は要確認
- **Notion講義ページ** https://mrobo2016.notion.site/2025-2-1ab17a4520ed81cd9040dbae826a48ad
- **ライセンス** CC BY-NC 4.0（非営利利用、出典表示）

## 言語

このシリーズは韓国語の原本と外国語版6つで見ることができます。

- 選び方：画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて来ると、ブラウザの言語が対応言語の場合、その言語版に移ります。翻訳版のアドレスで来た場合はそのまま開きます。
- アドレスの最後に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐに見る |
|---|---|---|
| 한국어 | `index.html` | [すぐに見る](https://adminmrobo.github.io/data_base_design/index.html) |
| English | `index.en.html` | [すぐに見る](https://adminmrobo.github.io/data_base_design/index.en.html) |
| 中文 | `index.zh.html` | [すぐに見る](https://adminmrobo.github.io/data_base_design/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐに見る](https://adminmrobo.github.io/data_base_design/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐに見る](https://adminmrobo.github.io/data_base_design/index.uz.html) |
| Русский | `index.ru.html` | [すぐに見る](https://adminmrobo.github.io/data_base_design/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐに見る](https://adminmrobo.github.io/data_base_design/index.vi.html) |
<!-- /i18n:langtable -->

## 表示

- トップ画面 — https://adminmrobo.github.io/data_base_design/（GitHub Pagesを有効にした後）
- ファイルをダウンロードした場合は `index.html` をブラウザで開けばOKです。各ページのCSS・JS・図は1つのファイルに入っています。

## 第15回

| 回 | ページ | 教科書 | 対決 |
|---|---|---|---|
| 1 | [科目の利用説明書](weeks/w01_course_guide.ja.html) | — | ショウジョウバエの勝ち |
| 2 | [データとデータベース](weeks/w02_data_and_database.ja.html) | 1章 | アバボットの勝ち |
| 3 | [DBMS](weeks/w03_dbms.ja.html) | 2章 | 条件付き |
| 4 | [データベースシステム](weeks/w04_database_system.ja.html) | 3章 | アバボット失格 |
| 5 | [データモデリング (E-R)](weeks/w05_er_modeling.ja.html) | 4章 | ショウジョウバエの勝ち |
| 6 | [関係データモデル](weeks/w06_relational_model.ja.html) | 5章 | 引き分け |
| 7 | [関係データ演算](weeks/w07_relational_operations.ja.html) | 6章 | ショウジョウバエの勝ち |
| 8 | [**中間REVIEW**](weeks/w08_midterm_review.ja.html) | 1〜6章 | アバボットの勝ち |
| 9 | [SQL① データ定義](weeks/w09_sql_ddl.ja.html) | 7章 | アバボットの勝ち |
| 10 | [SQL② データ操作](weeks/w10_sql_dml.ja.html) | 7章 | 引き分け |
| 11 | [データベース設計 5段階](weeks/w11_database_design_process.ja.html) | 8章 | ショウジョウバエの勝ち |
| 12 | [正規化](weeks/w12_normalization.ja.html) | 9章 | 条件付き |
| 13 | [トランザクション・回復・並行制御](weeks/w13_transaction_recovery_concurrency.ja.html) | 10章 | ショウジョウバエの勝ち |
| 14 | [データベース応用技術](weeks/w14_database_applications.ja.html) | — | アバボットの勝ち |
| 15 | [**期末REVIEW**](weeks/w15_final_review.ja.html) | 7〜10章 | 引き分け |

Notionの日程表の週番号（例：10週目 正規化）はこのサイトとは異なります。各回のNマスが該当するNotionページを指しています。

## 構成

```
index.html                  첫 화면 (15회차 목차, 도구 안내, 보관함)
weeks/w01~w15_*.html        회차 페이지 (단일 파일)
data/KG_00_registry.json    시리즈 지식 그래프 등록부
cover_manifest.json         표지 그림 현황 (16장 모두 반영, 2026-11-22)
assets/img/                 표지 WebP (1600·960) · src/ 원본 PNG
docs/
  COVER_PROMPTS_data_base_design.md   표지 16장 생성 지시문
  REVIEW_supoja_persona.md            수포자 기준(P1~P7)·페르소나 감사 보고서
build/
  build.py                  빌드 (python3 build/build.py)
  pages/index.py, w01~w15.py  회차별 원고
  lab.css, lab.js, kgx.js   공통 스타일·위젯·지식 색인
  minisql.js                SQL 실습실 엔진 (MariaDB 문법 일부를 흉내 냄)
  sprites/                  캐릭터 표정 (96px)
archive/database_01of04/    이전 판 (보관, 더 이상 고치지 않음)
```

## ビルド

```bash
python3 build/build.py
```

`build/pages/wNN.py` を直してから実行すると、`weeks/`・`index.html`・`data/`・`cover_manifest.json` が作り直されます。

## SQL実習室について

実習室は実際のMariaDBではなく、この講義に必要な文法（CREATE・ALTER・DROP、制約、SELECT・JOIN・GROUP BY・副問い合わせ、ビュー、トランザクション）を真似た小さなエンジンです。
エラーメッセージはMariaDBのエラー番号に従いますが、索引（`CREATE INDEX`・`EXPLAIN`）と実際の権限（GRANT・REVOKE）には対応していません。
課題・試験の前には、実際のMariaDBでもう一度実行してみてください（インストール：1週目の案内）。

## 以前のリポジトリ

このリポジトリは [adminmrobo/database_01of04](https://github.com/adminmrobo/database_01of04)（「データベース設計 — 夜間研究室」、1〜4週）を取り込みました。
以前の版のファイルとコミット履歴は `archive/database_01of04/` に保管しており、これ以上は修正しません。

---

<a id="uz"></a>

# Ma'lumotlar bazasi loyihalash laboratoriyasi — 15-dars sharhi

Kangnam universiteti «Ma'lumotlar bazasini loyihalash» (2025-yil 2-semestr) kursi har bir dars uchun **laboratoriya sharhi sahifasi** sifatida tayyorlangan sayt.
Doktor, yordamchi Haru, Meva pashshasi tadqiqotchisi va AbaBot har darsda tushunchani 4 pog'onali zinapoyada yechadi va Fruit fly bilan AbaBot bellashuvi orqali mezonni ko'rsatadi.
SQL mashqlari Notion mashq sahifasidagi misollarni **o'rnatishsiz brauzerdagi mashq xonasida (MariaDB'ga o'xshash mexanizm)** bevosita ishga tushiradi.

- **Muallif** Ahn Sangsun (M-Robo kompaniyasi rahbari)
- **Darslik** Kim Yonhi, «Ma'lumotlar bazasi asoslari» (3-nashr), Hanbit Academy — nashr yili tekshirilishi kerak
- **Notion kurs sahifasi** https://mrobo2016.notion.site/2025-2-1ab17a4520ed81cd9040dbae826a48ad
- **Litsenziya** CC BY-NC 4.0 (tijoriy bo'lmagan foydalanish, manbani ko'rsatish)

## Tillar

Bu seriya koreyscha asl nusxa va 6 ta chet tilidagi nusxa bilan o'qilishi mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro'yxatidan yoki o'ng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreyscha sahifaga birinchi kirganingizda, brauzer tili qo'llab-quvvatlanadigan bo'lsa, o'sha tildagi nusxaga o'tadi. Tarjima manzili orqali kirsangiz, o'sha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shsangiz, o'sha tilda to'g'ridan-to'g'ri ochiladi.
- Tilli nusxa fayli `nom.til_kodi.html` ko'rinishida bo'ladi.

<!-- i18n:langtable -->
| Tillar | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/data_base_design/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/data_base_design/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/data_base_design/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/data_base_design/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/data_base_design/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/data_base_design/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/data_base_design/index.vi.html) |
<!-- /i18n:langtable -->

## Ko'rish

- Bosh sahifa — https://adminmrobo.github.io/data_base_design/index.uz.html (GitHub Pages yoqilgandan keyin)
- Fayllarni yuklab olgan bo'lsangiz, `index.html` faylini brauzerda oching. Har bir sahifada CSS, JS va rasmlar bitta faylga joylashgan.

## 15-dars

| Dars | Sahifa | Darslik | Bellashuv |
|---|---|---|---|
| 1 | [Kurs qo'llanmasi](weeks/w01_course_guide.uz.html) | — | Fruit fly g'olib |
| 2 | [Ma'lumotlar va ma'lumotlar bazasi](weeks/w02_data_and_database.uz.html) | 1-bob | AbaBot g'olib |
| 3 | [DBMS](weeks/w03_dbms.uz.html) | 2-bob | Shartli |
| 4 | [Ma'lumotlar bazasi tizimi](weeks/w04_database_system.uz.html) | 3-bob | AbaBot diskvalifikatsiya |
| 5 | [Ma'lumotlar modellashtirish (E-R)](weeks/w05_er_modeling.uz.html) | 4-bob | Fruit fly g'olib |
| 6 | [Munosabatli ma'lumotlar modeli](weeks/w06_relational_model.uz.html) | 5-bob | Durrang |
| 7 | [Munosabatli ma'lumotlar amallari](weeks/w07_relational_operations.uz.html) | 6-bob | Fruit fly g'olib |
| 8 | [**Oraliq TAKRORI**](weeks/w08_midterm_review.uz.html) | 1–6-boblar | AbaBot g'olib |
| 9 | [SQL ① Ma'lumotlarni aniqlash](weeks/w09_sql_ddl.uz.html) | 7-bob | AbaBot g'olib |
| 10 | [SQL ② Ma'lumotlar bilan ishlash](weeks/w10_sql_dml.uz.html) | 7-bob | Durrang |
| 11 | [Ma'lumotlar bazasini loyihalash 5 bosqich](weeks/w11_database_design_process.uz.html) | 8-bob | Fruit fly g'olib |
| 12 | [Normallashtirish](weeks/w12_normalization.uz.html) | 9-bob | Shartli |
| 13 | [Tranzaksiya · tiklash · parallel boshqarish](weeks/w13_transaction_recovery_concurrency.uz.html) | 10-bob | Fruit fly g'olib |
| 14 | [Ma'lumotlar bazasi ilovalari texnologiyalari](weeks/w14_database_applications.uz.html) | — | AbaBot g'olib |
| 15 | [**Yakuniy TAKRORI**](weeks/w15_final_review.uz.html) | 7–10-boblar | Durrang |

Notion jadvalidagi hafta raqamlari (masalan, 10-hafta normallashtirish) bu saytdan farq qiladi. Har bir dars N katagi tegishli Notion sahifasiga olib boradi.

## Tuzilma

```
index.html                  첫 화면 (15회차 목차, 도구 안내, 보관함)
weeks/w01~w15_*.html        회차 페이지 (단일 파일)
data/KG_00_registry.json    시리즈 지식 그래프 등록부
cover_manifest.json         표지 그림 현황 (16장 모두 반영, 2026-11-22)
assets/img/                 표지 WebP (1600·960) · src/ 원본 PNG
docs/
  COVER_PROMPTS_data_base_design.md   표지 16장 생성 지시문
  REVIEW_supoja_persona.md            수포자 기준(P1~P7)·페르소나 감사 보고서
build/
  build.py                  빌드 (python3 build/build.py)
  pages/index.py, w01~w15.py  회차별 원고
  lab.css, lab.js, kgx.js   공통 스타일·위젯·지식 색인
  minisql.js                SQL 실습실 엔진 (MariaDB 문법 일부를 흉내 냄)
  sprites/                  캐릭터 표정 (96px)
archive/database_01of04/    이전 판 (보관, 더 이상 고치지 않음)
```

## Yig'ish

```bash
python3 build/build.py
```

`build/pages/wNN.py` faylini o'zgartirib ishga tushirsangiz, `weeks/`, `index.html`, `data/` va `cover_manifest.json` qayta yaratiladi.

## SQL mashq xonasi haqida

Mashq xonasi haqiqiy MariaDB emas, balki bu kurs uchun kerakli sintaksisni (CREATE·ALTER·DROP, cheklovlar, SELECT·JOIN·GROUP BY·ichki so'rov, ko'rinish, tranzaksiya) taqlid qiluvchi kichik mexanizm.
Xato xabarlari MariaDB xato raqamlariga mos, lekin indekslar (`CREATE INDEX`, `EXPLAIN`) va haqiqiy huquqlar (GRANT·REVOKE) qo'llab-quvvatlanmaydi.
Vazifa va imtihondan oldin haqiqiy MariaDB'da bir marta ham sinab ko'ring (o'rnatish: 1-hafta yo'riqnomasi).

## Oldingi repozitoriy

Bu repozitoriy [adminmrobo/database_01of04](https://github.com/adminmrobo/database_01of04) («Ma'lumotlar bazasini loyihalash — kechki laboratoriya», 1–4-haftalar) ni o'z ichiga oldi.
Oldingi nusxaning fayllari va commit tarixi `archive/database_01of04/` da saqlanadi va endi o'zgartirilmaydi.

---

<a id="ru"></a>

# Лаборатория проектирования баз данных — разбор 15-го занятия

Сайт с разбором занятий курса «Проектирование баз данных» (Ганнамский университет, осень 2025) в виде **страниц лаборатории** по каждому занятию.
Доктор, ассистентка Хару, Исследователь-дрозофила и АбаБот на каждом занятии разбирают понятие по четырёхклеточной лестнице и показывают критерии через поединок дрозофилы и АбаБота.
Практика SQL: примеры из страниц занятий Notion запускаются **прямо в браузере, в учебной среде (имитация MariaDB)**, без установки.

- **Автор** Ан Сансун (генеральный директор M-Robo)
- **Учебник** Ким Ёнхи, «Введение в базы данных» (3-е изд.), Hanbit Academy — год издания требует проверки
- **Страница курса в Notion** https://mrobo2016.notion.site/2025-2-1ab17a4520ed81cd9040dbae826a48ad
- **Лицензия** CC BY-NC 4.0 (некоммерческое использование, с указанием авторства)

## Языки

Эта серия доступна на корейском оригинале и на 6 иностранных языках.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбор запоминается в браузере.
- Автоматический переход: при первом входе на корейскую страницу, если язык браузера поддерживается, страница откроется в этом языке. Если вы открыли адрес перевода, он откроется как есть.
- Можно дописать к адресу, например `?lang=en`, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Языки | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/data_base_design/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/data_base_design/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/data_base_design/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/data_base_design/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/data_base_design/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/data_base_design/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/data_base_design/index.vi.html) |
<!-- /i18n:langtable -->

## Открыть

- Главная страница — https://adminmrobo.github.io/data_base_design/index.ru.html (после включения GitHub Pages)
- Если вы скачали файлы, откройте `index.html` в браузере. CSS, JS и изображения каждой страницы находятся в одном файле.

## 15 занятий

| Занятие | Страница | Учебник | Поединок |
|---|---|---|---|
| 1 | [Руководство по курсу](weeks/w01_course_guide.ru.html) | — | Победила дрозофила |
| 2 | [Данные и базы данных](weeks/w02_data_and_database.ru.html) | Глава 1 | Победил АбаБот |
| 3 | [DBMS](weeks/w03_dbms.ru.html) | Глава 2 | С условием |
| 4 | [Система баз данных](weeks/w04_database_system.ru.html) | Глава 3 | АбаБот дисквалифицирован |
| 5 | [Моделирование данных (E-R)](weeks/w05_er_modeling.ru.html) | Глава 4 | Победила дрозофила |
| 6 | [Реляционная модель данных](weeks/w06_relational_model.ru.html) | Глава 5 | Ничья |
| 7 | [Реляционные операции](weeks/w07_relational_operations.ru.html) | Глава 6 | Победила дрозофила |
| 8 | [**ПОВТОРЕНИЕ к середине семестра**](weeks/w08_midterm_review.ru.html) | Главы 1–6 | Победил АбаБот |
| 9 | [SQL ① Определение данных](weeks/w09_sql_ddl.ru.html) | Глава 7 | Победил АбаБот |
| 10 | [SQL ② Манипулирование данными](weeks/w10_sql_dml.ru.html) | Глава 7 | Ничья |
| 11 | [Пять этапов проектирования БД](weeks/w11_database_design_process.ru.html) | Глава 8 | Победила дрозофила |
| 12 | [Нормализация](weeks/w12_normalization.ru.html) | Глава 9 | С условием |
| 13 | [Транзакции · восстановление · управление конкурентным доступом](weeks/w13_transaction_recovery_concurrency.ru.html) | Глава 10 | Победила дрозофила |
| 14 | [Прикладные технологии баз данных](weeks/w14_database_applications.ru.html) | — | Победил АбаБот |
| 15 | [**ПОВТОРЕНИЕ к экзамену**](weeks/w15_final_review.ru.html) | Главы 7–10 | Ничья |

Номера недель в расписании Notion (например, «10-я неделя — нормализация») не совпадают с этим сайтом. Блок N в каждом занятии ведёт на соответствующую страницу Notion.

## Структура

```
index.html                  첫 화면 (15회차 목차, 도구 안내, 보관함)
weeks/w01~w15_*.html        회차 페이지 (단일 파일)
data/KG_00_registry.json    시리즈 지식 그래프 등록부
cover_manifest.json         표지 그림 현황 (16장 모두 반영, 2026-11-22)
assets/img/                 표지 WebP (1600·960) · src/ 원본 PNG
docs/
  COVER_PROMPTS_data_base_design.md   표지 16장 생성 지시문
  REVIEW_supoja_persona.md            수포자 기준(P1~P7)·페르소나 감사 보고서
build/
  build.py                  빌드 (python3 build/build.py)
  pages/index.py, w01~w15.py  회차별 원고
  lab.css, lab.js, kgx.js   공통 스타일·위젯·지식 색인
  minisql.js                SQL 실습실 엔진 (MariaDB 문법 일부를 흉내 냄)
  sprites/                  캐릭터 표정 (96px)
archive/database_01of04/    이전 판 (보관, 더 이상 고치지 않음)
```

## Сборка

```bash
python3 build/build.py
```

После изменения `build/pages/wNN.py` запустите сборку: пересоздадутся `weeks/`, `index.html`, `data/` и `cover_manifest.json`.

## О среде SQL

Среда — не настоящий MariaDB, а небольшой движок, имитирующий синтаксис курса (CREATE·ALTER·DROP, ограничения, SELECT·JOIN·GROUP BY·подзапросы, представления, транзакции).
Сообщения об ошибках следуют номерам ошибок MariaDB, но индексы (`CREATE INDEX`, `EXPLAIN`) и реальные права доступа (GRANT·REVOKE) не поддерживаются.
Перед заданиями и экзаменом проверьте запросы ещё раз в настоящем MariaDB (установка — инструкция 1-й недели).

## Предыдущий репозиторий

Этот репозиторий объединил [adminmrobo/database_01of04](https://github.com/adminmrobo/database_01of04) («Лаборатория проектирования баз данных — вечерний класс», занятия 1–4).
Файлы и история коммитов прежней версии хранятся в `archive/database_01of04/` и больше не редактируются.

---

<a id="vi"></a>

# Phòng thí nghiệm Thiết kế Cơ sở dữ liệu — Giải thích buổi 15

Trang web biến bài giảng «Thiết kế cơ sở dữ liệu» (Đại học Gangnam, học kỳ 2 năm 2025) thành **trang giải thích phòng thí nghiệm** theo từng buổi.
Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm và AbaBot giải khái niệm qua thang 4 bậc trong mỗi buổi, và qua trận đối đầu Ruồi giấm với AbaBot cho thấy tiêu chí đánh giá.
Bài thực hành SQL chạy ngay trên **phòng thực hành trong trình duyệt (động cơ mô phỏng MariaDB)** với ví dụ trong trang Notion, không cần cài đặt.

- **Tác giả** Ahn Sangsun (Giám đốc điều hành M-Robo)
- **Giáo trình** Kim Yeonhui, 『Nhập môn cơ sở dữ liệu』 (ấn bản 3), Hanbit Academy — cần kiểm tra năm xuất bản
- **Trang bài giảng Notion** https://mrobo2016.notion.site/2025-2-1ab17a4520ed81cd9040dbae826a48ad
- **Giấy phép** CC BY-NC 4.0 (không dùng vì mục đích thương mại, ghi nguồn)

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 ngôn ngữ ở menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào trực tiếp địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Mở ngay |
|---|---|---|
| 한국어 | `index.html` | [Mở ngay](https://adminmrobo.github.io/data_base_design/index.html) |
| English | `index.en.html` | [Mở ngay](https://adminmrobo.github.io/data_base_design/index.en.html) |
| 中文 | `index.zh.html` | [Mở ngay](https://adminmrobo.github.io/data_base_design/index.zh.html) |
| 日本語 | `index.ja.html` | [Mở ngay](https://adminmrobo.github.io/data_base_design/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Mở ngay](https://adminmrobo.github.io/data_base_design/index.uz.html) |
| Русский | `index.ru.html` | [Mở ngay](https://adminmrobo.github.io/data_base_design/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Mở ngay](https://adminmrobo.github.io/data_base_design/index.vi.html) |
<!-- /i18n:langtable -->

## Xem

- Trang đầu — https://adminmrobo.github.io/data_base_design/index.vi.html (sau khi bật GitHub Pages)
- Nếu tải tệp về, chỉ cần mở `index.html` bằng trình duyệt. Mỗi trang đã gộp CSS·JS·hình ảnh vào một tệp.

## Buổi 15

| Buổi | Trang | Giáo trình | Đối đầu |
|---|---|---|---|
| 1 | [Hướng dẫn sử dụng môn học](weeks/w01_course_guide.vi.html) | — | Ruồi giấm thắng |
| 2 | [Dữ liệu và cơ sở dữ liệu](weeks/w02_data_and_database.vi.html) | Chương 1 | AbaBot thắng |
| 3 | [DBMS](weeks/w03_dbms.vi.html) | Chương 2 | Có điều kiện |
| 4 | [Hệ thống cơ sở dữ liệu](weeks/w04_database_system.vi.html) | Chương 3 | AbaBot bị loại |
| 5 | [Mô hình hóa dữ liệu (E-R)](weeks/w05_er_modeling.vi.html) | Chương 4 | Ruồi giấm thắng |
| 6 | [Mô hình dữ liệu quan hệ](weeks/w06_relational_model.vi.html) | Chương 5 | Hòa |
| 7 | [Phép toán dữ liệu quan hệ](weeks/w07_relational_operations.vi.html) | Chương 6 | Ruồi giấm thắng |
| 8 | [**ÔN GIỮA KỲ**](weeks/w08_midterm_review.vi.html) | Chương 1~6 | AbaBot thắng |
| 9 | [SQL ① Định nghĩa dữ liệu](weeks/w09_sql_ddl.vi.html) | Chương 7 | AbaBot thắng |
| 10 | [SQL ② Thao tác dữ liệu](weeks/w10_sql_dml.vi.html) | Chương 7 | Hòa |
| 11 | [5 bước thiết kế cơ sở dữ liệu](weeks/w11_database_design_process.vi.html) | Chương 8 | Ruồi giấm thắng |
| 12 | [Chuẩn hóa](weeks/w12_normalization.vi.html) | Chương 9 | Có điều kiện |
| 13 | [Giao dịch · phục hồi · kiểm soát đồng thời](weeks/w13_transaction_recovery_concurrency.vi.html) | Chương 10 | Ruồi giấm thắng |
| 14 | [Kỹ thuật ứng dụng cơ sở dữ liệu](weeks/w14_database_applications.vi.html) | — | AbaBot thắng |
| 15 | [**ÔN CUỐI KỲ**](weeks/w15_final_review.vi.html) | Chương 7~10 | Hòa |

Số tuần trong lịch Notion (ví dụ tuần 10 chuẩn hóa) không khớp với trang này. Ô N của mỗi buổi trỏ đến trang Notion tương ứng.

## Cấu trúc

```
index.html                  첫 화면 (15회차 목차, 도구 안내, 보관함)
weeks/w01~w15_*.html        회차 페이지 (단일 파일)
data/KG_00_registry.json    시리즈 지식 그래프 등록부
cover_manifest.json         표지 그림 현황 (16장 모두 반영, 2026-11-22)
assets/img/                 표지 WebP (1600·960) · src/ 원본 PNG
docs/
  COVER_PROMPTS_data_base_design.md   표지 16장 생성 지시문
  REVIEW_supoja_persona.md            수포자 기준(P1~P7)·페르소나 감사 보고서
build/
  build.py                  빌드 (python3 build/build.py)
  pages/index.py, w01~w15.py  회차별 원고
  lab.css, lab.js, kgx.js   공통 스타일·위젯·지식 색인
  minisql.js                SQL 실습실 엔진 (MariaDB 문법 일부를 흉내 냄)
  sprites/                  캐릭터 표정 (96px)
archive/database_01of04/    이전 판 (보관, 더 이상 고치지 않음)
```

## Build

```bash
python3 build/build.py
```

Sau khi sửa `build/pages/wNN.py` và chạy lại, `weeks/`, `index.html`, `data/`, `cover_manifest.json` sẽ được tạo lại.

## Về phòng thực hành SQL

Phòng thực hành không phải MariaDB thật mà là động cơ nhỏ mô phỏng các cú pháp cần cho môn học (CREATE·ALTER·DROP, ràng buộc, SELECT·JOIN·GROUP BY·truy vấn con, view, giao dịch).
Thông báo lỗi theo mã lỗi của MariaDB, nhưng không hỗ trợ chỉ mục (`CREATE INDEX`, `EXPLAIN`) và quyền thực tế (GRANT·REVOKE).
Trước bài tập và kỳ thi, hãy chạy thử thêm một lần trên MariaDB thật (cài đặt: hướng dẫn tuần 1).

## Kho lưu trữ trước đây

Kho này đã gộp [adminmrobo/database_01of04](https://github.com/adminmrobo/database_01of04) («Thiết kế cơ sở dữ liệu — phòng thí nghiệm ban đêm», tuần 1~4).
Tệp và lịch sử commit của bản cũ được lưu trong `archive/database_01of04/` và không còn được chỉnh sửa.

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 数据库设计研究室 — 第15次讲解

这是把江南大学《数据库设计》（2025 学年第 2 学期）课程按每次讲课做成**研究室讲解页面**的网站。
博士、助手 Haru、果蝇研究员、算盘宝每次用 4 格阶梯讲解概念，并通过果蝇与算盘宝的对决展示判断标准。
SQL 实践直接在浏览器内的**实验室（模拟 MariaDB 的引擎）**中运行 Notion 实践页面的示例，无需安装。

- **作者** 安相善（M-Robo 公司 CEO）
- **教材** 金妍熙，《数据库概论》（第 3 版），Hanbit Academy — 出版年份待核实
- **Notion 课程页面** https://mrobo2016.notion.site/2025-2-1ab17a4520ed81cd9040dbae826a48ad
- **许可** CC BY-NC 4.0（非商业使用，需署名）

## 语言

本系列有韩语原版和 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言受支持，会切换到该语言版本。通过翻译版网址进入则直接打开。
- 在网址末尾加上 `?lang=en` 等即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/data_base_design/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/data_base_design/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/data_base_design/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/data_base_design/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/data_base_design/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/data_base_design/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/data_base_design/index.vi.html) |
<!-- /i18n:langtable -->

## 查看

- 首页 — https://adminmrobo.github.io/data_base_design/（开启 GitHub Pages 后）
- 如果下载了文件，用浏览器打开 `index.html` 即可。每个页面的 CSS、JS 和图片都包含在同一文件中。

## 第15讲

| 次 | 页面 | 教材 | 对决 |
|---|---|---|---|
| 1 | [课程使用说明](weeks/w01_course_guide.zh.html) | — | 果蝇胜 |
| 2 | [数据与数据库](weeks/w02_data_and_database.zh.html) | 第1章 | 算盘宝胜 |
| 3 | [DBMS](weeks/w03_dbms.zh.html) | 第2章 | 有条件 |
| 4 | [数据库系统](weeks/w04_database_system.zh.html) | 第3章 | 算盘宝失格 |
| 5 | [数据建模 (E-R)](weeks/w05_er_modeling.zh.html) | 第4章 | 果蝇胜 |
| 6 | [关系数据模型](weeks/w06_relational_model.zh.html) | 第5章 | 平局 |
| 7 | [关系数据运算](weeks/w07_relational_operations.zh.html) | 第6章 | 果蝇胜 |
| 8 | [**期中 REVIEW**](weeks/w08_midterm_review.zh.html) | 第1~6章 | 算盘宝胜 |
| 9 | [SQL ① 数据定义](weeks/w09_sql_ddl.zh.html) | 第7章 | 算盘宝胜 |
| 10 | [SQL ② 数据操作](weeks/w10_sql_dml.zh.html) | 第7章 | 平局 |
| 11 | [数据库设计五阶段](weeks/w11_database_design_process.zh.html) | 第8章 | 果蝇胜 |
| 12 | [规范化](weeks/w12_normalization.zh.html) | 第9章 | 有条件 |
| 13 | [事务 · 恢复 · 并发控制](weeks/w13_transaction_recovery_concurrency.zh.html) | 第10章 | 果蝇胜 |
| 14 | [数据库应用技术](weeks/w14_database_applications.zh.html) | — | 算盘宝胜 |
| 15 | [**期末 REVIEW**](weeks/w15_final_review.zh.html) | 第7~10章 | 平局 |

Notion 日程表中的周次编号（例如第10周 规范化）与本网站不同。每次课的 N 方框指向对应的 Notion 页面。

## 结构

```
index.html                  첫 화면 (15회차 목차, 도구 안내, 보관함)
weeks/w01~w15_*.html        회차 페이지 (단일 파일)
data/KG_00_registry.json    시리즈 지식 그래프 등록부
cover_manifest.json         표지 그림 현황 (16장 모두 반영, 2026-11-22)
assets/img/                 표지 WebP (1600·960) · src/ 원본 PNG
docs/
  COVER_PROMPTS_data_base_design.md   표지 16장 생성 지시문
  REVIEW_supoja_persona.md            수포자 기준(P1~P7)·페르소나 감사 보고서
build/
  build.py                  빌드 (python3 build/build.py)
  pages/index.py, w01~w15.py  회차별 원고
  lab.css, lab.js, kgx.js   공통 스타일·위젯·지식 색인
  minisql.js                SQL 실습실 엔진 (MariaDB 문법 일부를 흉내 냄)
  sprites/                  캐릭터 표정 (96px)
archive/database_01of04/    이전 판 (보관, 더 이상 고치지 않음)
```

## 构建

```bash
python3 build/build.py
```

修改 `build/pages/wNN.py` 后运行，将重新生成 `weeks/`、`index.html`、`data/` 和 `cover_manifest.json`。

## 关于 SQL 实验室

实验室不是真正的 MariaDB，而是模拟本课程所需语法（CREATE·ALTER·DROP、约束条件、SELECT·JOIN·GROUP BY·子查询、视图、事务）的小型引擎。
错误信息遵循 MariaDB 的错误编号，但不支持索引（`CREATE INDEX`、`EXPLAIN`）和实际权限（GRANT·REVOKE）。
作业或考试前，请在真实的 MariaDB 中再运行一次（安装方法见第1周说明）。

## 之前的仓库

本仓库已合并 [adminmrobo/database_01of04](https://github.com/adminmrobo/database_01of04)（「数据库设计 — 夜间研究室」，第1~4周）。
旧版本的文件与提交记录保存在 `archive/database_01of04/` 中，不再修改。

---

<a id="en"></a>

# Database Design Lab — Session 15 Commentary

This site turns the lectures of Gangnam University's "Database Design" (Fall 2025) into a **lab commentary page** for each session.
Doctor, assistant Haru, the Fruit Fly Researcher, and AbaBot explain each concept over a four-step ladder, and a Fruit Fly vs. AbaBot showdown shows the criteria for judgment.
SQL exercises from the Notion practice pages run **directly in the in-browser SQL lab (a MariaDB-like engine)** with no installation.

- **Author** Ahn Sangsun (CEO, M-Robo Inc.)
- **Textbook** Kim Yeonhee, *Introduction to Database* (3rd ed.), Hanbit Academy — publication year needs checking
- **Notion lecture page** https://mrobo2016.notion.site/2025-2-1ab17a4520ed81cd9040dbae826a48ad
- **License** CC BY-NC 4.0 (non-commercial use, attribution required)

## Languages

This series is available in the Korean original and six translations.

- To choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to a Korean page, if your browser language is supported, the page moves to that language version. Opening a translated address keeps that version.
- Append `?lang=en` (for example) to the address to open that language directly.
- Language files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/data_base_design/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/data_base_design/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/data_base_design/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/data_base_design/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/data_base_design/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/data_base_design/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/data_base_design/index.vi.html) |
<!-- /i18n:langtable -->

## Viewing

- Home page — https://adminmrobo.github.io/data_base_design/index.en.html (after enabling GitHub Pages)
- If you downloaded the files, open `index.html` in a browser. Each page includes its CSS, JS, and figures in a single file.

## Week 15

| Session | Page | Textbook | Showdown |
|---|---|---|---|
| 1 | [Course user guide](weeks/w01_course_guide.en.html) | — | Fruit Fly wins |
| 2 | [Data and databases](weeks/w02_data_and_database.en.html) | Ch. 1 | AbaBot wins |
| 3 | [DBMS](weeks/w03_dbms.en.html) | Ch. 2 | Conditional |
| 4 | [Database systems](weeks/w04_database_system.en.html) | Ch. 3 | AbaBot disqualified |
| 5 | [Data modeling (E-R)](weeks/w05_er_modeling.en.html) | Ch. 4 | Fruit Fly wins |
| 6 | [Relational data model](weeks/w06_relational_model.en.html) | Ch. 5 | Draw |
| 7 | [Relational operations](weeks/w07_relational_operations.en.html) | Ch. 6 | Fruit Fly wins |
| 8 | [**Midterm REVIEW**](weeks/w08_midterm_review.en.html) | Ch. 1–6 | AbaBot wins |
| 9 | [SQL ① Data definition](weeks/w09_sql_ddl.en.html) | Chapter 7 | AbaBot wins |
| 10 | [SQL ② Data manipulation](weeks/w10_sql_dml.en.html) | Chapter 7 | Draw |
| 11 | [Five-step database design process](weeks/w11_database_design_process.en.html) | Chapter 8 | Fruit Fly wins |
| 12 | [Normalization](weeks/w12_normalization.en.html) | Chapter 9 | Conditional |
| 13 | [Transactions · recovery · concurrency control](weeks/w13_transaction_recovery_concurrency.en.html) | Chapter 10 | Fruit Fly wins |
| 14 | [Database application technologies](weeks/w14_database_applications.en.html) | — | AbaBot wins |
| 15 | [**Final REVIEW**](weeks/w15_final_review.en.html) | Ch. 7–10 | Draw |

Week numbers in the Notion schedule (for example, Week 10 normalization) do not match this site. The N box in each session links to the corresponding Notion page.

## Structure

```
index.html                  첫 화면 (15회차 목차, 도구 안내, 보관함)
weeks/w01~w15_*.html        회차 페이지 (단일 파일)
data/KG_00_registry.json    시리즈 지식 그래프 등록부
cover_manifest.json         표지 그림 현황 (16장 모두 반영, 2026-11-22)
assets/img/                 표지 WebP (1600·960) · src/ 원본 PNG
docs/
  COVER_PROMPTS_data_base_design.md   표지 16장 생성 지시문
  REVIEW_supoja_persona.md            수포자 기준(P1~P7)·페르소나 감사 보고서
build/
  build.py                  빌드 (python3 build/build.py)
  pages/index.py, w01~w15.py  회차별 원고
  lab.css, lab.js, kgx.js   공통 스타일·위젯·지식 색인
  minisql.js                SQL 실습실 엔진 (MariaDB 문법 일부를 흉내 냄)
  sprites/                  캐릭터 표정 (96px)
archive/database_01of04/    이전 판 (보관, 더 이상 고치지 않음)
```

## Build

```bash
python3 build/build.py
```

After editing `build/pages/wNN.py`, run the build to regenerate `weeks/`, `index.html`, `data/`, and `cover_manifest.json`.

## About the SQL lab

The lab is not a real MariaDB. It is a small engine that imitates the syntax needed for this course (CREATE·ALTER·DROP, constraints, SELECT·JOIN·GROUP BY·subqueries, views, transactions).
Error messages follow MariaDB's error numbers, but indexes (`CREATE INDEX`, `EXPLAIN`) and real privileges (GRANT·REVOKE) are not supported.
Before assignments or exams, run your queries once more on a real MariaDB (installation: see the Week 1 guide).

## Previous repository

This repository absorbed [adminmrobo/database_01of04](https://github.com/adminmrobo/database_01of04) ("Database Design — Night Lab", Weeks 1–4).
Files and commit history from the previous version are kept in `archive/database_01of04/` and are no longer edited.

---

<a id="zh"></a>

# 数据库设计研究室 — 第15次讲解

这是把江南大学《数据库设计》（2025 学年第 2 学期）课程按每次讲课做成**研究室讲解页面**的网站。
博士、助手 Haru、果蝇研究员、算盘宝每次用 4 格阶梯讲解概念，并通过果蝇与算盘宝的对决展示判断标准。
SQL 实践直接在浏览器内的**实验室（模拟 MariaDB 的引擎）**中运行 Notion 实践页面的示例，无需安装。

- **作者** 安相善（M-Robo 公司 CEO）
- **教材** 金妍熙，《数据库概论》（第 3 版），Hanbit Academy — 出版年份待核实
- **Notion 课程页面** https://mrobo2016.notion.site/2025-2-1ab17a4520ed81cd9040dbae826a48ad
- **许可** CC BY-NC 4.0（非商业使用，需署名）

## 语言

本系列有韩语原版和 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言受支持，会切换到该语言版本。通过翻译版网址进入则直接打开。
- 在网址末尾加上 `?lang=en` 等即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/data_base_design/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/data_base_design/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/data_base_design/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/data_base_design/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/data_base_design/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/data_base_design/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/data_base_design/index.vi.html) |
<!-- /i18n:langtable -->

## 查看

- 首页 — https://adminmrobo.github.io/data_base_design/（开启 GitHub Pages 后）
- 如果下载了文件，用浏览器打开 `index.html` 即可。每个页面的 CSS、JS 和图片都包含在同一文件中。

## 第15讲

| 次 | 页面 | 教材 | 对决 |
|---|---|---|---|
| 1 | [课程使用说明](weeks/w01_course_guide.zh.html) | — | 果蝇胜 |
| 2 | [数据与数据库](weeks/w02_data_and_database.zh.html) | 第1章 | 算盘宝胜 |
| 3 | [DBMS](weeks/w03_dbms.zh.html) | 第2章 | 有条件 |
| 4 | [数据库系统](weeks/w04_database_system.zh.html) | 第3章 | 算盘宝失格 |
| 5 | [数据建模 (E-R)](weeks/w05_er_modeling.zh.html) | 第4章 | 果蝇胜 |
| 6 | [关系数据模型](weeks/w06_relational_model.zh.html) | 第5章 | 平局 |
| 7 | [关系数据运算](weeks/w07_relational_operations.zh.html) | 第6章 | 果蝇胜 |
| 8 | [**期中 REVIEW**](weeks/w08_midterm_review.zh.html) | 第1~6章 | 算盘宝胜 |
| 9 | [SQL ① 数据定义](weeks/w09_sql_ddl.zh.html) | 第7章 | 算盘宝胜 |
| 10 | [SQL ② 数据操作](weeks/w10_sql_dml.zh.html) | 第7章 | 平局 |
| 11 | [数据库设计五阶段](weeks/w11_database_design_process.zh.html) | 第8章 | 果蝇胜 |
| 12 | [规范化](weeks/w12_normalization.zh.html) | 第9章 | 有条件 |
| 13 | [事务 · 恢复 · 并发控制](weeks/w13_transaction_recovery_concurrency.zh.html) | 第10章 | 果蝇胜 |
| 14 | [数据库应用技术](weeks/w14_database_applications.zh.html) | — | 算盘宝胜 |
| 15 | [**期末 REVIEW**](weeks/w15_final_review.zh.html) | 第7~10章 | 平局 |

Notion 日程表中的周次编号（例如第10周 规范化）与本网站不同。每次课的 N 方框指向对应的 Notion 页面。

## 结构

```
index.html                  첫 화면 (15회차 목차, 도구 안내, 보관함)
weeks/w01~w15_*.html        회차 페이지 (단일 파일)
data/KG_00_registry.json    시리즈 지식 그래프 등록부
cover_manifest.json         표지 그림 현황 (16장 모두 반영, 2026-11-22)
assets/img/                 표지 WebP (1600·960) · src/ 원본 PNG
docs/
  COVER_PROMPTS_data_base_design.md   표지 16장 생성 지시문
  REVIEW_supoja_persona.md            수포자 기준(P1~P7)·페르소나 감사 보고서
build/
  build.py                  빌드 (python3 build/build.py)
  pages/index.py, w01~w15.py  회차별 원고
  lab.css, lab.js, kgx.js   공통 스타일·위젯·지식 색인
  minisql.js                SQL 실습실 엔진 (MariaDB 문법 일부를 흉내 냄)
  sprites/                  캐릭터 표정 (96px)
archive/database_01of04/    이전 판 (보관, 더 이상 고치지 않음)
```

## 构建

```bash
python3 build/build.py
```

修改 `build/pages/wNN.py` 后运行，将重新生成 `weeks/`、`index.html`、`data/` 和 `cover_manifest.json`。

## 关于 SQL 实验室

实验室不是真正的 MariaDB，而是模拟本课程所需语法（CREATE·ALTER·DROP、约束条件、SELECT·JOIN·GROUP BY·子查询、视图、事务）的小型引擎。
错误信息遵循 MariaDB 的错误编号，但不支持索引（`CREATE INDEX`、`EXPLAIN`）和实际权限（GRANT·REVOKE）。
作业或考试前，请在真实的 MariaDB 中再运行一次（安装方法见第1周说明）。

## 之前的仓库

本仓库已合并 [adminmrobo/database_01of04](https://github.com/adminmrobo/database_01of04)（「数据库设计 — 夜间研究室」，第1~4周）。
旧版本的文件与提交记录保存在 `archive/database_01of04/` 中，不再修改。

---

<a id="ja"></a>

# データベース設計研究室 — 第15回解説

江南大学「データベース設計」（2025年2学期）の講義を回ごとの**研究室解説ページ**にしたサイトです。
博士・助手のハル・ショウジョウバエ研究員・アバボットが回ごとに概念を4マスのはしごで解き、ショウジョウバエとアバボットの対決で判断基準を示します。
SQL実習はNotionの実習ページの例題を、**インストール不要のブラウザ内実習室（MariaDB風エンジン）**でそのまま実行できます。

- **著者** アン・サンソン（(株)M-Robo 代表）
- **教材** キム・ヨンヒ『データベース概論』（第3版）、ハンビット・アカデミー — 出版年は要確認
- **Notion講義ページ** https://mrobo2016.notion.site/2025-2-1ab17a4520ed81cd9040dbae826a48ad
- **ライセンス** CC BY-NC 4.0（非営利利用、出典表示）

## 言語

このシリーズは韓国語の原本と外国語版6つで見ることができます。

- 選び方：画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて来ると、ブラウザの言語が対応言語の場合、その言語版に移ります。翻訳版のアドレスで来た場合はそのまま開きます。
- アドレスの最後に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐに見る |
|---|---|---|
| 한국어 | `index.html` | [すぐに見る](https://adminmrobo.github.io/data_base_design/index.html) |
| English | `index.en.html` | [すぐに見る](https://adminmrobo.github.io/data_base_design/index.en.html) |
| 中文 | `index.zh.html` | [すぐに見る](https://adminmrobo.github.io/data_base_design/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐに見る](https://adminmrobo.github.io/data_base_design/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐに見る](https://adminmrobo.github.io/data_base_design/index.uz.html) |
| Русский | `index.ru.html` | [すぐに見る](https://adminmrobo.github.io/data_base_design/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐに見る](https://adminmrobo.github.io/data_base_design/index.vi.html) |
<!-- /i18n:langtable -->

## 表示

- トップ画面 — https://adminmrobo.github.io/data_base_design/（GitHub Pagesを有効にした後）
- ファイルをダウンロードした場合は `index.html` をブラウザで開けばOKです。各ページのCSS・JS・図は1つのファイルに入っています。

## 第15回

| 回 | ページ | 教科書 | 対決 |
|---|---|---|---|
| 1 | [科目の利用説明書](weeks/w01_course_guide.ja.html) | — | ショウジョウバエの勝ち |
| 2 | [データとデータベース](weeks/w02_data_and_database.ja.html) | 1章 | アバボットの勝ち |
| 3 | [DBMS](weeks/w03_dbms.ja.html) | 2章 | 条件付き |
| 4 | [データベースシステム](weeks/w04_database_system.ja.html) | 3章 | アバボット失格 |
| 5 | [データモデリング (E-R)](weeks/w05_er_modeling.ja.html) | 4章 | ショウジョウバエの勝ち |
| 6 | [関係データモデル](weeks/w06_relational_model.ja.html) | 5章 | 引き分け |
| 7 | [関係データ演算](weeks/w07_relational_operations.ja.html) | 6章 | ショウジョウバエの勝ち |
| 8 | [**中間REVIEW**](weeks/w08_midterm_review.ja.html) | 1〜6章 | アバボットの勝ち |
| 9 | [SQL① データ定義](weeks/w09_sql_ddl.ja.html) | 7章 | アバボットの勝ち |
| 10 | [SQL② データ操作](weeks/w10_sql_dml.ja.html) | 7章 | 引き分け |
| 11 | [データベース設計 5段階](weeks/w11_database_design_process.ja.html) | 8章 | ショウジョウバエの勝ち |
| 12 | [正規化](weeks/w12_normalization.ja.html) | 9章 | 条件付き |
| 13 | [トランザクション・回復・並行制御](weeks/w13_transaction_recovery_concurrency.ja.html) | 10章 | ショウジョウバエの勝ち |
| 14 | [データベース応用技術](weeks/w14_database_applications.ja.html) | — | アバボットの勝ち |
| 15 | [**期末REVIEW**](weeks/w15_final_review.ja.html) | 7〜10章 | 引き分け |

Notionの日程表の週番号（例：10週目 正規化）はこのサイトとは異なります。各回のNマスが該当するNotionページを指しています。

## 構成

```
index.html                  첫 화면 (15회차 목차, 도구 안내, 보관함)
weeks/w01~w15_*.html        회차 페이지 (단일 파일)
data/KG_00_registry.json    시리즈 지식 그래프 등록부
cover_manifest.json         표지 그림 현황 (16장 모두 반영, 2026-11-22)
assets/img/                 표지 WebP (1600·960) · src/ 원본 PNG
docs/
  COVER_PROMPTS_data_base_design.md   표지 16장 생성 지시문
  REVIEW_supoja_persona.md            수포자 기준(P1~P7)·페르소나 감사 보고서
build/
  build.py                  빌드 (python3 build/build.py)
  pages/index.py, w01~w15.py  회차별 원고
  lab.css, lab.js, kgx.js   공통 스타일·위젯·지식 색인
  minisql.js                SQL 실습실 엔진 (MariaDB 문법 일부를 흉내 냄)
  sprites/                  캐릭터 표정 (96px)
archive/database_01of04/    이전 판 (보관, 더 이상 고치지 않음)
```

## ビルド

```bash
python3 build/build.py
```

`build/pages/wNN.py` を直してから実行すると、`weeks/`・`index.html`・`data/`・`cover_manifest.json` が作り直されます。

## SQL実習室について

実習室は実際のMariaDBではなく、この講義に必要な文法（CREATE・ALTER・DROP、制約、SELECT・JOIN・GROUP BY・副問い合わせ、ビュー、トランザクション）を真似た小さなエンジンです。
エラーメッセージはMariaDBのエラー番号に従いますが、索引（`CREATE INDEX`・`EXPLAIN`）と実際の権限（GRANT・REVOKE）には対応していません。
課題・試験の前には、実際のMariaDBでもう一度実行してみてください（インストール：1週目の案内）。

## 以前のリポジトリ

このリポジトリは [adminmrobo/database_01of04](https://github.com/adminmrobo/database_01of04)（「データベース設計 — 夜間研究室」、1〜4週）を取り込みました。
以前の版のファイルとコミット履歴は `archive/database_01of04/` に保管しており、これ以上は修正しません。

---

<a id="uz"></a>

# Ma'lumotlar bazasi loyihalash laboratoriyasi — 15-dars sharhi

Kangnam universiteti «Ma'lumotlar bazasini loyihalash» (2025-yil 2-semestr) kursi har bir dars uchun **laboratoriya sharhi sahifasi** sifatida tayyorlangan sayt.
Doktor, yordamchi Haru, Meva pashshasi tadqiqotchisi va AbaBot har darsda tushunchani 4 pog'onali zinapoyada yechadi va Fruit fly bilan AbaBot bellashuvi orqali mezonni ko'rsatadi.
SQL mashqlari Notion mashq sahifasidagi misollarni **o'rnatishsiz brauzerdagi mashq xonasida (MariaDB'ga o'xshash mexanizm)** bevosita ishga tushiradi.

- **Muallif** Ahn Sangsun (M-Robo kompaniyasi rahbari)
- **Darslik** Kim Yonhi, «Ma'lumotlar bazasi asoslari» (3-nashr), Hanbit Academy — nashr yili tekshirilishi kerak
- **Notion kurs sahifasi** https://mrobo2016.notion.site/2025-2-1ab17a4520ed81cd9040dbae826a48ad
- **Litsenziya** CC BY-NC 4.0 (tijoriy bo'lmagan foydalanish, manbani ko'rsatish)

## Tillar

Bu seriya koreyscha asl nusxa va 6 ta chet tilidagi nusxa bilan o'qilishi mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro'yxatidan yoki o'ng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreyscha sahifaga birinchi kirganingizda, brauzer tili qo'llab-quvvatlanadigan bo'lsa, o'sha tildagi nusxaga o'tadi. Tarjima manzili orqali kirsangiz, o'sha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shsangiz, o'sha tilda to'g'ridan-to'g'ri ochiladi.
- Tilli nusxa fayli `nom.til_kodi.html` ko'rinishida bo'ladi.

<!-- i18n:langtable -->
| Tillar | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/data_base_design/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/data_base_design/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/data_base_design/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/data_base_design/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/data_base_design/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/data_base_design/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/data_base_design/index.vi.html) |
<!-- /i18n:langtable -->

## Ko'rish

- Bosh sahifa — https://adminmrobo.github.io/data_base_design/index.uz.html (GitHub Pages yoqilgandan keyin)
- Fayllarni yuklab olgan bo'lsangiz, `index.html` faylini brauzerda oching. Har bir sahifada CSS, JS va rasmlar bitta faylga joylashgan.

## 15-dars

| Dars | Sahifa | Darslik | Bellashuv |
|---|---|---|---|
| 1 | [Kurs qo'llanmasi](weeks/w01_course_guide.uz.html) | — | Fruit fly g'olib |
| 2 | [Ma'lumotlar va ma'lumotlar bazasi](weeks/w02_data_and_database.uz.html) | 1-bob | AbaBot g'olib |
| 3 | [DBMS](weeks/w03_dbms.uz.html) | 2-bob | Shartli |
| 4 | [Ma'lumotlar bazasi tizimi](weeks/w04_database_system.uz.html) | 3-bob | AbaBot diskvalifikatsiya |
| 5 | [Ma'lumotlar modellashtirish (E-R)](weeks/w05_er_modeling.uz.html) | 4-bob | Fruit fly g'olib |
| 6 | [Munosabatli ma'lumotlar modeli](weeks/w06_relational_model.uz.html) | 5-bob | Durrang |
| 7 | [Munosabatli ma'lumotlar amallari](weeks/w07_relational_operations.uz.html) | 6-bob | Fruit fly g'olib |
| 8 | [**Oraliq TAKRORI**](weeks/w08_midterm_review.uz.html) | 1–6-boblar | AbaBot g'olib |
| 9 | [SQL ① Ma'lumotlarni aniqlash](weeks/w09_sql_ddl.uz.html) | 7-bob | AbaBot g'olib |
| 10 | [SQL ② Ma'lumotlar bilan ishlash](weeks/w10_sql_dml.uz.html) | 7-bob | Durrang |
| 11 | [Ma'lumotlar bazasini loyihalash 5 bosqich](weeks/w11_database_design_process.uz.html) | 8-bob | Fruit fly g'olib |
| 12 | [Normallashtirish](weeks/w12_normalization.uz.html) | 9-bob | Shartli |
| 13 | [Tranzaksiya · tiklash · parallel boshqarish](weeks/w13_transaction_recovery_concurrency.uz.html) | 10-bob | Fruit fly g'olib |
| 14 | [Ma'lumotlar bazasi ilovalari texnologiyalari](weeks/w14_database_applications.uz.html) | — | AbaBot g'olib |
| 15 | [**Yakuniy TAKRORI**](weeks/w15_final_review.uz.html) | 7–10-boblar | Durrang |

Notion jadvalidagi hafta raqamlari (masalan, 10-hafta normallashtirish) bu saytdan farq qiladi. Har bir dars N katagi tegishli Notion sahifasiga olib boradi.

## Tuzilma

```
index.html                  첫 화면 (15회차 목차, 도구 안내, 보관함)
weeks/w01~w15_*.html        회차 페이지 (단일 파일)
data/KG_00_registry.json    시리즈 지식 그래프 등록부
cover_manifest.json         표지 그림 현황 (16장 모두 반영, 2026-11-22)
assets/img/                 표지 WebP (1600·960) · src/ 원본 PNG
docs/
  COVER_PROMPTS_data_base_design.md   표지 16장 생성 지시문
  REVIEW_supoja_persona.md            수포자 기준(P1~P7)·페르소나 감사 보고서
build/
  build.py                  빌드 (python3 build/build.py)
  pages/index.py, w01~w15.py  회차별 원고
  lab.css, lab.js, kgx.js   공통 스타일·위젯·지식 색인
  minisql.js                SQL 실습실 엔진 (MariaDB 문법 일부를 흉내 냄)
  sprites/                  캐릭터 표정 (96px)
archive/database_01of04/    이전 판 (보관, 더 이상 고치지 않음)
```

## Yig'ish

```bash
python3 build/build.py
```

`build/pages/wNN.py` faylini o'zgartirib ishga tushirsangiz, `weeks/`, `index.html`, `data/` va `cover_manifest.json` qayta yaratiladi.

## SQL mashq xonasi haqida

Mashq xonasi haqiqiy MariaDB emas, balki bu kurs uchun kerakli sintaksisni (CREATE·ALTER·DROP, cheklovlar, SELECT·JOIN·GROUP BY·ichki so'rov, ko'rinish, tranzaksiya) taqlid qiluvchi kichik mexanizm.
Xato xabarlari MariaDB xato raqamlariga mos, lekin indekslar (`CREATE INDEX`, `EXPLAIN`) va haqiqiy huquqlar (GRANT·REVOKE) qo'llab-quvvatlanmaydi.
Vazifa va imtihondan oldin haqiqiy MariaDB'da bir marta ham sinab ko'ring (o'rnatish: 1-hafta yo'riqnomasi).

## Oldingi repozitoriy

Bu repozitoriy [adminmrobo/database_01of04](https://github.com/adminmrobo/database_01of04) («Ma'lumotlar bazasini loyihalash — kechki laboratoriya», 1–4-haftalar) ni o'z ichiga oldi.
Oldingi nusxaning fayllari va commit tarixi `archive/database_01of04/` da saqlanadi va endi o'zgartirilmaydi.

---

<a id="ru"></a>

# Лаборатория проектирования баз данных — разбор 15-го занятия

Сайт с разбором занятий курса «Проектирование баз данных» (Ганнамский университет, осень 2025) в виде **страниц лаборатории** по каждому занятию.
Доктор, ассистентка Хару, Исследователь-дрозофила и АбаБот на каждом занятии разбирают понятие по четырёхклеточной лестнице и показывают критерии через поединок дрозофилы и АбаБота.
Практика SQL: примеры из страниц занятий Notion запускаются **прямо в браузере, в учебной среде (имитация MariaDB)**, без установки.

- **Автор** Ан Сансун (генеральный директор M-Robo)
- **Учебник** Ким Ёнхи, «Введение в базы данных» (3-е изд.), Hanbit Academy — год издания требует проверки
- **Страница курса в Notion** https://mrobo2016.notion.site/2025-2-1ab17a4520ed81cd9040dbae826a48ad
- **Лицензия** CC BY-NC 4.0 (некоммерческое использование, с указанием авторства)

## Языки

Эта серия доступна на корейском оригинале и на 6 иностранных языках.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбор запоминается в браузере.
- Автоматический переход: при первом входе на корейскую страницу, если язык браузера поддерживается, страница откроется в этом языке. Если вы открыли адрес перевода, он откроется как есть.
- Можно дописать к адресу, например `?lang=en`, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Языки | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/data_base_design/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/data_base_design/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/data_base_design/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/data_base_design/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/data_base_design/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/data_base_design/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/data_base_design/index.vi.html) |
<!-- /i18n:langtable -->

## Открыть

- Главная страница — https://adminmrobo.github.io/data_base_design/index.ru.html (после включения GitHub Pages)
- Если вы скачали файлы, откройте `index.html` в браузере. CSS, JS и изображения каждой страницы находятся в одном файле.

## 15 занятий

| Занятие | Страница | Учебник | Поединок |
|---|---|---|---|
| 1 | [Руководство по курсу](weeks/w01_course_guide.ru.html) | — | Победила дрозофила |
| 2 | [Данные и базы данных](weeks/w02_data_and_database.ru.html) | Глава 1 | Победил АбаБот |
| 3 | [DBMS](weeks/w03_dbms.ru.html) | Глава 2 | С условием |
| 4 | [Система баз данных](weeks/w04_database_system.ru.html) | Глава 3 | АбаБот дисквалифицирован |
| 5 | [Моделирование данных (E-R)](weeks/w05_er_modeling.ru.html) | Глава 4 | Победила дрозофила |
| 6 | [Реляционная модель данных](weeks/w06_relational_model.ru.html) | Глава 5 | Ничья |
| 7 | [Реляционные операции](weeks/w07_relational_operations.ru.html) | Глава 6 | Победила дрозофила |
| 8 | [**ПОВТОРЕНИЕ к середине семестра**](weeks/w08_midterm_review.ru.html) | Главы 1–6 | Победил АбаБот |
| 9 | [SQL ① Определение данных](weeks/w09_sql_ddl.ru.html) | Глава 7 | Победил АбаБот |
| 10 | [SQL ② Манипулирование данными](weeks/w10_sql_dml.ru.html) | Глава 7 | Ничья |
| 11 | [Пять этапов проектирования БД](weeks/w11_database_design_process.ru.html) | Глава 8 | Победила дрозофила |
| 12 | [Нормализация](weeks/w12_normalization.ru.html) | Глава 9 | С условием |
| 13 | [Транзакции · восстановление · управление конкурентным доступом](weeks/w13_transaction_recovery_concurrency.ru.html) | Глава 10 | Победила дрозофила |
| 14 | [Прикладные технологии баз данных](weeks/w14_database_applications.ru.html) | — | Победил АбаБот |
| 15 | [**ПОВТОРЕНИЕ к экзамену**](weeks/w15_final_review.ru.html) | Главы 7–10 | Ничья |

Номера недель в расписании Notion (например, «10-я неделя — нормализация») не совпадают с этим сайтом. Блок N в каждом занятии ведёт на соответствующую страницу Notion.

## Структура

```
index.html                  첫 화면 (15회차 목차, 도구 안내, 보관함)
weeks/w01~w15_*.html        회차 페이지 (단일 파일)
data/KG_00_registry.json    시리즈 지식 그래프 등록부
cover_manifest.json         표지 그림 현황 (16장 모두 반영, 2026-11-22)
assets/img/                 표지 WebP (1600·960) · src/ 원본 PNG
docs/
  COVER_PROMPTS_data_base_design.md   표지 16장 생성 지시문
  REVIEW_supoja_persona.md            수포자 기준(P1~P7)·페르소나 감사 보고서
build/
  build.py                  빌드 (python3 build/build.py)
  pages/index.py, w01~w15.py  회차별 원고
  lab.css, lab.js, kgx.js   공통 스타일·위젯·지식 색인
  minisql.js                SQL 실습실 엔진 (MariaDB 문법 일부를 흉내 냄)
  sprites/                  캐릭터 표정 (96px)
archive/database_01of04/    이전 판 (보관, 더 이상 고치지 않음)
```

## Сборка

```bash
python3 build/build.py
```

После изменения `build/pages/wNN.py` запустите сборку: пересоздадутся `weeks/`, `index.html`, `data/` и `cover_manifest.json`.

## О среде SQL

Среда — не настоящий MariaDB, а небольшой движок, имитирующий синтаксис курса (CREATE·ALTER·DROP, ограничения, SELECT·JOIN·GROUP BY·подзапросы, представления, транзакции).
Сообщения об ошибках следуют номерам ошибок MariaDB, но индексы (`CREATE INDEX`, `EXPLAIN`) и реальные права доступа (GRANT·REVOKE) не поддерживаются.
Перед заданиями и экзаменом проверьте запросы ещё раз в настоящем MariaDB (установка — инструкция 1-й недели).

## Предыдущий репозиторий

Этот репозиторий объединил [adminmrobo/database_01of04](https://github.com/adminmrobo/database_01of04) («Лаборатория проектирования баз данных — вечерний класс», занятия 1–4).
Файлы и история коммитов прежней версии хранятся в `archive/database_01of04/` и больше не редактируются.

---

<a id="vi"></a>

# Phòng thí nghiệm Thiết kế Cơ sở dữ liệu — Giải thích buổi 15

Trang web biến bài giảng «Thiết kế cơ sở dữ liệu» (Đại học Gangnam, học kỳ 2 năm 2025) thành **trang giải thích phòng thí nghiệm** theo từng buổi.
Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm và AbaBot giải khái niệm qua thang 4 bậc trong mỗi buổi, và qua trận đối đầu Ruồi giấm với AbaBot cho thấy tiêu chí đánh giá.
Bài thực hành SQL chạy ngay trên **phòng thực hành trong trình duyệt (động cơ mô phỏng MariaDB)** với ví dụ trong trang Notion, không cần cài đặt.

- **Tác giả** Ahn Sangsun (Giám đốc điều hành M-Robo)
- **Giáo trình** Kim Yeonhui, 『Nhập môn cơ sở dữ liệu』 (ấn bản 3), Hanbit Academy — cần kiểm tra năm xuất bản
- **Trang bài giảng Notion** https://mrobo2016.notion.site/2025-2-1ab17a4520ed81cd9040dbae826a48ad
- **Giấy phép** CC BY-NC 4.0 (không dùng vì mục đích thương mại, ghi nguồn)

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 ngôn ngữ ở menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào trực tiếp địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Mở ngay |
|---|---|---|
| 한국어 | `index.html` | [Mở ngay](https://adminmrobo.github.io/data_base_design/index.html) |
| English | `index.en.html` | [Mở ngay](https://adminmrobo.github.io/data_base_design/index.en.html) |
| 中文 | `index.zh.html` | [Mở ngay](https://adminmrobo.github.io/data_base_design/index.zh.html) |
| 日本語 | `index.ja.html` | [Mở ngay](https://adminmrobo.github.io/data_base_design/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Mở ngay](https://adminmrobo.github.io/data_base_design/index.uz.html) |
| Русский | `index.ru.html` | [Mở ngay](https://adminmrobo.github.io/data_base_design/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Mở ngay](https://adminmrobo.github.io/data_base_design/index.vi.html) |
<!-- /i18n:langtable -->

## Xem

- Trang đầu — https://adminmrobo.github.io/data_base_design/index.vi.html (sau khi bật GitHub Pages)
- Nếu tải tệp về, chỉ cần mở `index.html` bằng trình duyệt. Mỗi trang đã gộp CSS·JS·hình ảnh vào một tệp.

## Buổi 15

| Buổi | Trang | Giáo trình | Đối đầu |
|---|---|---|---|
| 1 | [Hướng dẫn sử dụng môn học](weeks/w01_course_guide.vi.html) | — | Ruồi giấm thắng |
| 2 | [Dữ liệu và cơ sở dữ liệu](weeks/w02_data_and_database.vi.html) | Chương 1 | AbaBot thắng |
| 3 | [DBMS](weeks/w03_dbms.vi.html) | Chương 2 | Có điều kiện |
| 4 | [Hệ thống cơ sở dữ liệu](weeks/w04_database_system.vi.html) | Chương 3 | AbaBot bị loại |
| 5 | [Mô hình hóa dữ liệu (E-R)](weeks/w05_er_modeling.vi.html) | Chương 4 | Ruồi giấm thắng |
| 6 | [Mô hình dữ liệu quan hệ](weeks/w06_relational_model.vi.html) | Chương 5 | Hòa |
| 7 | [Phép toán dữ liệu quan hệ](weeks/w07_relational_operations.vi.html) | Chương 6 | Ruồi giấm thắng |
| 8 | [**ÔN GIỮA KỲ**](weeks/w08_midterm_review.vi.html) | Chương 1~6 | AbaBot thắng |
| 9 | [SQL ① Định nghĩa dữ liệu](weeks/w09_sql_ddl.vi.html) | Chương 7 | AbaBot thắng |
| 10 | [SQL ② Thao tác dữ liệu](weeks/w10_sql_dml.vi.html) | Chương 7 | Hòa |
| 11 | [5 bước thiết kế cơ sở dữ liệu](weeks/w11_database_design_process.vi.html) | Chương 8 | Ruồi giấm thắng |
| 12 | [Chuẩn hóa](weeks/w12_normalization.vi.html) | Chương 9 | Có điều kiện |
| 13 | [Giao dịch · phục hồi · kiểm soát đồng thời](weeks/w13_transaction_recovery_concurrency.vi.html) | Chương 10 | Ruồi giấm thắng |
| 14 | [Kỹ thuật ứng dụng cơ sở dữ liệu](weeks/w14_database_applications.vi.html) | — | AbaBot thắng |
| 15 | [**ÔN CUỐI KỲ**](weeks/w15_final_review.vi.html) | Chương 7~10 | Hòa |

Số tuần trong lịch Notion (ví dụ tuần 10 chuẩn hóa) không khớp với trang này. Ô N của mỗi buổi trỏ đến trang Notion tương ứng.

## Cấu trúc

```
index.html                  첫 화면 (15회차 목차, 도구 안내, 보관함)
weeks/w01~w15_*.html        회차 페이지 (단일 파일)
data/KG_00_registry.json    시리즈 지식 그래프 등록부
cover_manifest.json         표지 그림 현황 (16장 모두 반영, 2026-11-22)
assets/img/                 표지 WebP (1600·960) · src/ 원본 PNG
docs/
  COVER_PROMPTS_data_base_design.md   표지 16장 생성 지시문
  REVIEW_supoja_persona.md            수포자 기준(P1~P7)·페르소나 감사 보고서
build/
  build.py                  빌드 (python3 build/build.py)
  pages/index.py, w01~w15.py  회차별 원고
  lab.css, lab.js, kgx.js   공통 스타일·위젯·지식 색인
  minisql.js                SQL 실습실 엔진 (MariaDB 문법 일부를 흉내 냄)
  sprites/                  캐릭터 표정 (96px)
archive/database_01of04/    이전 판 (보관, 더 이상 고치지 않음)
```

## Build

```bash
python3 build/build.py
```

Sau khi sửa `build/pages/wNN.py` và chạy lại, `weeks/`, `index.html`, `data/`, `cover_manifest.json` sẽ được tạo lại.

## Về phòng thực hành SQL

Phòng thực hành không phải MariaDB thật mà là động cơ nhỏ mô phỏng các cú pháp cần cho môn học (CREATE·ALTER·DROP, ràng buộc, SELECT·JOIN·GROUP BY·truy vấn con, view, giao dịch).
Thông báo lỗi theo mã lỗi của MariaDB, nhưng không hỗ trợ chỉ mục (`CREATE INDEX`, `EXPLAIN`) và quyền thực tế (GRANT·REVOKE).
Trước bài tập và kỳ thi, hãy chạy thử thêm một lần trên MariaDB thật (cài đặt: hướng dẫn tuần 1).

## Kho lưu trữ trước đây

Kho này đã gộp [adminmrobo/database_01of04](https://github.com/adminmrobo/database_01of04) («Thiết kế cơ sở dữ liệu — phòng thí nghiệm ban đêm», tuần 1~4).
Tệp và lịch sử commit của bản cũ được lưu trong `archive/database_01of04/` và không còn được chỉnh sửa.

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# データベース設計研究室 — 第15回解説

江南大学「データベース設計」（2025年2学期）の講義を回ごとの**研究室解説ページ**にしたサイトです。
博士・助手のハル・ショウジョウバエ研究員・アバボットが回ごとに概念を4マスのはしごで解き、ショウジョウバエとアバボットの対決で判断基準を示します。
SQL実習はNotionの実習ページの例題を、**インストール不要のブラウザ内実習室（MariaDB風エンジン）**でそのまま実行できます。

- **著者** アン・サンソン（(株)M-Robo 代表）
- **教材** キム・ヨンヒ『データベース概論』（第3版）、ハンビット・アカデミー — 出版年は要確認
- **Notion講義ページ** https://mrobo2016.notion.site/2025-2-1ab17a4520ed81cd9040dbae826a48ad
- **ライセンス** CC BY-NC 4.0（非営利利用、出典表示）

## 言語

このシリーズは韓国語の原本と外国語版6つで見ることができます。

- 選び方：画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて来ると、ブラウザの言語が対応言語の場合、その言語版に移ります。翻訳版のアドレスで来た場合はそのまま開きます。
- アドレスの最後に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐに見る |
|---|---|---|
| 한국어 | `index.html` | [すぐに見る](https://adminmrobo.github.io/data_base_design/index.html) |
| English | `index.en.html` | [すぐに見る](https://adminmrobo.github.io/data_base_design/index.en.html) |
| 中文 | `index.zh.html` | [すぐに見る](https://adminmrobo.github.io/data_base_design/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐに見る](https://adminmrobo.github.io/data_base_design/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐに見る](https://adminmrobo.github.io/data_base_design/index.uz.html) |
| Русский | `index.ru.html` | [すぐに見る](https://adminmrobo.github.io/data_base_design/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐに見る](https://adminmrobo.github.io/data_base_design/index.vi.html) |
<!-- /i18n:langtable -->

## 表示

- トップ画面 — https://adminmrobo.github.io/data_base_design/（GitHub Pagesを有効にした後）
- ファイルをダウンロードした場合は `index.html` をブラウザで開けばOKです。各ページのCSS・JS・図は1つのファイルに入っています。

## 第15回

| 回 | ページ | 教科書 | 対決 |
|---|---|---|---|
| 1 | [科目の利用説明書](weeks/w01_course_guide.ja.html) | — | ショウジョウバエの勝ち |
| 2 | [データとデータベース](weeks/w02_data_and_database.ja.html) | 1章 | アバボットの勝ち |
| 3 | [DBMS](weeks/w03_dbms.ja.html) | 2章 | 条件付き |
| 4 | [データベースシステム](weeks/w04_database_system.ja.html) | 3章 | アバボット失格 |
| 5 | [データモデリング (E-R)](weeks/w05_er_modeling.ja.html) | 4章 | ショウジョウバエの勝ち |
| 6 | [関係データモデル](weeks/w06_relational_model.ja.html) | 5章 | 引き分け |
| 7 | [関係データ演算](weeks/w07_relational_operations.ja.html) | 6章 | ショウジョウバエの勝ち |
| 8 | [**中間REVIEW**](weeks/w08_midterm_review.ja.html) | 1〜6章 | アバボットの勝ち |
| 9 | [SQL① データ定義](weeks/w09_sql_ddl.ja.html) | 7章 | アバボットの勝ち |
| 10 | [SQL② データ操作](weeks/w10_sql_dml.ja.html) | 7章 | 引き分け |
| 11 | [データベース設計 5段階](weeks/w11_database_design_process.ja.html) | 8章 | ショウジョウバエの勝ち |
| 12 | [正規化](weeks/w12_normalization.ja.html) | 9章 | 条件付き |
| 13 | [トランザクション・回復・並行制御](weeks/w13_transaction_recovery_concurrency.ja.html) | 10章 | ショウジョウバエの勝ち |
| 14 | [データベース応用技術](weeks/w14_database_applications.ja.html) | — | アバボットの勝ち |
| 15 | [**期末REVIEW**](weeks/w15_final_review.ja.html) | 7〜10章 | 引き分け |

Notionの日程表の週番号（例：10週目 正規化）はこのサイトとは異なります。各回のNマスが該当するNotionページを指しています。

## 構成

```
index.html                  첫 화면 (15회차 목차, 도구 안내, 보관함)
weeks/w01~w15_*.html        회차 페이지 (단일 파일)
data/KG_00_registry.json    시리즈 지식 그래프 등록부
cover_manifest.json         표지 그림 현황 (16장 모두 반영, 2026-11-22)
assets/img/                 표지 WebP (1600·960) · src/ 원본 PNG
docs/
  COVER_PROMPTS_data_base_design.md   표지 16장 생성 지시문
  REVIEW_supoja_persona.md            수포자 기준(P1~P7)·페르소나 감사 보고서
build/
  build.py                  빌드 (python3 build/build.py)
  pages/index.py, w01~w15.py  회차별 원고
  lab.css, lab.js, kgx.js   공통 스타일·위젯·지식 색인
  minisql.js                SQL 실습실 엔진 (MariaDB 문법 일부를 흉내 냄)
  sprites/                  캐릭터 표정 (96px)
archive/database_01of04/    이전 판 (보관, 더 이상 고치지 않음)
```

## ビルド

```bash
python3 build/build.py
```

`build/pages/wNN.py` を直してから実行すると、`weeks/`・`index.html`・`data/`・`cover_manifest.json` が作り直されます。

## SQL実習室について

実習室は実際のMariaDBではなく、この講義に必要な文法（CREATE・ALTER・DROP、制約、SELECT・JOIN・GROUP BY・副問い合わせ、ビュー、トランザクション）を真似た小さなエンジンです。
エラーメッセージはMariaDBのエラー番号に従いますが、索引（`CREATE INDEX`・`EXPLAIN`）と実際の権限（GRANT・REVOKE）には対応していません。
課題・試験の前には、実際のMariaDBでもう一度実行してみてください（インストール：1週目の案内）。

## 以前のリポジトリ

このリポジトリは [adminmrobo/database_01of04](https://github.com/adminmrobo/database_01of04)（「データベース設計 — 夜間研究室」、1〜4週）を取り込みました。
以前の版のファイルとコミット履歴は `archive/database_01of04/` に保管しており、これ以上は修正しません。

---

<a id="en"></a>

# Database Design Lab — Session 15 Commentary

This site turns the lectures of Gangnam University's "Database Design" (Fall 2025) into a **lab commentary page** for each session.
Doctor, assistant Haru, the Fruit Fly Researcher, and AbaBot explain each concept over a four-step ladder, and a Fruit Fly vs. AbaBot showdown shows the criteria for judgment.
SQL exercises from the Notion practice pages run **directly in the in-browser SQL lab (a MariaDB-like engine)** with no installation.

- **Author** Ahn Sangsun (CEO, M-Robo Inc.)
- **Textbook** Kim Yeonhee, *Introduction to Database* (3rd ed.), Hanbit Academy — publication year needs checking
- **Notion lecture page** https://mrobo2016.notion.site/2025-2-1ab17a4520ed81cd9040dbae826a48ad
- **License** CC BY-NC 4.0 (non-commercial use, attribution required)

## Languages

This series is available in the Korean original and six translations.

- To choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to a Korean page, if your browser language is supported, the page moves to that language version. Opening a translated address keeps that version.
- Append `?lang=en` (for example) to the address to open that language directly.
- Language files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/data_base_design/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/data_base_design/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/data_base_design/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/data_base_design/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/data_base_design/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/data_base_design/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/data_base_design/index.vi.html) |
<!-- /i18n:langtable -->

## Viewing

- Home page — https://adminmrobo.github.io/data_base_design/index.en.html (after enabling GitHub Pages)
- If you downloaded the files, open `index.html` in a browser. Each page includes its CSS, JS, and figures in a single file.

## Week 15

| Session | Page | Textbook | Showdown |
|---|---|---|---|
| 1 | [Course user guide](weeks/w01_course_guide.en.html) | — | Fruit Fly wins |
| 2 | [Data and databases](weeks/w02_data_and_database.en.html) | Ch. 1 | AbaBot wins |
| 3 | [DBMS](weeks/w03_dbms.en.html) | Ch. 2 | Conditional |
| 4 | [Database systems](weeks/w04_database_system.en.html) | Ch. 3 | AbaBot disqualified |
| 5 | [Data modeling (E-R)](weeks/w05_er_modeling.en.html) | Ch. 4 | Fruit Fly wins |
| 6 | [Relational data model](weeks/w06_relational_model.en.html) | Ch. 5 | Draw |
| 7 | [Relational operations](weeks/w07_relational_operations.en.html) | Ch. 6 | Fruit Fly wins |
| 8 | [**Midterm REVIEW**](weeks/w08_midterm_review.en.html) | Ch. 1–6 | AbaBot wins |
| 9 | [SQL ① Data definition](weeks/w09_sql_ddl.en.html) | Chapter 7 | AbaBot wins |
| 10 | [SQL ② Data manipulation](weeks/w10_sql_dml.en.html) | Chapter 7 | Draw |
| 11 | [Five-step database design process](weeks/w11_database_design_process.en.html) | Chapter 8 | Fruit Fly wins |
| 12 | [Normalization](weeks/w12_normalization.en.html) | Chapter 9 | Conditional |
| 13 | [Transactions · recovery · concurrency control](weeks/w13_transaction_recovery_concurrency.en.html) | Chapter 10 | Fruit Fly wins |
| 14 | [Database application technologies](weeks/w14_database_applications.en.html) | — | AbaBot wins |
| 15 | [**Final REVIEW**](weeks/w15_final_review.en.html) | Ch. 7–10 | Draw |

Week numbers in the Notion schedule (for example, Week 10 normalization) do not match this site. The N box in each session links to the corresponding Notion page.

## Structure

```
index.html                  첫 화면 (15회차 목차, 도구 안내, 보관함)
weeks/w01~w15_*.html        회차 페이지 (단일 파일)
data/KG_00_registry.json    시리즈 지식 그래프 등록부
cover_manifest.json         표지 그림 현황 (16장 모두 반영, 2026-11-22)
assets/img/                 표지 WebP (1600·960) · src/ 원본 PNG
docs/
  COVER_PROMPTS_data_base_design.md   표지 16장 생성 지시문
  REVIEW_supoja_persona.md            수포자 기준(P1~P7)·페르소나 감사 보고서
build/
  build.py                  빌드 (python3 build/build.py)
  pages/index.py, w01~w15.py  회차별 원고
  lab.css, lab.js, kgx.js   공통 스타일·위젯·지식 색인
  minisql.js                SQL 실습실 엔진 (MariaDB 문법 일부를 흉내 냄)
  sprites/                  캐릭터 표정 (96px)
archive/database_01of04/    이전 판 (보관, 더 이상 고치지 않음)
```

## Build

```bash
python3 build/build.py
```

After editing `build/pages/wNN.py`, run the build to regenerate `weeks/`, `index.html`, `data/`, and `cover_manifest.json`.

## About the SQL lab

The lab is not a real MariaDB. It is a small engine that imitates the syntax needed for this course (CREATE·ALTER·DROP, constraints, SELECT·JOIN·GROUP BY·subqueries, views, transactions).
Error messages follow MariaDB's error numbers, but indexes (`CREATE INDEX`, `EXPLAIN`) and real privileges (GRANT·REVOKE) are not supported.
Before assignments or exams, run your queries once more on a real MariaDB (installation: see the Week 1 guide).

## Previous repository

This repository absorbed [adminmrobo/database_01of04](https://github.com/adminmrobo/database_01of04) ("Database Design — Night Lab", Weeks 1–4).
Files and commit history from the previous version are kept in `archive/database_01of04/` and are no longer edited.

---

<a id="zh"></a>

# 数据库设计研究室 — 第15次讲解

这是把江南大学《数据库设计》（2025 学年第 2 学期）课程按每次讲课做成**研究室讲解页面**的网站。
博士、助手 Haru、果蝇研究员、算盘宝每次用 4 格阶梯讲解概念，并通过果蝇与算盘宝的对决展示判断标准。
SQL 实践直接在浏览器内的**实验室（模拟 MariaDB 的引擎）**中运行 Notion 实践页面的示例，无需安装。

- **作者** 安相善（M-Robo 公司 CEO）
- **教材** 金妍熙，《数据库概论》（第 3 版），Hanbit Academy — 出版年份待核实
- **Notion 课程页面** https://mrobo2016.notion.site/2025-2-1ab17a4520ed81cd9040dbae826a48ad
- **许可** CC BY-NC 4.0（非商业使用，需署名）

## 语言

本系列有韩语原版和 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言受支持，会切换到该语言版本。通过翻译版网址进入则直接打开。
- 在网址末尾加上 `?lang=en` 等即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/data_base_design/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/data_base_design/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/data_base_design/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/data_base_design/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/data_base_design/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/data_base_design/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/data_base_design/index.vi.html) |
<!-- /i18n:langtable -->

## 查看

- 首页 — https://adminmrobo.github.io/data_base_design/（开启 GitHub Pages 后）
- 如果下载了文件，用浏览器打开 `index.html` 即可。每个页面的 CSS、JS 和图片都包含在同一文件中。

## 第15讲

| 次 | 页面 | 教材 | 对决 |
|---|---|---|---|
| 1 | [课程使用说明](weeks/w01_course_guide.zh.html) | — | 果蝇胜 |
| 2 | [数据与数据库](weeks/w02_data_and_database.zh.html) | 第1章 | 算盘宝胜 |
| 3 | [DBMS](weeks/w03_dbms.zh.html) | 第2章 | 有条件 |
| 4 | [数据库系统](weeks/w04_database_system.zh.html) | 第3章 | 算盘宝失格 |
| 5 | [数据建模 (E-R)](weeks/w05_er_modeling.zh.html) | 第4章 | 果蝇胜 |
| 6 | [关系数据模型](weeks/w06_relational_model.zh.html) | 第5章 | 平局 |
| 7 | [关系数据运算](weeks/w07_relational_operations.zh.html) | 第6章 | 果蝇胜 |
| 8 | [**期中 REVIEW**](weeks/w08_midterm_review.zh.html) | 第1~6章 | 算盘宝胜 |
| 9 | [SQL ① 数据定义](weeks/w09_sql_ddl.zh.html) | 第7章 | 算盘宝胜 |
| 10 | [SQL ② 数据操作](weeks/w10_sql_dml.zh.html) | 第7章 | 平局 |
| 11 | [数据库设计五阶段](weeks/w11_database_design_process.zh.html) | 第8章 | 果蝇胜 |
| 12 | [规范化](weeks/w12_normalization.zh.html) | 第9章 | 有条件 |
| 13 | [事务 · 恢复 · 并发控制](weeks/w13_transaction_recovery_concurrency.zh.html) | 第10章 | 果蝇胜 |
| 14 | [数据库应用技术](weeks/w14_database_applications.zh.html) | — | 算盘宝胜 |
| 15 | [**期末 REVIEW**](weeks/w15_final_review.zh.html) | 第7~10章 | 平局 |

Notion 日程表中的周次编号（例如第10周 规范化）与本网站不同。每次课的 N 方框指向对应的 Notion 页面。

## 结构

```
index.html                  첫 화면 (15회차 목차, 도구 안내, 보관함)
weeks/w01~w15_*.html        회차 페이지 (단일 파일)
data/KG_00_registry.json    시리즈 지식 그래프 등록부
cover_manifest.json         표지 그림 현황 (16장 모두 반영, 2026-11-22)
assets/img/                 표지 WebP (1600·960) · src/ 원본 PNG
docs/
  COVER_PROMPTS_data_base_design.md   표지 16장 생성 지시문
  REVIEW_supoja_persona.md            수포자 기준(P1~P7)·페르소나 감사 보고서
build/
  build.py                  빌드 (python3 build/build.py)
  pages/index.py, w01~w15.py  회차별 원고
  lab.css, lab.js, kgx.js   공통 스타일·위젯·지식 색인
  minisql.js                SQL 실습실 엔진 (MariaDB 문법 일부를 흉내 냄)
  sprites/                  캐릭터 표정 (96px)
archive/database_01of04/    이전 판 (보관, 더 이상 고치지 않음)
```

## 构建

```bash
python3 build/build.py
```

修改 `build/pages/wNN.py` 后运行，将重新生成 `weeks/`、`index.html`、`data/` 和 `cover_manifest.json`。

## 关于 SQL 实验室

实验室不是真正的 MariaDB，而是模拟本课程所需语法（CREATE·ALTER·DROP、约束条件、SELECT·JOIN·GROUP BY·子查询、视图、事务）的小型引擎。
错误信息遵循 MariaDB 的错误编号，但不支持索引（`CREATE INDEX`、`EXPLAIN`）和实际权限（GRANT·REVOKE）。
作业或考试前，请在真实的 MariaDB 中再运行一次（安装方法见第1周说明）。

## 之前的仓库

本仓库已合并 [adminmrobo/database_01of04](https://github.com/adminmrobo/database_01of04)（「数据库设计 — 夜间研究室」，第1~4周）。
旧版本的文件与提交记录保存在 `archive/database_01of04/` 中，不再修改。

---

<a id="ja"></a>

# データベース設計研究室 — 第15回解説

江南大学「データベース設計」（2025年2学期）の講義を回ごとの**研究室解説ページ**にしたサイトです。
博士・助手のハル・ショウジョウバエ研究員・アバボットが回ごとに概念を4マスのはしごで解き、ショウジョウバエとアバボットの対決で判断基準を示します。
SQL実習はNotionの実習ページの例題を、**インストール不要のブラウザ内実習室（MariaDB風エンジン）**でそのまま実行できます。

- **著者** アン・サンソン（(株)M-Robo 代表）
- **教材** キム・ヨンヒ『データベース概論』（第3版）、ハンビット・アカデミー — 出版年は要確認
- **Notion講義ページ** https://mrobo2016.notion.site/2025-2-1ab17a4520ed81cd9040dbae826a48ad
- **ライセンス** CC BY-NC 4.0（非営利利用、出典表示）

## 言語

このシリーズは韓国語の原本と外国語版6つで見ることができます。

- 選び方：画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて来ると、ブラウザの言語が対応言語の場合、その言語版に移ります。翻訳版のアドレスで来た場合はそのまま開きます。
- アドレスの最後に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐに見る |
|---|---|---|
| 한국어 | `index.html` | [すぐに見る](https://adminmrobo.github.io/data_base_design/index.html) |
| English | `index.en.html` | [すぐに見る](https://adminmrobo.github.io/data_base_design/index.en.html) |
| 中文 | `index.zh.html` | [すぐに見る](https://adminmrobo.github.io/data_base_design/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐに見る](https://adminmrobo.github.io/data_base_design/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐに見る](https://adminmrobo.github.io/data_base_design/index.uz.html) |
| Русский | `index.ru.html` | [すぐに見る](https://adminmrobo.github.io/data_base_design/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐに見る](https://adminmrobo.github.io/data_base_design/index.vi.html) |
<!-- /i18n:langtable -->

## 表示

- トップ画面 — https://adminmrobo.github.io/data_base_design/（GitHub Pagesを有効にした後）
- ファイルをダウンロードした場合は `index.html` をブラウザで開けばOKです。各ページのCSS・JS・図は1つのファイルに入っています。

## 第15回

| 回 | ページ | 教科書 | 対決 |
|---|---|---|---|
| 1 | [科目の利用説明書](weeks/w01_course_guide.ja.html) | — | ショウジョウバエの勝ち |
| 2 | [データとデータベース](weeks/w02_data_and_database.ja.html) | 1章 | アバボットの勝ち |
| 3 | [DBMS](weeks/w03_dbms.ja.html) | 2章 | 条件付き |
| 4 | [データベースシステム](weeks/w04_database_system.ja.html) | 3章 | アバボット失格 |
| 5 | [データモデリング (E-R)](weeks/w05_er_modeling.ja.html) | 4章 | ショウジョウバエの勝ち |
| 6 | [関係データモデル](weeks/w06_relational_model.ja.html) | 5章 | 引き分け |
| 7 | [関係データ演算](weeks/w07_relational_operations.ja.html) | 6章 | ショウジョウバエの勝ち |
| 8 | [**中間REVIEW**](weeks/w08_midterm_review.ja.html) | 1〜6章 | アバボットの勝ち |
| 9 | [SQL① データ定義](weeks/w09_sql_ddl.ja.html) | 7章 | アバボットの勝ち |
| 10 | [SQL② データ操作](weeks/w10_sql_dml.ja.html) | 7章 | 引き分け |
| 11 | [データベース設計 5段階](weeks/w11_database_design_process.ja.html) | 8章 | ショウジョウバエの勝ち |
| 12 | [正規化](weeks/w12_normalization.ja.html) | 9章 | 条件付き |
| 13 | [トランザクション・回復・並行制御](weeks/w13_transaction_recovery_concurrency.ja.html) | 10章 | ショウジョウバエの勝ち |
| 14 | [データベース応用技術](weeks/w14_database_applications.ja.html) | — | アバボットの勝ち |
| 15 | [**期末REVIEW**](weeks/w15_final_review.ja.html) | 7〜10章 | 引き分け |

Notionの日程表の週番号（例：10週目 正規化）はこのサイトとは異なります。各回のNマスが該当するNotionページを指しています。

## 構成

```
index.html                  첫 화면 (15회차 목차, 도구 안내, 보관함)
weeks/w01~w15_*.html        회차 페이지 (단일 파일)
data/KG_00_registry.json    시리즈 지식 그래프 등록부
cover_manifest.json         표지 그림 현황 (16장 모두 반영, 2026-11-22)
assets/img/                 표지 WebP (1600·960) · src/ 원본 PNG
docs/
  COVER_PROMPTS_data_base_design.md   표지 16장 생성 지시문
  REVIEW_supoja_persona.md            수포자 기준(P1~P7)·페르소나 감사 보고서
build/
  build.py                  빌드 (python3 build/build.py)
  pages/index.py, w01~w15.py  회차별 원고
  lab.css, lab.js, kgx.js   공통 스타일·위젯·지식 색인
  minisql.js                SQL 실습실 엔진 (MariaDB 문법 일부를 흉내 냄)
  sprites/                  캐릭터 표정 (96px)
archive/database_01of04/    이전 판 (보관, 더 이상 고치지 않음)
```

## ビルド

```bash
python3 build/build.py
```

`build/pages/wNN.py` を直してから実行すると、`weeks/`・`index.html`・`data/`・`cover_manifest.json` が作り直されます。

## SQL実習室について

実習室は実際のMariaDBではなく、この講義に必要な文法（CREATE・ALTER・DROP、制約、SELECT・JOIN・GROUP BY・副問い合わせ、ビュー、トランザクション）を真似た小さなエンジンです。
エラーメッセージはMariaDBのエラー番号に従いますが、索引（`CREATE INDEX`・`EXPLAIN`）と実際の権限（GRANT・REVOKE）には対応していません。
課題・試験の前には、実際のMariaDBでもう一度実行してみてください（インストール：1週目の案内）。

## 以前のリポジトリ

このリポジトリは [adminmrobo/database_01of04](https://github.com/adminmrobo/database_01of04)（「データベース設計 — 夜間研究室」、1〜4週）を取り込みました。
以前の版のファイルとコミット履歴は `archive/database_01of04/` に保管しており、これ以上は修正しません。

---

<a id="uz"></a>

# Ma'lumotlar bazasi loyihalash laboratoriyasi — 15-dars sharhi

Kangnam universiteti «Ma'lumotlar bazasini loyihalash» (2025-yil 2-semestr) kursi har bir dars uchun **laboratoriya sharhi sahifasi** sifatida tayyorlangan sayt.
Doktor, yordamchi Haru, Meva pashshasi tadqiqotchisi va AbaBot har darsda tushunchani 4 pog'onali zinapoyada yechadi va Fruit fly bilan AbaBot bellashuvi orqali mezonni ko'rsatadi.
SQL mashqlari Notion mashq sahifasidagi misollarni **o'rnatishsiz brauzerdagi mashq xonasida (MariaDB'ga o'xshash mexanizm)** bevosita ishga tushiradi.

- **Muallif** Ahn Sangsun (M-Robo kompaniyasi rahbari)
- **Darslik** Kim Yonhi, «Ma'lumotlar bazasi asoslari» (3-nashr), Hanbit Academy — nashr yili tekshirilishi kerak
- **Notion kurs sahifasi** https://mrobo2016.notion.site/2025-2-1ab17a4520ed81cd9040dbae826a48ad
- **Litsenziya** CC BY-NC 4.0 (tijoriy bo'lmagan foydalanish, manbani ko'rsatish)

## Tillar

Bu seriya koreyscha asl nusxa va 6 ta chet tilidagi nusxa bilan o'qilishi mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro'yxatidan yoki o'ng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreyscha sahifaga birinchi kirganingizda, brauzer tili qo'llab-quvvatlanadigan bo'lsa, o'sha tildagi nusxaga o'tadi. Tarjima manzili orqali kirsangiz, o'sha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shsangiz, o'sha tilda to'g'ridan-to'g'ri ochiladi.
- Tilli nusxa fayli `nom.til_kodi.html` ko'rinishida bo'ladi.

<!-- i18n:langtable -->
| Tillar | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/data_base_design/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/data_base_design/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/data_base_design/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/data_base_design/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/data_base_design/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/data_base_design/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/data_base_design/index.vi.html) |
<!-- /i18n:langtable -->

## Ko'rish

- Bosh sahifa — https://adminmrobo.github.io/data_base_design/index.uz.html (GitHub Pages yoqilgandan keyin)
- Fayllarni yuklab olgan bo'lsangiz, `index.html` faylini brauzerda oching. Har bir sahifada CSS, JS va rasmlar bitta faylga joylashgan.

## 15-dars

| Dars | Sahifa | Darslik | Bellashuv |
|---|---|---|---|
| 1 | [Kurs qo'llanmasi](weeks/w01_course_guide.uz.html) | — | Fruit fly g'olib |
| 2 | [Ma'lumotlar va ma'lumotlar bazasi](weeks/w02_data_and_database.uz.html) | 1-bob | AbaBot g'olib |
| 3 | [DBMS](weeks/w03_dbms.uz.html) | 2-bob | Shartli |
| 4 | [Ma'lumotlar bazasi tizimi](weeks/w04_database_system.uz.html) | 3-bob | AbaBot diskvalifikatsiya |
| 5 | [Ma'lumotlar modellashtirish (E-R)](weeks/w05_er_modeling.uz.html) | 4-bob | Fruit fly g'olib |
| 6 | [Munosabatli ma'lumotlar modeli](weeks/w06_relational_model.uz.html) | 5-bob | Durrang |
| 7 | [Munosabatli ma'lumotlar amallari](weeks/w07_relational_operations.uz.html) | 6-bob | Fruit fly g'olib |
| 8 | [**Oraliq TAKRORI**](weeks/w08_midterm_review.uz.html) | 1–6-boblar | AbaBot g'olib |
| 9 | [SQL ① Ma'lumotlarni aniqlash](weeks/w09_sql_ddl.uz.html) | 7-bob | AbaBot g'olib |
| 10 | [SQL ② Ma'lumotlar bilan ishlash](weeks/w10_sql_dml.uz.html) | 7-bob | Durrang |
| 11 | [Ma'lumotlar bazasini loyihalash 5 bosqich](weeks/w11_database_design_process.uz.html) | 8-bob | Fruit fly g'olib |
| 12 | [Normallashtirish](weeks/w12_normalization.uz.html) | 9-bob | Shartli |
| 13 | [Tranzaksiya · tiklash · parallel boshqarish](weeks/w13_transaction_recovery_concurrency.uz.html) | 10-bob | Fruit fly g'olib |
| 14 | [Ma'lumotlar bazasi ilovalari texnologiyalari](weeks/w14_database_applications.uz.html) | — | AbaBot g'olib |
| 15 | [**Yakuniy TAKRORI**](weeks/w15_final_review.uz.html) | 7–10-boblar | Durrang |

Notion jadvalidagi hafta raqamlari (masalan, 10-hafta normallashtirish) bu saytdan farq qiladi. Har bir dars N katagi tegishli Notion sahifasiga olib boradi.

## Tuzilma

```
index.html                  첫 화면 (15회차 목차, 도구 안내, 보관함)
weeks/w01~w15_*.html        회차 페이지 (단일 파일)
data/KG_00_registry.json    시리즈 지식 그래프 등록부
cover_manifest.json         표지 그림 현황 (16장 모두 반영, 2026-11-22)
assets/img/                 표지 WebP (1600·960) · src/ 원본 PNG
docs/
  COVER_PROMPTS_data_base_design.md   표지 16장 생성 지시문
  REVIEW_supoja_persona.md            수포자 기준(P1~P7)·페르소나 감사 보고서
build/
  build.py                  빌드 (python3 build/build.py)
  pages/index.py, w01~w15.py  회차별 원고
  lab.css, lab.js, kgx.js   공통 스타일·위젯·지식 색인
  minisql.js                SQL 실습실 엔진 (MariaDB 문법 일부를 흉내 냄)
  sprites/                  캐릭터 표정 (96px)
archive/database_01of04/    이전 판 (보관, 더 이상 고치지 않음)
```

## Yig'ish

```bash
python3 build/build.py
```

`build/pages/wNN.py` faylini o'zgartirib ishga tushirsangiz, `weeks/`, `index.html`, `data/` va `cover_manifest.json` qayta yaratiladi.

## SQL mashq xonasi haqida

Mashq xonasi haqiqiy MariaDB emas, balki bu kurs uchun kerakli sintaksisni (CREATE·ALTER·DROP, cheklovlar, SELECT·JOIN·GROUP BY·ichki so'rov, ko'rinish, tranzaksiya) taqlid qiluvchi kichik mexanizm.
Xato xabarlari MariaDB xato raqamlariga mos, lekin indekslar (`CREATE INDEX`, `EXPLAIN`) va haqiqiy huquqlar (GRANT·REVOKE) qo'llab-quvvatlanmaydi.
Vazifa va imtihondan oldin haqiqiy MariaDB'da bir marta ham sinab ko'ring (o'rnatish: 1-hafta yo'riqnomasi).

## Oldingi repozitoriy

Bu repozitoriy [adminmrobo/database_01of04](https://github.com/adminmrobo/database_01of04) («Ma'lumotlar bazasini loyihalash — kechki laboratoriya», 1–4-haftalar) ni o'z ichiga oldi.
Oldingi nusxaning fayllari va commit tarixi `archive/database_01of04/` da saqlanadi va endi o'zgartirilmaydi.

---

<a id="ru"></a>

# Лаборатория проектирования баз данных — разбор 15-го занятия

Сайт с разбором занятий курса «Проектирование баз данных» (Ганнамский университет, осень 2025) в виде **страниц лаборатории** по каждому занятию.
Доктор, ассистентка Хару, Исследователь-дрозофила и АбаБот на каждом занятии разбирают понятие по четырёхклеточной лестнице и показывают критерии через поединок дрозофилы и АбаБота.
Практика SQL: примеры из страниц занятий Notion запускаются **прямо в браузере, в учебной среде (имитация MariaDB)**, без установки.

- **Автор** Ан Сансун (генеральный директор M-Robo)
- **Учебник** Ким Ёнхи, «Введение в базы данных» (3-е изд.), Hanbit Academy — год издания требует проверки
- **Страница курса в Notion** https://mrobo2016.notion.site/2025-2-1ab17a4520ed81cd9040dbae826a48ad
- **Лицензия** CC BY-NC 4.0 (некоммерческое использование, с указанием авторства)

## Языки

Эта серия доступна на корейском оригинале и на 6 иностранных языках.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбор запоминается в браузере.
- Автоматический переход: при первом входе на корейскую страницу, если язык браузера поддерживается, страница откроется в этом языке. Если вы открыли адрес перевода, он откроется как есть.
- Можно дописать к адресу, например `?lang=en`, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Языки | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/data_base_design/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/data_base_design/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/data_base_design/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/data_base_design/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/data_base_design/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/data_base_design/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/data_base_design/index.vi.html) |
<!-- /i18n:langtable -->

## Открыть

- Главная страница — https://adminmrobo.github.io/data_base_design/index.ru.html (после включения GitHub Pages)
- Если вы скачали файлы, откройте `index.html` в браузере. CSS, JS и изображения каждой страницы находятся в одном файле.

## 15 занятий

| Занятие | Страница | Учебник | Поединок |
|---|---|---|---|
| 1 | [Руководство по курсу](weeks/w01_course_guide.ru.html) | — | Победила дрозофила |
| 2 | [Данные и базы данных](weeks/w02_data_and_database.ru.html) | Глава 1 | Победил АбаБот |
| 3 | [DBMS](weeks/w03_dbms.ru.html) | Глава 2 | С условием |
| 4 | [Система баз данных](weeks/w04_database_system.ru.html) | Глава 3 | АбаБот дисквалифицирован |
| 5 | [Моделирование данных (E-R)](weeks/w05_er_modeling.ru.html) | Глава 4 | Победила дрозофила |
| 6 | [Реляционная модель данных](weeks/w06_relational_model.ru.html) | Глава 5 | Ничья |
| 7 | [Реляционные операции](weeks/w07_relational_operations.ru.html) | Глава 6 | Победила дрозофила |
| 8 | [**ПОВТОРЕНИЕ к середине семестра**](weeks/w08_midterm_review.ru.html) | Главы 1–6 | Победил АбаБот |
| 9 | [SQL ① Определение данных](weeks/w09_sql_ddl.ru.html) | Глава 7 | Победил АбаБот |
| 10 | [SQL ② Манипулирование данными](weeks/w10_sql_dml.ru.html) | Глава 7 | Ничья |
| 11 | [Пять этапов проектирования БД](weeks/w11_database_design_process.ru.html) | Глава 8 | Победила дрозофила |
| 12 | [Нормализация](weeks/w12_normalization.ru.html) | Глава 9 | С условием |
| 13 | [Транзакции · восстановление · управление конкурентным доступом](weeks/w13_transaction_recovery_concurrency.ru.html) | Глава 10 | Победила дрозофила |
| 14 | [Прикладные технологии баз данных](weeks/w14_database_applications.ru.html) | — | Победил АбаБот |
| 15 | [**ПОВТОРЕНИЕ к экзамену**](weeks/w15_final_review.ru.html) | Главы 7–10 | Ничья |

Номера недель в расписании Notion (например, «10-я неделя — нормализация») не совпадают с этим сайтом. Блок N в каждом занятии ведёт на соответствующую страницу Notion.

## Структура

```
index.html                  첫 화면 (15회차 목차, 도구 안내, 보관함)
weeks/w01~w15_*.html        회차 페이지 (단일 파일)
data/KG_00_registry.json    시리즈 지식 그래프 등록부
cover_manifest.json         표지 그림 현황 (16장 모두 반영, 2026-11-22)
assets/img/                 표지 WebP (1600·960) · src/ 원본 PNG
docs/
  COVER_PROMPTS_data_base_design.md   표지 16장 생성 지시문
  REVIEW_supoja_persona.md            수포자 기준(P1~P7)·페르소나 감사 보고서
build/
  build.py                  빌드 (python3 build/build.py)
  pages/index.py, w01~w15.py  회차별 원고
  lab.css, lab.js, kgx.js   공통 스타일·위젯·지식 색인
  minisql.js                SQL 실습실 엔진 (MariaDB 문법 일부를 흉내 냄)
  sprites/                  캐릭터 표정 (96px)
archive/database_01of04/    이전 판 (보관, 더 이상 고치지 않음)
```

## Сборка

```bash
python3 build/build.py
```

После изменения `build/pages/wNN.py` запустите сборку: пересоздадутся `weeks/`, `index.html`, `data/` и `cover_manifest.json`.

## О среде SQL

Среда — не настоящий MariaDB, а небольшой движок, имитирующий синтаксис курса (CREATE·ALTER·DROP, ограничения, SELECT·JOIN·GROUP BY·подзапросы, представления, транзакции).
Сообщения об ошибках следуют номерам ошибок MariaDB, но индексы (`CREATE INDEX`, `EXPLAIN`) и реальные права доступа (GRANT·REVOKE) не поддерживаются.
Перед заданиями и экзаменом проверьте запросы ещё раз в настоящем MariaDB (установка — инструкция 1-й недели).

## Предыдущий репозиторий

Этот репозиторий объединил [adminmrobo/database_01of04](https://github.com/adminmrobo/database_01of04) («Лаборатория проектирования баз данных — вечерний класс», занятия 1–4).
Файлы и история коммитов прежней версии хранятся в `archive/database_01of04/` и больше не редактируются.

---

<a id="vi"></a>

# Phòng thí nghiệm Thiết kế Cơ sở dữ liệu — Giải thích buổi 15

Trang web biến bài giảng «Thiết kế cơ sở dữ liệu» (Đại học Gangnam, học kỳ 2 năm 2025) thành **trang giải thích phòng thí nghiệm** theo từng buổi.
Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm và AbaBot giải khái niệm qua thang 4 bậc trong mỗi buổi, và qua trận đối đầu Ruồi giấm với AbaBot cho thấy tiêu chí đánh giá.
Bài thực hành SQL chạy ngay trên **phòng thực hành trong trình duyệt (động cơ mô phỏng MariaDB)** với ví dụ trong trang Notion, không cần cài đặt.

- **Tác giả** Ahn Sangsun (Giám đốc điều hành M-Robo)
- **Giáo trình** Kim Yeonhui, 『Nhập môn cơ sở dữ liệu』 (ấn bản 3), Hanbit Academy — cần kiểm tra năm xuất bản
- **Trang bài giảng Notion** https://mrobo2016.notion.site/2025-2-1ab17a4520ed81cd9040dbae826a48ad
- **Giấy phép** CC BY-NC 4.0 (không dùng vì mục đích thương mại, ghi nguồn)

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 ngôn ngữ ở menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào trực tiếp địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Mở ngay |
|---|---|---|
| 한국어 | `index.html` | [Mở ngay](https://adminmrobo.github.io/data_base_design/index.html) |
| English | `index.en.html` | [Mở ngay](https://adminmrobo.github.io/data_base_design/index.en.html) |
| 中文 | `index.zh.html` | [Mở ngay](https://adminmrobo.github.io/data_base_design/index.zh.html) |
| 日本語 | `index.ja.html` | [Mở ngay](https://adminmrobo.github.io/data_base_design/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Mở ngay](https://adminmrobo.github.io/data_base_design/index.uz.html) |
| Русский | `index.ru.html` | [Mở ngay](https://adminmrobo.github.io/data_base_design/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Mở ngay](https://adminmrobo.github.io/data_base_design/index.vi.html) |
<!-- /i18n:langtable -->

## Xem

- Trang đầu — https://adminmrobo.github.io/data_base_design/index.vi.html (sau khi bật GitHub Pages)
- Nếu tải tệp về, chỉ cần mở `index.html` bằng trình duyệt. Mỗi trang đã gộp CSS·JS·hình ảnh vào một tệp.

## Buổi 15

| Buổi | Trang | Giáo trình | Đối đầu |
|---|---|---|---|
| 1 | [Hướng dẫn sử dụng môn học](weeks/w01_course_guide.vi.html) | — | Ruồi giấm thắng |
| 2 | [Dữ liệu và cơ sở dữ liệu](weeks/w02_data_and_database.vi.html) | Chương 1 | AbaBot thắng |
| 3 | [DBMS](weeks/w03_dbms.vi.html) | Chương 2 | Có điều kiện |
| 4 | [Hệ thống cơ sở dữ liệu](weeks/w04_database_system.vi.html) | Chương 3 | AbaBot bị loại |
| 5 | [Mô hình hóa dữ liệu (E-R)](weeks/w05_er_modeling.vi.html) | Chương 4 | Ruồi giấm thắng |
| 6 | [Mô hình dữ liệu quan hệ](weeks/w06_relational_model.vi.html) | Chương 5 | Hòa |
| 7 | [Phép toán dữ liệu quan hệ](weeks/w07_relational_operations.vi.html) | Chương 6 | Ruồi giấm thắng |
| 8 | [**ÔN GIỮA KỲ**](weeks/w08_midterm_review.vi.html) | Chương 1~6 | AbaBot thắng |
| 9 | [SQL ① Định nghĩa dữ liệu](weeks/w09_sql_ddl.vi.html) | Chương 7 | AbaBot thắng |
| 10 | [SQL ② Thao tác dữ liệu](weeks/w10_sql_dml.vi.html) | Chương 7 | Hòa |
| 11 | [5 bước thiết kế cơ sở dữ liệu](weeks/w11_database_design_process.vi.html) | Chương 8 | Ruồi giấm thắng |
| 12 | [Chuẩn hóa](weeks/w12_normalization.vi.html) | Chương 9 | Có điều kiện |
| 13 | [Giao dịch · phục hồi · kiểm soát đồng thời](weeks/w13_transaction_recovery_concurrency.vi.html) | Chương 10 | Ruồi giấm thắng |
| 14 | [Kỹ thuật ứng dụng cơ sở dữ liệu](weeks/w14_database_applications.vi.html) | — | AbaBot thắng |
| 15 | [**ÔN CUỐI KỲ**](weeks/w15_final_review.vi.html) | Chương 7~10 | Hòa |

Số tuần trong lịch Notion (ví dụ tuần 10 chuẩn hóa) không khớp với trang này. Ô N của mỗi buổi trỏ đến trang Notion tương ứng.

## Cấu trúc

```
index.html                  첫 화면 (15회차 목차, 도구 안내, 보관함)
weeks/w01~w15_*.html        회차 페이지 (단일 파일)
data/KG_00_registry.json    시리즈 지식 그래프 등록부
cover_manifest.json         표지 그림 현황 (16장 모두 반영, 2026-11-22)
assets/img/                 표지 WebP (1600·960) · src/ 원본 PNG
docs/
  COVER_PROMPTS_data_base_design.md   표지 16장 생성 지시문
  REVIEW_supoja_persona.md            수포자 기준(P1~P7)·페르소나 감사 보고서
build/
  build.py                  빌드 (python3 build/build.py)
  pages/index.py, w01~w15.py  회차별 원고
  lab.css, lab.js, kgx.js   공통 스타일·위젯·지식 색인
  minisql.js                SQL 실습실 엔진 (MariaDB 문법 일부를 흉내 냄)
  sprites/                  캐릭터 표정 (96px)
archive/database_01of04/    이전 판 (보관, 더 이상 고치지 않음)
```

## Build

```bash
python3 build/build.py
```

Sau khi sửa `build/pages/wNN.py` và chạy lại, `weeks/`, `index.html`, `data/`, `cover_manifest.json` sẽ được tạo lại.

## Về phòng thực hành SQL

Phòng thực hành không phải MariaDB thật mà là động cơ nhỏ mô phỏng các cú pháp cần cho môn học (CREATE·ALTER·DROP, ràng buộc, SELECT·JOIN·GROUP BY·truy vấn con, view, giao dịch).
Thông báo lỗi theo mã lỗi của MariaDB, nhưng không hỗ trợ chỉ mục (`CREATE INDEX`, `EXPLAIN`) và quyền thực tế (GRANT·REVOKE).
Trước bài tập và kỳ thi, hãy chạy thử thêm một lần trên MariaDB thật (cài đặt: hướng dẫn tuần 1).

## Kho lưu trữ trước đây

Kho này đã gộp [adminmrobo/database_01of04](https://github.com/adminmrobo/database_01of04) («Thiết kế cơ sở dữ liệu — phòng thí nghiệm ban đêm», tuần 1~4).
Tệp và lịch sử commit của bản cũ được lưu trong `archive/database_01of04/` và không còn được chỉnh sửa.

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Ma'lumotlar bazasi loyihalash laboratoriyasi — 15-dars sharhi

Kangnam universiteti «Ma'lumotlar bazasini loyihalash» (2025-yil 2-semestr) kursi har bir dars uchun **laboratoriya sharhi sahifasi** sifatida tayyorlangan sayt.
Doktor, yordamchi Haru, Meva pashshasi tadqiqotchisi va AbaBot har darsda tushunchani 4 pog'onali zinapoyada yechadi va Fruit fly bilan AbaBot bellashuvi orqali mezonni ko'rsatadi.
SQL mashqlari Notion mashq sahifasidagi misollarni **o'rnatishsiz brauzerdagi mashq xonasida (MariaDB'ga o'xshash mexanizm)** bevosita ishga tushiradi.

- **Muallif** Ahn Sangsun (M-Robo kompaniyasi rahbari)
- **Darslik** Kim Yonhi, «Ma'lumotlar bazasi asoslari» (3-nashr), Hanbit Academy — nashr yili tekshirilishi kerak
- **Notion kurs sahifasi** https://mrobo2016.notion.site/2025-2-1ab17a4520ed81cd9040dbae826a48ad
- **Litsenziya** CC BY-NC 4.0 (tijoriy bo'lmagan foydalanish, manbani ko'rsatish)

## Tillar

Bu seriya koreyscha asl nusxa va 6 ta chet tilidagi nusxa bilan o'qilishi mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro'yxatidan yoki o'ng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreyscha sahifaga birinchi kirganingizda, brauzer tili qo'llab-quvvatlanadigan bo'lsa, o'sha tildagi nusxaga o'tadi. Tarjima manzili orqali kirsangiz, o'sha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shsangiz, o'sha tilda to'g'ridan-to'g'ri ochiladi.
- Tilli nusxa fayli `nom.til_kodi.html` ko'rinishida bo'ladi.

<!-- i18n:langtable -->
| Tillar | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/data_base_design/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/data_base_design/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/data_base_design/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/data_base_design/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/data_base_design/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/data_base_design/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/data_base_design/index.vi.html) |
<!-- /i18n:langtable -->

## Ko'rish

- Bosh sahifa — https://adminmrobo.github.io/data_base_design/index.uz.html (GitHub Pages yoqilgandan keyin)
- Fayllarni yuklab olgan bo'lsangiz, `index.html` faylini brauzerda oching. Har bir sahifada CSS, JS va rasmlar bitta faylga joylashgan.

## 15-dars

| Dars | Sahifa | Darslik | Bellashuv |
|---|---|---|---|
| 1 | [Kurs qo'llanmasi](weeks/w01_course_guide.uz.html) | — | Fruit fly g'olib |
| 2 | [Ma'lumotlar va ma'lumotlar bazasi](weeks/w02_data_and_database.uz.html) | 1-bob | AbaBot g'olib |
| 3 | [DBMS](weeks/w03_dbms.uz.html) | 2-bob | Shartli |
| 4 | [Ma'lumotlar bazasi tizimi](weeks/w04_database_system.uz.html) | 3-bob | AbaBot diskvalifikatsiya |
| 5 | [Ma'lumotlar modellashtirish (E-R)](weeks/w05_er_modeling.uz.html) | 4-bob | Fruit fly g'olib |
| 6 | [Munosabatli ma'lumotlar modeli](weeks/w06_relational_model.uz.html) | 5-bob | Durrang |
| 7 | [Munosabatli ma'lumotlar amallari](weeks/w07_relational_operations.uz.html) | 6-bob | Fruit fly g'olib |
| 8 | [**Oraliq TAKRORI**](weeks/w08_midterm_review.uz.html) | 1–6-boblar | AbaBot g'olib |
| 9 | [SQL ① Ma'lumotlarni aniqlash](weeks/w09_sql_ddl.uz.html) | 7-bob | AbaBot g'olib |
| 10 | [SQL ② Ma'lumotlar bilan ishlash](weeks/w10_sql_dml.uz.html) | 7-bob | Durrang |
| 11 | [Ma'lumotlar bazasini loyihalash 5 bosqich](weeks/w11_database_design_process.uz.html) | 8-bob | Fruit fly g'olib |
| 12 | [Normallashtirish](weeks/w12_normalization.uz.html) | 9-bob | Shartli |
| 13 | [Tranzaksiya · tiklash · parallel boshqarish](weeks/w13_transaction_recovery_concurrency.uz.html) | 10-bob | Fruit fly g'olib |
| 14 | [Ma'lumotlar bazasi ilovalari texnologiyalari](weeks/w14_database_applications.uz.html) | — | AbaBot g'olib |
| 15 | [**Yakuniy TAKRORI**](weeks/w15_final_review.uz.html) | 7–10-boblar | Durrang |

Notion jadvalidagi hafta raqamlari (masalan, 10-hafta normallashtirish) bu saytdan farq qiladi. Har bir dars N katagi tegishli Notion sahifasiga olib boradi.

## Tuzilma

```
index.html                  첫 화면 (15회차 목차, 도구 안내, 보관함)
weeks/w01~w15_*.html        회차 페이지 (단일 파일)
data/KG_00_registry.json    시리즈 지식 그래프 등록부
cover_manifest.json         표지 그림 현황 (16장 모두 반영, 2026-11-22)
assets/img/                 표지 WebP (1600·960) · src/ 원본 PNG
docs/
  COVER_PROMPTS_data_base_design.md   표지 16장 생성 지시문
  REVIEW_supoja_persona.md            수포자 기준(P1~P7)·페르소나 감사 보고서
build/
  build.py                  빌드 (python3 build/build.py)
  pages/index.py, w01~w15.py  회차별 원고
  lab.css, lab.js, kgx.js   공통 스타일·위젯·지식 색인
  minisql.js                SQL 실습실 엔진 (MariaDB 문법 일부를 흉내 냄)
  sprites/                  캐릭터 표정 (96px)
archive/database_01of04/    이전 판 (보관, 더 이상 고치지 않음)
```

## Yig'ish

```bash
python3 build/build.py
```

`build/pages/wNN.py` faylini o'zgartirib ishga tushirsangiz, `weeks/`, `index.html`, `data/` va `cover_manifest.json` qayta yaratiladi.

## SQL mashq xonasi haqida

Mashq xonasi haqiqiy MariaDB emas, balki bu kurs uchun kerakli sintaksisni (CREATE·ALTER·DROP, cheklovlar, SELECT·JOIN·GROUP BY·ichki so'rov, ko'rinish, tranzaksiya) taqlid qiluvchi kichik mexanizm.
Xato xabarlari MariaDB xato raqamlariga mos, lekin indekslar (`CREATE INDEX`, `EXPLAIN`) va haqiqiy huquqlar (GRANT·REVOKE) qo'llab-quvvatlanmaydi.
Vazifa va imtihondan oldin haqiqiy MariaDB'da bir marta ham sinab ko'ring (o'rnatish: 1-hafta yo'riqnomasi).

## Oldingi repozitoriy

Bu repozitoriy [adminmrobo/database_01of04](https://github.com/adminmrobo/database_01of04) («Ma'lumotlar bazasini loyihalash — kechki laboratoriya», 1–4-haftalar) ni o'z ichiga oldi.
Oldingi nusxaning fayllari va commit tarixi `archive/database_01of04/` da saqlanadi va endi o'zgartirilmaydi.

---

<a id="en"></a>

# Database Design Lab — Session 15 Commentary

This site turns the lectures of Gangnam University's "Database Design" (Fall 2025) into a **lab commentary page** for each session.
Doctor, assistant Haru, the Fruit Fly Researcher, and AbaBot explain each concept over a four-step ladder, and a Fruit Fly vs. AbaBot showdown shows the criteria for judgment.
SQL exercises from the Notion practice pages run **directly in the in-browser SQL lab (a MariaDB-like engine)** with no installation.

- **Author** Ahn Sangsun (CEO, M-Robo Inc.)
- **Textbook** Kim Yeonhee, *Introduction to Database* (3rd ed.), Hanbit Academy — publication year needs checking
- **Notion lecture page** https://mrobo2016.notion.site/2025-2-1ab17a4520ed81cd9040dbae826a48ad
- **License** CC BY-NC 4.0 (non-commercial use, attribution required)

## Languages

This series is available in the Korean original and six translations.

- To choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to a Korean page, if your browser language is supported, the page moves to that language version. Opening a translated address keeps that version.
- Append `?lang=en` (for example) to the address to open that language directly.
- Language files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/data_base_design/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/data_base_design/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/data_base_design/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/data_base_design/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/data_base_design/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/data_base_design/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/data_base_design/index.vi.html) |
<!-- /i18n:langtable -->

## Viewing

- Home page — https://adminmrobo.github.io/data_base_design/index.en.html (after enabling GitHub Pages)
- If you downloaded the files, open `index.html` in a browser. Each page includes its CSS, JS, and figures in a single file.

## Week 15

| Session | Page | Textbook | Showdown |
|---|---|---|---|
| 1 | [Course user guide](weeks/w01_course_guide.en.html) | — | Fruit Fly wins |
| 2 | [Data and databases](weeks/w02_data_and_database.en.html) | Ch. 1 | AbaBot wins |
| 3 | [DBMS](weeks/w03_dbms.en.html) | Ch. 2 | Conditional |
| 4 | [Database systems](weeks/w04_database_system.en.html) | Ch. 3 | AbaBot disqualified |
| 5 | [Data modeling (E-R)](weeks/w05_er_modeling.en.html) | Ch. 4 | Fruit Fly wins |
| 6 | [Relational data model](weeks/w06_relational_model.en.html) | Ch. 5 | Draw |
| 7 | [Relational operations](weeks/w07_relational_operations.en.html) | Ch. 6 | Fruit Fly wins |
| 8 | [**Midterm REVIEW**](weeks/w08_midterm_review.en.html) | Ch. 1–6 | AbaBot wins |
| 9 | [SQL ① Data definition](weeks/w09_sql_ddl.en.html) | Chapter 7 | AbaBot wins |
| 10 | [SQL ② Data manipulation](weeks/w10_sql_dml.en.html) | Chapter 7 | Draw |
| 11 | [Five-step database design process](weeks/w11_database_design_process.en.html) | Chapter 8 | Fruit Fly wins |
| 12 | [Normalization](weeks/w12_normalization.en.html) | Chapter 9 | Conditional |
| 13 | [Transactions · recovery · concurrency control](weeks/w13_transaction_recovery_concurrency.en.html) | Chapter 10 | Fruit Fly wins |
| 14 | [Database application technologies](weeks/w14_database_applications.en.html) | — | AbaBot wins |
| 15 | [**Final REVIEW**](weeks/w15_final_review.en.html) | Ch. 7–10 | Draw |

Week numbers in the Notion schedule (for example, Week 10 normalization) do not match this site. The N box in each session links to the corresponding Notion page.

## Structure

```
index.html                  첫 화면 (15회차 목차, 도구 안내, 보관함)
weeks/w01~w15_*.html        회차 페이지 (단일 파일)
data/KG_00_registry.json    시리즈 지식 그래프 등록부
cover_manifest.json         표지 그림 현황 (16장 모두 반영, 2026-11-22)
assets/img/                 표지 WebP (1600·960) · src/ 원본 PNG
docs/
  COVER_PROMPTS_data_base_design.md   표지 16장 생성 지시문
  REVIEW_supoja_persona.md            수포자 기준(P1~P7)·페르소나 감사 보고서
build/
  build.py                  빌드 (python3 build/build.py)
  pages/index.py, w01~w15.py  회차별 원고
  lab.css, lab.js, kgx.js   공통 스타일·위젯·지식 색인
  minisql.js                SQL 실습실 엔진 (MariaDB 문법 일부를 흉내 냄)
  sprites/                  캐릭터 표정 (96px)
archive/database_01of04/    이전 판 (보관, 더 이상 고치지 않음)
```

## Build

```bash
python3 build/build.py
```

After editing `build/pages/wNN.py`, run the build to regenerate `weeks/`, `index.html`, `data/`, and `cover_manifest.json`.

## About the SQL lab

The lab is not a real MariaDB. It is a small engine that imitates the syntax needed for this course (CREATE·ALTER·DROP, constraints, SELECT·JOIN·GROUP BY·subqueries, views, transactions).
Error messages follow MariaDB's error numbers, but indexes (`CREATE INDEX`, `EXPLAIN`) and real privileges (GRANT·REVOKE) are not supported.
Before assignments or exams, run your queries once more on a real MariaDB (installation: see the Week 1 guide).

## Previous repository

This repository absorbed [adminmrobo/database_01of04](https://github.com/adminmrobo/database_01of04) ("Database Design — Night Lab", Weeks 1–4).
Files and commit history from the previous version are kept in `archive/database_01of04/` and are no longer edited.

---

<a id="zh"></a>

# 数据库设计研究室 — 第15次讲解

这是把江南大学《数据库设计》（2025 学年第 2 学期）课程按每次讲课做成**研究室讲解页面**的网站。
博士、助手 Haru、果蝇研究员、算盘宝每次用 4 格阶梯讲解概念，并通过果蝇与算盘宝的对决展示判断标准。
SQL 实践直接在浏览器内的**实验室（模拟 MariaDB 的引擎）**中运行 Notion 实践页面的示例，无需安装。

- **作者** 安相善（M-Robo 公司 CEO）
- **教材** 金妍熙，《数据库概论》（第 3 版），Hanbit Academy — 出版年份待核实
- **Notion 课程页面** https://mrobo2016.notion.site/2025-2-1ab17a4520ed81cd9040dbae826a48ad
- **许可** CC BY-NC 4.0（非商业使用，需署名）

## 语言

本系列有韩语原版和 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言受支持，会切换到该语言版本。通过翻译版网址进入则直接打开。
- 在网址末尾加上 `?lang=en` 等即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/data_base_design/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/data_base_design/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/data_base_design/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/data_base_design/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/data_base_design/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/data_base_design/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/data_base_design/index.vi.html) |
<!-- /i18n:langtable -->

## 查看

- 首页 — https://adminmrobo.github.io/data_base_design/（开启 GitHub Pages 后）
- 如果下载了文件，用浏览器打开 `index.html` 即可。每个页面的 CSS、JS 和图片都包含在同一文件中。

## 第15讲

| 次 | 页面 | 教材 | 对决 |
|---|---|---|---|
| 1 | [课程使用说明](weeks/w01_course_guide.zh.html) | — | 果蝇胜 |
| 2 | [数据与数据库](weeks/w02_data_and_database.zh.html) | 第1章 | 算盘宝胜 |
| 3 | [DBMS](weeks/w03_dbms.zh.html) | 第2章 | 有条件 |
| 4 | [数据库系统](weeks/w04_database_system.zh.html) | 第3章 | 算盘宝失格 |
| 5 | [数据建模 (E-R)](weeks/w05_er_modeling.zh.html) | 第4章 | 果蝇胜 |
| 6 | [关系数据模型](weeks/w06_relational_model.zh.html) | 第5章 | 平局 |
| 7 | [关系数据运算](weeks/w07_relational_operations.zh.html) | 第6章 | 果蝇胜 |
| 8 | [**期中 REVIEW**](weeks/w08_midterm_review.zh.html) | 第1~6章 | 算盘宝胜 |
| 9 | [SQL ① 数据定义](weeks/w09_sql_ddl.zh.html) | 第7章 | 算盘宝胜 |
| 10 | [SQL ② 数据操作](weeks/w10_sql_dml.zh.html) | 第7章 | 平局 |
| 11 | [数据库设计五阶段](weeks/w11_database_design_process.zh.html) | 第8章 | 果蝇胜 |
| 12 | [规范化](weeks/w12_normalization.zh.html) | 第9章 | 有条件 |
| 13 | [事务 · 恢复 · 并发控制](weeks/w13_transaction_recovery_concurrency.zh.html) | 第10章 | 果蝇胜 |
| 14 | [数据库应用技术](weeks/w14_database_applications.zh.html) | — | 算盘宝胜 |
| 15 | [**期末 REVIEW**](weeks/w15_final_review.zh.html) | 第7~10章 | 平局 |

Notion 日程表中的周次编号（例如第10周 规范化）与本网站不同。每次课的 N 方框指向对应的 Notion 页面。

## 结构

```
index.html                  첫 화면 (15회차 목차, 도구 안내, 보관함)
weeks/w01~w15_*.html        회차 페이지 (단일 파일)
data/KG_00_registry.json    시리즈 지식 그래프 등록부
cover_manifest.json         표지 그림 현황 (16장 모두 반영, 2026-11-22)
assets/img/                 표지 WebP (1600·960) · src/ 원본 PNG
docs/
  COVER_PROMPTS_data_base_design.md   표지 16장 생성 지시문
  REVIEW_supoja_persona.md            수포자 기준(P1~P7)·페르소나 감사 보고서
build/
  build.py                  빌드 (python3 build/build.py)
  pages/index.py, w01~w15.py  회차별 원고
  lab.css, lab.js, kgx.js   공통 스타일·위젯·지식 색인
  minisql.js                SQL 실습실 엔진 (MariaDB 문법 일부를 흉내 냄)
  sprites/                  캐릭터 표정 (96px)
archive/database_01of04/    이전 판 (보관, 더 이상 고치지 않음)
```

## 构建

```bash
python3 build/build.py
```

修改 `build/pages/wNN.py` 后运行，将重新生成 `weeks/`、`index.html`、`data/` 和 `cover_manifest.json`。

## 关于 SQL 实验室

实验室不是真正的 MariaDB，而是模拟本课程所需语法（CREATE·ALTER·DROP、约束条件、SELECT·JOIN·GROUP BY·子查询、视图、事务）的小型引擎。
错误信息遵循 MariaDB 的错误编号，但不支持索引（`CREATE INDEX`、`EXPLAIN`）和实际权限（GRANT·REVOKE）。
作业或考试前，请在真实的 MariaDB 中再运行一次（安装方法见第1周说明）。

## 之前的仓库

本仓库已合并 [adminmrobo/database_01of04](https://github.com/adminmrobo/database_01of04)（「数据库设计 — 夜间研究室」，第1~4周）。
旧版本的文件与提交记录保存在 `archive/database_01of04/` 中，不再修改。

---

<a id="ja"></a>

# データベース設計研究室 — 第15回解説

江南大学「データベース設計」（2025年2学期）の講義を回ごとの**研究室解説ページ**にしたサイトです。
博士・助手のハル・ショウジョウバエ研究員・アバボットが回ごとに概念を4マスのはしごで解き、ショウジョウバエとアバボットの対決で判断基準を示します。
SQL実習はNotionの実習ページの例題を、**インストール不要のブラウザ内実習室（MariaDB風エンジン）**でそのまま実行できます。

- **著者** アン・サンソン（(株)M-Robo 代表）
- **教材** キム・ヨンヒ『データベース概論』（第3版）、ハンビット・アカデミー — 出版年は要確認
- **Notion講義ページ** https://mrobo2016.notion.site/2025-2-1ab17a4520ed81cd9040dbae826a48ad
- **ライセンス** CC BY-NC 4.0（非営利利用、出典表示）

## 言語

このシリーズは韓国語の原本と外国語版6つで見ることができます。

- 選び方：画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて来ると、ブラウザの言語が対応言語の場合、その言語版に移ります。翻訳版のアドレスで来た場合はそのまま開きます。
- アドレスの最後に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐに見る |
|---|---|---|
| 한국어 | `index.html` | [すぐに見る](https://adminmrobo.github.io/data_base_design/index.html) |
| English | `index.en.html` | [すぐに見る](https://adminmrobo.github.io/data_base_design/index.en.html) |
| 中文 | `index.zh.html` | [すぐに見る](https://adminmrobo.github.io/data_base_design/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐに見る](https://adminmrobo.github.io/data_base_design/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐに見る](https://adminmrobo.github.io/data_base_design/index.uz.html) |
| Русский | `index.ru.html` | [すぐに見る](https://adminmrobo.github.io/data_base_design/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐに見る](https://adminmrobo.github.io/data_base_design/index.vi.html) |
<!-- /i18n:langtable -->

## 表示

- トップ画面 — https://adminmrobo.github.io/data_base_design/（GitHub Pagesを有効にした後）
- ファイルをダウンロードした場合は `index.html` をブラウザで開けばOKです。各ページのCSS・JS・図は1つのファイルに入っています。

## 第15回

| 回 | ページ | 教科書 | 対決 |
|---|---|---|---|
| 1 | [科目の利用説明書](weeks/w01_course_guide.ja.html) | — | ショウジョウバエの勝ち |
| 2 | [データとデータベース](weeks/w02_data_and_database.ja.html) | 1章 | アバボットの勝ち |
| 3 | [DBMS](weeks/w03_dbms.ja.html) | 2章 | 条件付き |
| 4 | [データベースシステム](weeks/w04_database_system.ja.html) | 3章 | アバボット失格 |
| 5 | [データモデリング (E-R)](weeks/w05_er_modeling.ja.html) | 4章 | ショウジョウバエの勝ち |
| 6 | [関係データモデル](weeks/w06_relational_model.ja.html) | 5章 | 引き分け |
| 7 | [関係データ演算](weeks/w07_relational_operations.ja.html) | 6章 | ショウジョウバエの勝ち |
| 8 | [**中間REVIEW**](weeks/w08_midterm_review.ja.html) | 1〜6章 | アバボットの勝ち |
| 9 | [SQL① データ定義](weeks/w09_sql_ddl.ja.html) | 7章 | アバボットの勝ち |
| 10 | [SQL② データ操作](weeks/w10_sql_dml.ja.html) | 7章 | 引き分け |
| 11 | [データベース設計 5段階](weeks/w11_database_design_process.ja.html) | 8章 | ショウジョウバエの勝ち |
| 12 | [正規化](weeks/w12_normalization.ja.html) | 9章 | 条件付き |
| 13 | [トランザクション・回復・並行制御](weeks/w13_transaction_recovery_concurrency.ja.html) | 10章 | ショウジョウバエの勝ち |
| 14 | [データベース応用技術](weeks/w14_database_applications.ja.html) | — | アバボットの勝ち |
| 15 | [**期末REVIEW**](weeks/w15_final_review.ja.html) | 7〜10章 | 引き分け |

Notionの日程表の週番号（例：10週目 正規化）はこのサイトとは異なります。各回のNマスが該当するNotionページを指しています。

## 構成

```
index.html                  첫 화면 (15회차 목차, 도구 안내, 보관함)
weeks/w01~w15_*.html        회차 페이지 (단일 파일)
data/KG_00_registry.json    시리즈 지식 그래프 등록부
cover_manifest.json         표지 그림 현황 (16장 모두 반영, 2026-11-22)
assets/img/                 표지 WebP (1600·960) · src/ 원본 PNG
docs/
  COVER_PROMPTS_data_base_design.md   표지 16장 생성 지시문
  REVIEW_supoja_persona.md            수포자 기준(P1~P7)·페르소나 감사 보고서
build/
  build.py                  빌드 (python3 build/build.py)
  pages/index.py, w01~w15.py  회차별 원고
  lab.css, lab.js, kgx.js   공통 스타일·위젯·지식 색인
  minisql.js                SQL 실습실 엔진 (MariaDB 문법 일부를 흉내 냄)
  sprites/                  캐릭터 표정 (96px)
archive/database_01of04/    이전 판 (보관, 더 이상 고치지 않음)
```

## ビルド

```bash
python3 build/build.py
```

`build/pages/wNN.py` を直してから実行すると、`weeks/`・`index.html`・`data/`・`cover_manifest.json` が作り直されます。

## SQL実習室について

実習室は実際のMariaDBではなく、この講義に必要な文法（CREATE・ALTER・DROP、制約、SELECT・JOIN・GROUP BY・副問い合わせ、ビュー、トランザクション）を真似た小さなエンジンです。
エラーメッセージはMariaDBのエラー番号に従いますが、索引（`CREATE INDEX`・`EXPLAIN`）と実際の権限（GRANT・REVOKE）には対応していません。
課題・試験の前には、実際のMariaDBでもう一度実行してみてください（インストール：1週目の案内）。

## 以前のリポジトリ

このリポジトリは [adminmrobo/database_01of04](https://github.com/adminmrobo/database_01of04)（「データベース設計 — 夜間研究室」、1〜4週）を取り込みました。
以前の版のファイルとコミット履歴は `archive/database_01of04/` に保管しており、これ以上は修正しません。

---

<a id="uz"></a>

# Ma'lumotlar bazasi loyihalash laboratoriyasi — 15-dars sharhi

Kangnam universiteti «Ma'lumotlar bazasini loyihalash» (2025-yil 2-semestr) kursi har bir dars uchun **laboratoriya sharhi sahifasi** sifatida tayyorlangan sayt.
Doktor, yordamchi Haru, Meva pashshasi tadqiqotchisi va AbaBot har darsda tushunchani 4 pog'onali zinapoyada yechadi va Fruit fly bilan AbaBot bellashuvi orqali mezonni ko'rsatadi.
SQL mashqlari Notion mashq sahifasidagi misollarni **o'rnatishsiz brauzerdagi mashq xonasida (MariaDB'ga o'xshash mexanizm)** bevosita ishga tushiradi.

- **Muallif** Ahn Sangsun (M-Robo kompaniyasi rahbari)
- **Darslik** Kim Yonhi, «Ma'lumotlar bazasi asoslari» (3-nashr), Hanbit Academy — nashr yili tekshirilishi kerak
- **Notion kurs sahifasi** https://mrobo2016.notion.site/2025-2-1ab17a4520ed81cd9040dbae826a48ad
- **Litsenziya** CC BY-NC 4.0 (tijoriy bo'lmagan foydalanish, manbani ko'rsatish)

## Tillar

Bu seriya koreyscha asl nusxa va 6 ta chet tilidagi nusxa bilan o'qilishi mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro'yxatidan yoki o'ng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreyscha sahifaga birinchi kirganingizda, brauzer tili qo'llab-quvvatlanadigan bo'lsa, o'sha tildagi nusxaga o'tadi. Tarjima manzili orqali kirsangiz, o'sha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shsangiz, o'sha tilda to'g'ridan-to'g'ri ochiladi.
- Tilli nusxa fayli `nom.til_kodi.html` ko'rinishida bo'ladi.

<!-- i18n:langtable -->
| Tillar | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/data_base_design/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/data_base_design/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/data_base_design/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/data_base_design/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/data_base_design/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/data_base_design/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/data_base_design/index.vi.html) |
<!-- /i18n:langtable -->

## Ko'rish

- Bosh sahifa — https://adminmrobo.github.io/data_base_design/index.uz.html (GitHub Pages yoqilgandan keyin)
- Fayllarni yuklab olgan bo'lsangiz, `index.html` faylini brauzerda oching. Har bir sahifada CSS, JS va rasmlar bitta faylga joylashgan.

## 15-dars

| Dars | Sahifa | Darslik | Bellashuv |
|---|---|---|---|
| 1 | [Kurs qo'llanmasi](weeks/w01_course_guide.uz.html) | — | Fruit fly g'olib |
| 2 | [Ma'lumotlar va ma'lumotlar bazasi](weeks/w02_data_and_database.uz.html) | 1-bob | AbaBot g'olib |
| 3 | [DBMS](weeks/w03_dbms.uz.html) | 2-bob | Shartli |
| 4 | [Ma'lumotlar bazasi tizimi](weeks/w04_database_system.uz.html) | 3-bob | AbaBot diskvalifikatsiya |
| 5 | [Ma'lumotlar modellashtirish (E-R)](weeks/w05_er_modeling.uz.html) | 4-bob | Fruit fly g'olib |
| 6 | [Munosabatli ma'lumotlar modeli](weeks/w06_relational_model.uz.html) | 5-bob | Durrang |
| 7 | [Munosabatli ma'lumotlar amallari](weeks/w07_relational_operations.uz.html) | 6-bob | Fruit fly g'olib |
| 8 | [**Oraliq TAKRORI**](weeks/w08_midterm_review.uz.html) | 1–6-boblar | AbaBot g'olib |
| 9 | [SQL ① Ma'lumotlarni aniqlash](weeks/w09_sql_ddl.uz.html) | 7-bob | AbaBot g'olib |
| 10 | [SQL ② Ma'lumotlar bilan ishlash](weeks/w10_sql_dml.uz.html) | 7-bob | Durrang |
| 11 | [Ma'lumotlar bazasini loyihalash 5 bosqich](weeks/w11_database_design_process.uz.html) | 8-bob | Fruit fly g'olib |
| 12 | [Normallashtirish](weeks/w12_normalization.uz.html) | 9-bob | Shartli |
| 13 | [Tranzaksiya · tiklash · parallel boshqarish](weeks/w13_transaction_recovery_concurrency.uz.html) | 10-bob | Fruit fly g'olib |
| 14 | [Ma'lumotlar bazasi ilovalari texnologiyalari](weeks/w14_database_applications.uz.html) | — | AbaBot g'olib |
| 15 | [**Yakuniy TAKRORI**](weeks/w15_final_review.uz.html) | 7–10-boblar | Durrang |

Notion jadvalidagi hafta raqamlari (masalan, 10-hafta normallashtirish) bu saytdan farq qiladi. Har bir dars N katagi tegishli Notion sahifasiga olib boradi.

## Tuzilma

```
index.html                  첫 화면 (15회차 목차, 도구 안내, 보관함)
weeks/w01~w15_*.html        회차 페이지 (단일 파일)
data/KG_00_registry.json    시리즈 지식 그래프 등록부
cover_manifest.json         표지 그림 현황 (16장 모두 반영, 2026-11-22)
assets/img/                 표지 WebP (1600·960) · src/ 원본 PNG
docs/
  COVER_PROMPTS_data_base_design.md   표지 16장 생성 지시문
  REVIEW_supoja_persona.md            수포자 기준(P1~P7)·페르소나 감사 보고서
build/
  build.py                  빌드 (python3 build/build.py)
  pages/index.py, w01~w15.py  회차별 원고
  lab.css, lab.js, kgx.js   공통 스타일·위젯·지식 색인
  minisql.js                SQL 실습실 엔진 (MariaDB 문법 일부를 흉내 냄)
  sprites/                  캐릭터 표정 (96px)
archive/database_01of04/    이전 판 (보관, 더 이상 고치지 않음)
```

## Yig'ish

```bash
python3 build/build.py
```

`build/pages/wNN.py` faylini o'zgartirib ishga tushirsangiz, `weeks/`, `index.html`, `data/` va `cover_manifest.json` qayta yaratiladi.

## SQL mashq xonasi haqida

Mashq xonasi haqiqiy MariaDB emas, balki bu kurs uchun kerakli sintaksisni (CREATE·ALTER·DROP, cheklovlar, SELECT·JOIN·GROUP BY·ichki so'rov, ko'rinish, tranzaksiya) taqlid qiluvchi kichik mexanizm.
Xato xabarlari MariaDB xato raqamlariga mos, lekin indekslar (`CREATE INDEX`, `EXPLAIN`) va haqiqiy huquqlar (GRANT·REVOKE) qo'llab-quvvatlanmaydi.
Vazifa va imtihondan oldin haqiqiy MariaDB'da bir marta ham sinab ko'ring (o'rnatish: 1-hafta yo'riqnomasi).

## Oldingi repozitoriy

Bu repozitoriy [adminmrobo/database_01of04](https://github.com/adminmrobo/database_01of04) («Ma'lumotlar bazasini loyihalash — kechki laboratoriya», 1–4-haftalar) ni o'z ichiga oldi.
Oldingi nusxaning fayllari va commit tarixi `archive/database_01of04/` da saqlanadi va endi o'zgartirilmaydi.

---

<a id="ru"></a>

# Лаборатория проектирования баз данных — разбор 15-го занятия

Сайт с разбором занятий курса «Проектирование баз данных» (Ганнамский университет, осень 2025) в виде **страниц лаборатории** по каждому занятию.
Доктор, ассистентка Хару, Исследователь-дрозофила и АбаБот на каждом занятии разбирают понятие по четырёхклеточной лестнице и показывают критерии через поединок дрозофилы и АбаБота.
Практика SQL: примеры из страниц занятий Notion запускаются **прямо в браузере, в учебной среде (имитация MariaDB)**, без установки.

- **Автор** Ан Сансун (генеральный директор M-Robo)
- **Учебник** Ким Ёнхи, «Введение в базы данных» (3-е изд.), Hanbit Academy — год издания требует проверки
- **Страница курса в Notion** https://mrobo2016.notion.site/2025-2-1ab17a4520ed81cd9040dbae826a48ad
- **Лицензия** CC BY-NC 4.0 (некоммерческое использование, с указанием авторства)

## Языки

Эта серия доступна на корейском оригинале и на 6 иностранных языках.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбор запоминается в браузере.
- Автоматический переход: при первом входе на корейскую страницу, если язык браузера поддерживается, страница откроется в этом языке. Если вы открыли адрес перевода, он откроется как есть.
- Можно дописать к адресу, например `?lang=en`, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Языки | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/data_base_design/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/data_base_design/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/data_base_design/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/data_base_design/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/data_base_design/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/data_base_design/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/data_base_design/index.vi.html) |
<!-- /i18n:langtable -->

## Открыть

- Главная страница — https://adminmrobo.github.io/data_base_design/index.ru.html (после включения GitHub Pages)
- Если вы скачали файлы, откройте `index.html` в браузере. CSS, JS и изображения каждой страницы находятся в одном файле.

## 15 занятий

| Занятие | Страница | Учебник | Поединок |
|---|---|---|---|
| 1 | [Руководство по курсу](weeks/w01_course_guide.ru.html) | — | Победила дрозофила |
| 2 | [Данные и базы данных](weeks/w02_data_and_database.ru.html) | Глава 1 | Победил АбаБот |
| 3 | [DBMS](weeks/w03_dbms.ru.html) | Глава 2 | С условием |
| 4 | [Система баз данных](weeks/w04_database_system.ru.html) | Глава 3 | АбаБот дисквалифицирован |
| 5 | [Моделирование данных (E-R)](weeks/w05_er_modeling.ru.html) | Глава 4 | Победила дрозофила |
| 6 | [Реляционная модель данных](weeks/w06_relational_model.ru.html) | Глава 5 | Ничья |
| 7 | [Реляционные операции](weeks/w07_relational_operations.ru.html) | Глава 6 | Победила дрозофила |
| 8 | [**ПОВТОРЕНИЕ к середине семестра**](weeks/w08_midterm_review.ru.html) | Главы 1–6 | Победил АбаБот |
| 9 | [SQL ① Определение данных](weeks/w09_sql_ddl.ru.html) | Глава 7 | Победил АбаБот |
| 10 | [SQL ② Манипулирование данными](weeks/w10_sql_dml.ru.html) | Глава 7 | Ничья |
| 11 | [Пять этапов проектирования БД](weeks/w11_database_design_process.ru.html) | Глава 8 | Победила дрозофила |
| 12 | [Нормализация](weeks/w12_normalization.ru.html) | Глава 9 | С условием |
| 13 | [Транзакции · восстановление · управление конкурентным доступом](weeks/w13_transaction_recovery_concurrency.ru.html) | Глава 10 | Победила дрозофила |
| 14 | [Прикладные технологии баз данных](weeks/w14_database_applications.ru.html) | — | Победил АбаБот |
| 15 | [**ПОВТОРЕНИЕ к экзамену**](weeks/w15_final_review.ru.html) | Главы 7–10 | Ничья |

Номера недель в расписании Notion (например, «10-я неделя — нормализация») не совпадают с этим сайтом. Блок N в каждом занятии ведёт на соответствующую страницу Notion.

## Структура

```
index.html                  첫 화면 (15회차 목차, 도구 안내, 보관함)
weeks/w01~w15_*.html        회차 페이지 (단일 파일)
data/KG_00_registry.json    시리즈 지식 그래프 등록부
cover_manifest.json         표지 그림 현황 (16장 모두 반영, 2026-11-22)
assets/img/                 표지 WebP (1600·960) · src/ 원본 PNG
docs/
  COVER_PROMPTS_data_base_design.md   표지 16장 생성 지시문
  REVIEW_supoja_persona.md            수포자 기준(P1~P7)·페르소나 감사 보고서
build/
  build.py                  빌드 (python3 build/build.py)
  pages/index.py, w01~w15.py  회차별 원고
  lab.css, lab.js, kgx.js   공통 스타일·위젯·지식 색인
  minisql.js                SQL 실습실 엔진 (MariaDB 문법 일부를 흉내 냄)
  sprites/                  캐릭터 표정 (96px)
archive/database_01of04/    이전 판 (보관, 더 이상 고치지 않음)
```

## Сборка

```bash
python3 build/build.py
```

После изменения `build/pages/wNN.py` запустите сборку: пересоздадутся `weeks/`, `index.html`, `data/` и `cover_manifest.json`.

## О среде SQL

Среда — не настоящий MariaDB, а небольшой движок, имитирующий синтаксис курса (CREATE·ALTER·DROP, ограничения, SELECT·JOIN·GROUP BY·подзапросы, представления, транзакции).
Сообщения об ошибках следуют номерам ошибок MariaDB, но индексы (`CREATE INDEX`, `EXPLAIN`) и реальные права доступа (GRANT·REVOKE) не поддерживаются.
Перед заданиями и экзаменом проверьте запросы ещё раз в настоящем MariaDB (установка — инструкция 1-й недели).

## Предыдущий репозиторий

Этот репозиторий объединил [adminmrobo/database_01of04](https://github.com/adminmrobo/database_01of04) («Лаборатория проектирования баз данных — вечерний класс», занятия 1–4).
Файлы и история коммитов прежней версии хранятся в `archive/database_01of04/` и больше не редактируются.

---

<a id="vi"></a>

# Phòng thí nghiệm Thiết kế Cơ sở dữ liệu — Giải thích buổi 15

Trang web biến bài giảng «Thiết kế cơ sở dữ liệu» (Đại học Gangnam, học kỳ 2 năm 2025) thành **trang giải thích phòng thí nghiệm** theo từng buổi.
Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm và AbaBot giải khái niệm qua thang 4 bậc trong mỗi buổi, và qua trận đối đầu Ruồi giấm với AbaBot cho thấy tiêu chí đánh giá.
Bài thực hành SQL chạy ngay trên **phòng thực hành trong trình duyệt (động cơ mô phỏng MariaDB)** với ví dụ trong trang Notion, không cần cài đặt.

- **Tác giả** Ahn Sangsun (Giám đốc điều hành M-Robo)
- **Giáo trình** Kim Yeonhui, 『Nhập môn cơ sở dữ liệu』 (ấn bản 3), Hanbit Academy — cần kiểm tra năm xuất bản
- **Trang bài giảng Notion** https://mrobo2016.notion.site/2025-2-1ab17a4520ed81cd9040dbae826a48ad
- **Giấy phép** CC BY-NC 4.0 (không dùng vì mục đích thương mại, ghi nguồn)

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 ngôn ngữ ở menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào trực tiếp địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Mở ngay |
|---|---|---|
| 한국어 | `index.html` | [Mở ngay](https://adminmrobo.github.io/data_base_design/index.html) |
| English | `index.en.html` | [Mở ngay](https://adminmrobo.github.io/data_base_design/index.en.html) |
| 中文 | `index.zh.html` | [Mở ngay](https://adminmrobo.github.io/data_base_design/index.zh.html) |
| 日本語 | `index.ja.html` | [Mở ngay](https://adminmrobo.github.io/data_base_design/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Mở ngay](https://adminmrobo.github.io/data_base_design/index.uz.html) |
| Русский | `index.ru.html` | [Mở ngay](https://adminmrobo.github.io/data_base_design/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Mở ngay](https://adminmrobo.github.io/data_base_design/index.vi.html) |
<!-- /i18n:langtable -->

## Xem

- Trang đầu — https://adminmrobo.github.io/data_base_design/index.vi.html (sau khi bật GitHub Pages)
- Nếu tải tệp về, chỉ cần mở `index.html` bằng trình duyệt. Mỗi trang đã gộp CSS·JS·hình ảnh vào một tệp.

## Buổi 15

| Buổi | Trang | Giáo trình | Đối đầu |
|---|---|---|---|
| 1 | [Hướng dẫn sử dụng môn học](weeks/w01_course_guide.vi.html) | — | Ruồi giấm thắng |
| 2 | [Dữ liệu và cơ sở dữ liệu](weeks/w02_data_and_database.vi.html) | Chương 1 | AbaBot thắng |
| 3 | [DBMS](weeks/w03_dbms.vi.html) | Chương 2 | Có điều kiện |
| 4 | [Hệ thống cơ sở dữ liệu](weeks/w04_database_system.vi.html) | Chương 3 | AbaBot bị loại |
| 5 | [Mô hình hóa dữ liệu (E-R)](weeks/w05_er_modeling.vi.html) | Chương 4 | Ruồi giấm thắng |
| 6 | [Mô hình dữ liệu quan hệ](weeks/w06_relational_model.vi.html) | Chương 5 | Hòa |
| 7 | [Phép toán dữ liệu quan hệ](weeks/w07_relational_operations.vi.html) | Chương 6 | Ruồi giấm thắng |
| 8 | [**ÔN GIỮA KỲ**](weeks/w08_midterm_review.vi.html) | Chương 1~6 | AbaBot thắng |
| 9 | [SQL ① Định nghĩa dữ liệu](weeks/w09_sql_ddl.vi.html) | Chương 7 | AbaBot thắng |
| 10 | [SQL ② Thao tác dữ liệu](weeks/w10_sql_dml.vi.html) | Chương 7 | Hòa |
| 11 | [5 bước thiết kế cơ sở dữ liệu](weeks/w11_database_design_process.vi.html) | Chương 8 | Ruồi giấm thắng |
| 12 | [Chuẩn hóa](weeks/w12_normalization.vi.html) | Chương 9 | Có điều kiện |
| 13 | [Giao dịch · phục hồi · kiểm soát đồng thời](weeks/w13_transaction_recovery_concurrency.vi.html) | Chương 10 | Ruồi giấm thắng |
| 14 | [Kỹ thuật ứng dụng cơ sở dữ liệu](weeks/w14_database_applications.vi.html) | — | AbaBot thắng |
| 15 | [**ÔN CUỐI KỲ**](weeks/w15_final_review.vi.html) | Chương 7~10 | Hòa |

Số tuần trong lịch Notion (ví dụ tuần 10 chuẩn hóa) không khớp với trang này. Ô N của mỗi buổi trỏ đến trang Notion tương ứng.

## Cấu trúc

```
index.html                  첫 화면 (15회차 목차, 도구 안내, 보관함)
weeks/w01~w15_*.html        회차 페이지 (단일 파일)
data/KG_00_registry.json    시리즈 지식 그래프 등록부
cover_manifest.json         표지 그림 현황 (16장 모두 반영, 2026-11-22)
assets/img/                 표지 WebP (1600·960) · src/ 원본 PNG
docs/
  COVER_PROMPTS_data_base_design.md   표지 16장 생성 지시문
  REVIEW_supoja_persona.md            수포자 기준(P1~P7)·페르소나 감사 보고서
build/
  build.py                  빌드 (python3 build/build.py)
  pages/index.py, w01~w15.py  회차별 원고
  lab.css, lab.js, kgx.js   공통 스타일·위젯·지식 색인
  minisql.js                SQL 실습실 엔진 (MariaDB 문법 일부를 흉내 냄)
  sprites/                  캐릭터 표정 (96px)
archive/database_01of04/    이전 판 (보관, 더 이상 고치지 않음)
```

## Build

```bash
python3 build/build.py
```

Sau khi sửa `build/pages/wNN.py` và chạy lại, `weeks/`, `index.html`, `data/`, `cover_manifest.json` sẽ được tạo lại.

## Về phòng thực hành SQL

Phòng thực hành không phải MariaDB thật mà là động cơ nhỏ mô phỏng các cú pháp cần cho môn học (CREATE·ALTER·DROP, ràng buộc, SELECT·JOIN·GROUP BY·truy vấn con, view, giao dịch).
Thông báo lỗi theo mã lỗi của MariaDB, nhưng không hỗ trợ chỉ mục (`CREATE INDEX`, `EXPLAIN`) và quyền thực tế (GRANT·REVOKE).
Trước bài tập và kỳ thi, hãy chạy thử thêm một lần trên MariaDB thật (cài đặt: hướng dẫn tuần 1).

## Kho lưu trữ trước đây

Kho này đã gộp [adminmrobo/database_01of04](https://github.com/adminmrobo/database_01of04) («Thiết kế cơ sở dữ liệu — phòng thí nghiệm ban đêm», tuần 1~4).
Tệp và lịch sử commit của bản cũ được lưu trong `archive/database_01of04/` và không còn được chỉnh sửa.

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Лаборатория проектирования баз данных — разбор 15-го занятия

Сайт с разбором занятий курса «Проектирование баз данных» (Ганнамский университет, осень 2025) в виде **страниц лаборатории** по каждому занятию.
Доктор, ассистентка Хару, Исследователь-дрозофила и АбаБот на каждом занятии разбирают понятие по четырёхклеточной лестнице и показывают критерии через поединок дрозофилы и АбаБота.
Практика SQL: примеры из страниц занятий Notion запускаются **прямо в браузере, в учебной среде (имитация MariaDB)**, без установки.

- **Автор** Ан Сансун (генеральный директор M-Robo)
- **Учебник** Ким Ёнхи, «Введение в базы данных» (3-е изд.), Hanbit Academy — год издания требует проверки
- **Страница курса в Notion** https://mrobo2016.notion.site/2025-2-1ab17a4520ed81cd9040dbae826a48ad
- **Лицензия** CC BY-NC 4.0 (некоммерческое использование, с указанием авторства)

## Языки

Эта серия доступна на корейском оригинале и на 6 иностранных языках.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбор запоминается в браузере.
- Автоматический переход: при первом входе на корейскую страницу, если язык браузера поддерживается, страница откроется в этом языке. Если вы открыли адрес перевода, он откроется как есть.
- Можно дописать к адресу, например `?lang=en`, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Языки | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/data_base_design/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/data_base_design/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/data_base_design/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/data_base_design/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/data_base_design/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/data_base_design/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/data_base_design/index.vi.html) |
<!-- /i18n:langtable -->

## Открыть

- Главная страница — https://adminmrobo.github.io/data_base_design/index.ru.html (после включения GitHub Pages)
- Если вы скачали файлы, откройте `index.html` в браузере. CSS, JS и изображения каждой страницы находятся в одном файле.

## 15 занятий

| Занятие | Страница | Учебник | Поединок |
|---|---|---|---|
| 1 | [Руководство по курсу](weeks/w01_course_guide.ru.html) | — | Победила дрозофила |
| 2 | [Данные и базы данных](weeks/w02_data_and_database.ru.html) | Глава 1 | Победил АбаБот |
| 3 | [DBMS](weeks/w03_dbms.ru.html) | Глава 2 | С условием |
| 4 | [Система баз данных](weeks/w04_database_system.ru.html) | Глава 3 | АбаБот дисквалифицирован |
| 5 | [Моделирование данных (E-R)](weeks/w05_er_modeling.ru.html) | Глава 4 | Победила дрозофила |
| 6 | [Реляционная модель данных](weeks/w06_relational_model.ru.html) | Глава 5 | Ничья |
| 7 | [Реляционные операции](weeks/w07_relational_operations.ru.html) | Глава 6 | Победила дрозофила |
| 8 | [**ПОВТОРЕНИЕ к середине семестра**](weeks/w08_midterm_review.ru.html) | Главы 1–6 | Победил АбаБот |
| 9 | [SQL ① Определение данных](weeks/w09_sql_ddl.ru.html) | Глава 7 | Победил АбаБот |
| 10 | [SQL ② Манипулирование данными](weeks/w10_sql_dml.ru.html) | Глава 7 | Ничья |
| 11 | [Пять этапов проектирования БД](weeks/w11_database_design_process.ru.html) | Глава 8 | Победила дрозофила |
| 12 | [Нормализация](weeks/w12_normalization.ru.html) | Глава 9 | С условием |
| 13 | [Транзакции · восстановление · управление конкурентным доступом](weeks/w13_transaction_recovery_concurrency.ru.html) | Глава 10 | Победила дрозофила |
| 14 | [Прикладные технологии баз данных](weeks/w14_database_applications.ru.html) | — | Победил АбаБот |
| 15 | [**ПОВТОРЕНИЕ к экзамену**](weeks/w15_final_review.ru.html) | Главы 7–10 | Ничья |

Номера недель в расписании Notion (например, «10-я неделя — нормализация») не совпадают с этим сайтом. Блок N в каждом занятии ведёт на соответствующую страницу Notion.

## Структура

```
index.html                  첫 화면 (15회차 목차, 도구 안내, 보관함)
weeks/w01~w15_*.html        회차 페이지 (단일 파일)
data/KG_00_registry.json    시리즈 지식 그래프 등록부
cover_manifest.json         표지 그림 현황 (16장 모두 반영, 2026-11-22)
assets/img/                 표지 WebP (1600·960) · src/ 원본 PNG
docs/
  COVER_PROMPTS_data_base_design.md   표지 16장 생성 지시문
  REVIEW_supoja_persona.md            수포자 기준(P1~P7)·페르소나 감사 보고서
build/
  build.py                  빌드 (python3 build/build.py)
  pages/index.py, w01~w15.py  회차별 원고
  lab.css, lab.js, kgx.js   공통 스타일·위젯·지식 색인
  minisql.js                SQL 실습실 엔진 (MariaDB 문법 일부를 흉내 냄)
  sprites/                  캐릭터 표정 (96px)
archive/database_01of04/    이전 판 (보관, 더 이상 고치지 않음)
```

## Сборка

```bash
python3 build/build.py
```

После изменения `build/pages/wNN.py` запустите сборку: пересоздадутся `weeks/`, `index.html`, `data/` и `cover_manifest.json`.

## О среде SQL

Среда — не настоящий MariaDB, а небольшой движок, имитирующий синтаксис курса (CREATE·ALTER·DROP, ограничения, SELECT·JOIN·GROUP BY·подзапросы, представления, транзакции).
Сообщения об ошибках следуют номерам ошибок MariaDB, но индексы (`CREATE INDEX`, `EXPLAIN`) и реальные права доступа (GRANT·REVOKE) не поддерживаются.
Перед заданиями и экзаменом проверьте запросы ещё раз в настоящем MariaDB (установка — инструкция 1-й недели).

## Предыдущий репозиторий

Этот репозиторий объединил [adminmrobo/database_01of04](https://github.com/adminmrobo/database_01of04) («Лаборатория проектирования баз данных — вечерний класс», занятия 1–4).
Файлы и история коммитов прежней версии хранятся в `archive/database_01of04/` и больше не редактируются.

---

<a id="en"></a>

# Database Design Lab — Session 15 Commentary

This site turns the lectures of Gangnam University's "Database Design" (Fall 2025) into a **lab commentary page** for each session.
Doctor, assistant Haru, the Fruit Fly Researcher, and AbaBot explain each concept over a four-step ladder, and a Fruit Fly vs. AbaBot showdown shows the criteria for judgment.
SQL exercises from the Notion practice pages run **directly in the in-browser SQL lab (a MariaDB-like engine)** with no installation.

- **Author** Ahn Sangsun (CEO, M-Robo Inc.)
- **Textbook** Kim Yeonhee, *Introduction to Database* (3rd ed.), Hanbit Academy — publication year needs checking
- **Notion lecture page** https://mrobo2016.notion.site/2025-2-1ab17a4520ed81cd9040dbae826a48ad
- **License** CC BY-NC 4.0 (non-commercial use, attribution required)

## Languages

This series is available in the Korean original and six translations.

- To choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to a Korean page, if your browser language is supported, the page moves to that language version. Opening a translated address keeps that version.
- Append `?lang=en` (for example) to the address to open that language directly.
- Language files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/data_base_design/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/data_base_design/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/data_base_design/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/data_base_design/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/data_base_design/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/data_base_design/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/data_base_design/index.vi.html) |
<!-- /i18n:langtable -->

## Viewing

- Home page — https://adminmrobo.github.io/data_base_design/index.en.html (after enabling GitHub Pages)
- If you downloaded the files, open `index.html` in a browser. Each page includes its CSS, JS, and figures in a single file.

## Week 15

| Session | Page | Textbook | Showdown |
|---|---|---|---|
| 1 | [Course user guide](weeks/w01_course_guide.en.html) | — | Fruit Fly wins |
| 2 | [Data and databases](weeks/w02_data_and_database.en.html) | Ch. 1 | AbaBot wins |
| 3 | [DBMS](weeks/w03_dbms.en.html) | Ch. 2 | Conditional |
| 4 | [Database systems](weeks/w04_database_system.en.html) | Ch. 3 | AbaBot disqualified |
| 5 | [Data modeling (E-R)](weeks/w05_er_modeling.en.html) | Ch. 4 | Fruit Fly wins |
| 6 | [Relational data model](weeks/w06_relational_model.en.html) | Ch. 5 | Draw |
| 7 | [Relational operations](weeks/w07_relational_operations.en.html) | Ch. 6 | Fruit Fly wins |
| 8 | [**Midterm REVIEW**](weeks/w08_midterm_review.en.html) | Ch. 1–6 | AbaBot wins |
| 9 | [SQL ① Data definition](weeks/w09_sql_ddl.en.html) | Chapter 7 | AbaBot wins |
| 10 | [SQL ② Data manipulation](weeks/w10_sql_dml.en.html) | Chapter 7 | Draw |
| 11 | [Five-step database design process](weeks/w11_database_design_process.en.html) | Chapter 8 | Fruit Fly wins |
| 12 | [Normalization](weeks/w12_normalization.en.html) | Chapter 9 | Conditional |
| 13 | [Transactions · recovery · concurrency control](weeks/w13_transaction_recovery_concurrency.en.html) | Chapter 10 | Fruit Fly wins |
| 14 | [Database application technologies](weeks/w14_database_applications.en.html) | — | AbaBot wins |
| 15 | [**Final REVIEW**](weeks/w15_final_review.en.html) | Ch. 7–10 | Draw |

Week numbers in the Notion schedule (for example, Week 10 normalization) do not match this site. The N box in each session links to the corresponding Notion page.

## Structure

```
index.html                  첫 화면 (15회차 목차, 도구 안내, 보관함)
weeks/w01~w15_*.html        회차 페이지 (단일 파일)
data/KG_00_registry.json    시리즈 지식 그래프 등록부
cover_manifest.json         표지 그림 현황 (16장 모두 반영, 2026-11-22)
assets/img/                 표지 WebP (1600·960) · src/ 원본 PNG
docs/
  COVER_PROMPTS_data_base_design.md   표지 16장 생성 지시문
  REVIEW_supoja_persona.md            수포자 기준(P1~P7)·페르소나 감사 보고서
build/
  build.py                  빌드 (python3 build/build.py)
  pages/index.py, w01~w15.py  회차별 원고
  lab.css, lab.js, kgx.js   공통 스타일·위젯·지식 색인
  minisql.js                SQL 실습실 엔진 (MariaDB 문법 일부를 흉내 냄)
  sprites/                  캐릭터 표정 (96px)
archive/database_01of04/    이전 판 (보관, 더 이상 고치지 않음)
```

## Build

```bash
python3 build/build.py
```

After editing `build/pages/wNN.py`, run the build to regenerate `weeks/`, `index.html`, `data/`, and `cover_manifest.json`.

## About the SQL lab

The lab is not a real MariaDB. It is a small engine that imitates the syntax needed for this course (CREATE·ALTER·DROP, constraints, SELECT·JOIN·GROUP BY·subqueries, views, transactions).
Error messages follow MariaDB's error numbers, but indexes (`CREATE INDEX`, `EXPLAIN`) and real privileges (GRANT·REVOKE) are not supported.
Before assignments or exams, run your queries once more on a real MariaDB (installation: see the Week 1 guide).

## Previous repository

This repository absorbed [adminmrobo/database_01of04](https://github.com/adminmrobo/database_01of04) ("Database Design — Night Lab", Weeks 1–4).
Files and commit history from the previous version are kept in `archive/database_01of04/` and are no longer edited.

---

<a id="zh"></a>

# 数据库设计研究室 — 第15次讲解

这是把江南大学《数据库设计》（2025 学年第 2 学期）课程按每次讲课做成**研究室讲解页面**的网站。
博士、助手 Haru、果蝇研究员、算盘宝每次用 4 格阶梯讲解概念，并通过果蝇与算盘宝的对决展示判断标准。
SQL 实践直接在浏览器内的**实验室（模拟 MariaDB 的引擎）**中运行 Notion 实践页面的示例，无需安装。

- **作者** 安相善（M-Robo 公司 CEO）
- **教材** 金妍熙，《数据库概论》（第 3 版），Hanbit Academy — 出版年份待核实
- **Notion 课程页面** https://mrobo2016.notion.site/2025-2-1ab17a4520ed81cd9040dbae826a48ad
- **许可** CC BY-NC 4.0（非商业使用，需署名）

## 语言

本系列有韩语原版和 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言受支持，会切换到该语言版本。通过翻译版网址进入则直接打开。
- 在网址末尾加上 `?lang=en` 等即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/data_base_design/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/data_base_design/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/data_base_design/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/data_base_design/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/data_base_design/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/data_base_design/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/data_base_design/index.vi.html) |
<!-- /i18n:langtable -->

## 查看

- 首页 — https://adminmrobo.github.io/data_base_design/（开启 GitHub Pages 后）
- 如果下载了文件，用浏览器打开 `index.html` 即可。每个页面的 CSS、JS 和图片都包含在同一文件中。

## 第15讲

| 次 | 页面 | 教材 | 对决 |
|---|---|---|---|
| 1 | [课程使用说明](weeks/w01_course_guide.zh.html) | — | 果蝇胜 |
| 2 | [数据与数据库](weeks/w02_data_and_database.zh.html) | 第1章 | 算盘宝胜 |
| 3 | [DBMS](weeks/w03_dbms.zh.html) | 第2章 | 有条件 |
| 4 | [数据库系统](weeks/w04_database_system.zh.html) | 第3章 | 算盘宝失格 |
| 5 | [数据建模 (E-R)](weeks/w05_er_modeling.zh.html) | 第4章 | 果蝇胜 |
| 6 | [关系数据模型](weeks/w06_relational_model.zh.html) | 第5章 | 平局 |
| 7 | [关系数据运算](weeks/w07_relational_operations.zh.html) | 第6章 | 果蝇胜 |
| 8 | [**期中 REVIEW**](weeks/w08_midterm_review.zh.html) | 第1~6章 | 算盘宝胜 |
| 9 | [SQL ① 数据定义](weeks/w09_sql_ddl.zh.html) | 第7章 | 算盘宝胜 |
| 10 | [SQL ② 数据操作](weeks/w10_sql_dml.zh.html) | 第7章 | 平局 |
| 11 | [数据库设计五阶段](weeks/w11_database_design_process.zh.html) | 第8章 | 果蝇胜 |
| 12 | [规范化](weeks/w12_normalization.zh.html) | 第9章 | 有条件 |
| 13 | [事务 · 恢复 · 并发控制](weeks/w13_transaction_recovery_concurrency.zh.html) | 第10章 | 果蝇胜 |
| 14 | [数据库应用技术](weeks/w14_database_applications.zh.html) | — | 算盘宝胜 |
| 15 | [**期末 REVIEW**](weeks/w15_final_review.zh.html) | 第7~10章 | 平局 |

Notion 日程表中的周次编号（例如第10周 规范化）与本网站不同。每次课的 N 方框指向对应的 Notion 页面。

## 结构

```
index.html                  첫 화면 (15회차 목차, 도구 안내, 보관함)
weeks/w01~w15_*.html        회차 페이지 (단일 파일)
data/KG_00_registry.json    시리즈 지식 그래프 등록부
cover_manifest.json         표지 그림 현황 (16장 모두 반영, 2026-11-22)
assets/img/                 표지 WebP (1600·960) · src/ 원본 PNG
docs/
  COVER_PROMPTS_data_base_design.md   표지 16장 생성 지시문
  REVIEW_supoja_persona.md            수포자 기준(P1~P7)·페르소나 감사 보고서
build/
  build.py                  빌드 (python3 build/build.py)
  pages/index.py, w01~w15.py  회차별 원고
  lab.css, lab.js, kgx.js   공통 스타일·위젯·지식 색인
  minisql.js                SQL 실습실 엔진 (MariaDB 문법 일부를 흉내 냄)
  sprites/                  캐릭터 표정 (96px)
archive/database_01of04/    이전 판 (보관, 더 이상 고치지 않음)
```

## 构建

```bash
python3 build/build.py
```

修改 `build/pages/wNN.py` 后运行，将重新生成 `weeks/`、`index.html`、`data/` 和 `cover_manifest.json`。

## 关于 SQL 实验室

实验室不是真正的 MariaDB，而是模拟本课程所需语法（CREATE·ALTER·DROP、约束条件、SELECT·JOIN·GROUP BY·子查询、视图、事务）的小型引擎。
错误信息遵循 MariaDB 的错误编号，但不支持索引（`CREATE INDEX`、`EXPLAIN`）和实际权限（GRANT·REVOKE）。
作业或考试前，请在真实的 MariaDB 中再运行一次（安装方法见第1周说明）。

## 之前的仓库

本仓库已合并 [adminmrobo/database_01of04](https://github.com/adminmrobo/database_01of04)（「数据库设计 — 夜间研究室」，第1~4周）。
旧版本的文件与提交记录保存在 `archive/database_01of04/` 中，不再修改。

---

<a id="ja"></a>

# データベース設計研究室 — 第15回解説

江南大学「データベース設計」（2025年2学期）の講義を回ごとの**研究室解説ページ**にしたサイトです。
博士・助手のハル・ショウジョウバエ研究員・アバボットが回ごとに概念を4マスのはしごで解き、ショウジョウバエとアバボットの対決で判断基準を示します。
SQL実習はNotionの実習ページの例題を、**インストール不要のブラウザ内実習室（MariaDB風エンジン）**でそのまま実行できます。

- **著者** アン・サンソン（(株)M-Robo 代表）
- **教材** キム・ヨンヒ『データベース概論』（第3版）、ハンビット・アカデミー — 出版年は要確認
- **Notion講義ページ** https://mrobo2016.notion.site/2025-2-1ab17a4520ed81cd9040dbae826a48ad
- **ライセンス** CC BY-NC 4.0（非営利利用、出典表示）

## 言語

このシリーズは韓国語の原本と外国語版6つで見ることができます。

- 選び方：画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて来ると、ブラウザの言語が対応言語の場合、その言語版に移ります。翻訳版のアドレスで来た場合はそのまま開きます。
- アドレスの最後に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐに見る |
|---|---|---|
| 한국어 | `index.html` | [すぐに見る](https://adminmrobo.github.io/data_base_design/index.html) |
| English | `index.en.html` | [すぐに見る](https://adminmrobo.github.io/data_base_design/index.en.html) |
| 中文 | `index.zh.html` | [すぐに見る](https://adminmrobo.github.io/data_base_design/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐに見る](https://adminmrobo.github.io/data_base_design/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐに見る](https://adminmrobo.github.io/data_base_design/index.uz.html) |
| Русский | `index.ru.html` | [すぐに見る](https://adminmrobo.github.io/data_base_design/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐに見る](https://adminmrobo.github.io/data_base_design/index.vi.html) |
<!-- /i18n:langtable -->

## 表示

- トップ画面 — https://adminmrobo.github.io/data_base_design/（GitHub Pagesを有効にした後）
- ファイルをダウンロードした場合は `index.html` をブラウザで開けばOKです。各ページのCSS・JS・図は1つのファイルに入っています。

## 第15回

| 回 | ページ | 教科書 | 対決 |
|---|---|---|---|
| 1 | [科目の利用説明書](weeks/w01_course_guide.ja.html) | — | ショウジョウバエの勝ち |
| 2 | [データとデータベース](weeks/w02_data_and_database.ja.html) | 1章 | アバボットの勝ち |
| 3 | [DBMS](weeks/w03_dbms.ja.html) | 2章 | 条件付き |
| 4 | [データベースシステム](weeks/w04_database_system.ja.html) | 3章 | アバボット失格 |
| 5 | [データモデリング (E-R)](weeks/w05_er_modeling.ja.html) | 4章 | ショウジョウバエの勝ち |
| 6 | [関係データモデル](weeks/w06_relational_model.ja.html) | 5章 | 引き分け |
| 7 | [関係データ演算](weeks/w07_relational_operations.ja.html) | 6章 | ショウジョウバエの勝ち |
| 8 | [**中間REVIEW**](weeks/w08_midterm_review.ja.html) | 1〜6章 | アバボットの勝ち |
| 9 | [SQL① データ定義](weeks/w09_sql_ddl.ja.html) | 7章 | アバボットの勝ち |
| 10 | [SQL② データ操作](weeks/w10_sql_dml.ja.html) | 7章 | 引き分け |
| 11 | [データベース設計 5段階](weeks/w11_database_design_process.ja.html) | 8章 | ショウジョウバエの勝ち |
| 12 | [正規化](weeks/w12_normalization.ja.html) | 9章 | 条件付き |
| 13 | [トランザクション・回復・並行制御](weeks/w13_transaction_recovery_concurrency.ja.html) | 10章 | ショウジョウバエの勝ち |
| 14 | [データベース応用技術](weeks/w14_database_applications.ja.html) | — | アバボットの勝ち |
| 15 | [**期末REVIEW**](weeks/w15_final_review.ja.html) | 7〜10章 | 引き分け |

Notionの日程表の週番号（例：10週目 正規化）はこのサイトとは異なります。各回のNマスが該当するNotionページを指しています。

## 構成

```
index.html                  첫 화면 (15회차 목차, 도구 안내, 보관함)
weeks/w01~w15_*.html        회차 페이지 (단일 파일)
data/KG_00_registry.json    시리즈 지식 그래프 등록부
cover_manifest.json         표지 그림 현황 (16장 모두 반영, 2026-11-22)
assets/img/                 표지 WebP (1600·960) · src/ 원본 PNG
docs/
  COVER_PROMPTS_data_base_design.md   표지 16장 생성 지시문
  REVIEW_supoja_persona.md            수포자 기준(P1~P7)·페르소나 감사 보고서
build/
  build.py                  빌드 (python3 build/build.py)
  pages/index.py, w01~w15.py  회차별 원고
  lab.css, lab.js, kgx.js   공통 스타일·위젯·지식 색인
  minisql.js                SQL 실습실 엔진 (MariaDB 문법 일부를 흉내 냄)
  sprites/                  캐릭터 표정 (96px)
archive/database_01of04/    이전 판 (보관, 더 이상 고치지 않음)
```

## ビルド

```bash
python3 build/build.py
```

`build/pages/wNN.py` を直してから実行すると、`weeks/`・`index.html`・`data/`・`cover_manifest.json` が作り直されます。

## SQL実習室について

実習室は実際のMariaDBではなく、この講義に必要な文法（CREATE・ALTER・DROP、制約、SELECT・JOIN・GROUP BY・副問い合わせ、ビュー、トランザクション）を真似た小さなエンジンです。
エラーメッセージはMariaDBのエラー番号に従いますが、索引（`CREATE INDEX`・`EXPLAIN`）と実際の権限（GRANT・REVOKE）には対応していません。
課題・試験の前には、実際のMariaDBでもう一度実行してみてください（インストール：1週目の案内）。

## 以前のリポジトリ

このリポジトリは [adminmrobo/database_01of04](https://github.com/adminmrobo/database_01of04)（「データベース設計 — 夜間研究室」、1〜4週）を取り込みました。
以前の版のファイルとコミット履歴は `archive/database_01of04/` に保管しており、これ以上は修正しません。

---

<a id="uz"></a>

# Ma'lumotlar bazasi loyihalash laboratoriyasi — 15-dars sharhi

Kangnam universiteti «Ma'lumotlar bazasini loyihalash» (2025-yil 2-semestr) kursi har bir dars uchun **laboratoriya sharhi sahifasi** sifatida tayyorlangan sayt.
Doktor, yordamchi Haru, Meva pashshasi tadqiqotchisi va AbaBot har darsda tushunchani 4 pog'onali zinapoyada yechadi va Fruit fly bilan AbaBot bellashuvi orqali mezonni ko'rsatadi.
SQL mashqlari Notion mashq sahifasidagi misollarni **o'rnatishsiz brauzerdagi mashq xonasida (MariaDB'ga o'xshash mexanizm)** bevosita ishga tushiradi.

- **Muallif** Ahn Sangsun (M-Robo kompaniyasi rahbari)
- **Darslik** Kim Yonhi, «Ma'lumotlar bazasi asoslari» (3-nashr), Hanbit Academy — nashr yili tekshirilishi kerak
- **Notion kurs sahifasi** https://mrobo2016.notion.site/2025-2-1ab17a4520ed81cd9040dbae826a48ad
- **Litsenziya** CC BY-NC 4.0 (tijoriy bo'lmagan foydalanish, manbani ko'rsatish)

## Tillar

Bu seriya koreyscha asl nusxa va 6 ta chet tilidagi nusxa bilan o'qilishi mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro'yxatidan yoki o'ng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreyscha sahifaga birinchi kirganingizda, brauzer tili qo'llab-quvvatlanadigan bo'lsa, o'sha tildagi nusxaga o'tadi. Tarjima manzili orqali kirsangiz, o'sha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shsangiz, o'sha tilda to'g'ridan-to'g'ri ochiladi.
- Tilli nusxa fayli `nom.til_kodi.html` ko'rinishida bo'ladi.

<!-- i18n:langtable -->
| Tillar | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/data_base_design/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/data_base_design/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/data_base_design/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/data_base_design/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/data_base_design/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/data_base_design/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/data_base_design/index.vi.html) |
<!-- /i18n:langtable -->

## Ko'rish

- Bosh sahifa — https://adminmrobo.github.io/data_base_design/index.uz.html (GitHub Pages yoqilgandan keyin)
- Fayllarni yuklab olgan bo'lsangiz, `index.html` faylini brauzerda oching. Har bir sahifada CSS, JS va rasmlar bitta faylga joylashgan.

## 15-dars

| Dars | Sahifa | Darslik | Bellashuv |
|---|---|---|---|
| 1 | [Kurs qo'llanmasi](weeks/w01_course_guide.uz.html) | — | Fruit fly g'olib |
| 2 | [Ma'lumotlar va ma'lumotlar bazasi](weeks/w02_data_and_database.uz.html) | 1-bob | AbaBot g'olib |
| 3 | [DBMS](weeks/w03_dbms.uz.html) | 2-bob | Shartli |
| 4 | [Ma'lumotlar bazasi tizimi](weeks/w04_database_system.uz.html) | 3-bob | AbaBot diskvalifikatsiya |
| 5 | [Ma'lumotlar modellashtirish (E-R)](weeks/w05_er_modeling.uz.html) | 4-bob | Fruit fly g'olib |
| 6 | [Munosabatli ma'lumotlar modeli](weeks/w06_relational_model.uz.html) | 5-bob | Durrang |
| 7 | [Munosabatli ma'lumotlar amallari](weeks/w07_relational_operations.uz.html) | 6-bob | Fruit fly g'olib |
| 8 | [**Oraliq TAKRORI**](weeks/w08_midterm_review.uz.html) | 1–6-boblar | AbaBot g'olib |
| 9 | [SQL ① Ma'lumotlarni aniqlash](weeks/w09_sql_ddl.uz.html) | 7-bob | AbaBot g'olib |
| 10 | [SQL ② Ma'lumotlar bilan ishlash](weeks/w10_sql_dml.uz.html) | 7-bob | Durrang |
| 11 | [Ma'lumotlar bazasini loyihalash 5 bosqich](weeks/w11_database_design_process.uz.html) | 8-bob | Fruit fly g'olib |
| 12 | [Normallashtirish](weeks/w12_normalization.uz.html) | 9-bob | Shartli |
| 13 | [Tranzaksiya · tiklash · parallel boshqarish](weeks/w13_transaction_recovery_concurrency.uz.html) | 10-bob | Fruit fly g'olib |
| 14 | [Ma'lumotlar bazasi ilovalari texnologiyalari](weeks/w14_database_applications.uz.html) | — | AbaBot g'olib |
| 15 | [**Yakuniy TAKRORI**](weeks/w15_final_review.uz.html) | 7–10-boblar | Durrang |

Notion jadvalidagi hafta raqamlari (masalan, 10-hafta normallashtirish) bu saytdan farq qiladi. Har bir dars N katagi tegishli Notion sahifasiga olib boradi.

## Tuzilma

```
index.html                  첫 화면 (15회차 목차, 도구 안내, 보관함)
weeks/w01~w15_*.html        회차 페이지 (단일 파일)
data/KG_00_registry.json    시리즈 지식 그래프 등록부
cover_manifest.json         표지 그림 현황 (16장 모두 반영, 2026-11-22)
assets/img/                 표지 WebP (1600·960) · src/ 원본 PNG
docs/
  COVER_PROMPTS_data_base_design.md   표지 16장 생성 지시문
  REVIEW_supoja_persona.md            수포자 기준(P1~P7)·페르소나 감사 보고서
build/
  build.py                  빌드 (python3 build/build.py)
  pages/index.py, w01~w15.py  회차별 원고
  lab.css, lab.js, kgx.js   공통 스타일·위젯·지식 색인
  minisql.js                SQL 실습실 엔진 (MariaDB 문법 일부를 흉내 냄)
  sprites/                  캐릭터 표정 (96px)
archive/database_01of04/    이전 판 (보관, 더 이상 고치지 않음)
```

## Yig'ish

```bash
python3 build/build.py
```

`build/pages/wNN.py` faylini o'zgartirib ishga tushirsangiz, `weeks/`, `index.html`, `data/` va `cover_manifest.json` qayta yaratiladi.

## SQL mashq xonasi haqida

Mashq xonasi haqiqiy MariaDB emas, balki bu kurs uchun kerakli sintaksisni (CREATE·ALTER·DROP, cheklovlar, SELECT·JOIN·GROUP BY·ichki so'rov, ko'rinish, tranzaksiya) taqlid qiluvchi kichik mexanizm.
Xato xabarlari MariaDB xato raqamlariga mos, lekin indekslar (`CREATE INDEX`, `EXPLAIN`) va haqiqiy huquqlar (GRANT·REVOKE) qo'llab-quvvatlanmaydi.
Vazifa va imtihondan oldin haqiqiy MariaDB'da bir marta ham sinab ko'ring (o'rnatish: 1-hafta yo'riqnomasi).

## Oldingi repozitoriy

Bu repozitoriy [adminmrobo/database_01of04](https://github.com/adminmrobo/database_01of04) («Ma'lumotlar bazasini loyihalash — kechki laboratoriya», 1–4-haftalar) ni o'z ichiga oldi.
Oldingi nusxaning fayllari va commit tarixi `archive/database_01of04/` da saqlanadi va endi o'zgartirilmaydi.

---

<a id="ru"></a>

# Лаборатория проектирования баз данных — разбор 15-го занятия

Сайт с разбором занятий курса «Проектирование баз данных» (Ганнамский университет, осень 2025) в виде **страниц лаборатории** по каждому занятию.
Доктор, ассистентка Хару, Исследователь-дрозофила и АбаБот на каждом занятии разбирают понятие по четырёхклеточной лестнице и показывают критерии через поединок дрозофилы и АбаБота.
Практика SQL: примеры из страниц занятий Notion запускаются **прямо в браузере, в учебной среде (имитация MariaDB)**, без установки.

- **Автор** Ан Сансун (генеральный директор M-Robo)
- **Учебник** Ким Ёнхи, «Введение в базы данных» (3-е изд.), Hanbit Academy — год издания требует проверки
- **Страница курса в Notion** https://mrobo2016.notion.site/2025-2-1ab17a4520ed81cd9040dbae826a48ad
- **Лицензия** CC BY-NC 4.0 (некоммерческое использование, с указанием авторства)

## Языки

Эта серия доступна на корейском оригинале и на 6 иностранных языках.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбор запоминается в браузере.
- Автоматический переход: при первом входе на корейскую страницу, если язык браузера поддерживается, страница откроется в этом языке. Если вы открыли адрес перевода, он откроется как есть.
- Можно дописать к адресу, например `?lang=en`, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Языки | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/data_base_design/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/data_base_design/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/data_base_design/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/data_base_design/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/data_base_design/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/data_base_design/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/data_base_design/index.vi.html) |
<!-- /i18n:langtable -->

## Открыть

- Главная страница — https://adminmrobo.github.io/data_base_design/index.ru.html (после включения GitHub Pages)
- Если вы скачали файлы, откройте `index.html` в браузере. CSS, JS и изображения каждой страницы находятся в одном файле.

## 15 занятий

| Занятие | Страница | Учебник | Поединок |
|---|---|---|---|
| 1 | [Руководство по курсу](weeks/w01_course_guide.ru.html) | — | Победила дрозофила |
| 2 | [Данные и базы данных](weeks/w02_data_and_database.ru.html) | Глава 1 | Победил АбаБот |
| 3 | [DBMS](weeks/w03_dbms.ru.html) | Глава 2 | С условием |
| 4 | [Система баз данных](weeks/w04_database_system.ru.html) | Глава 3 | АбаБот дисквалифицирован |
| 5 | [Моделирование данных (E-R)](weeks/w05_er_modeling.ru.html) | Глава 4 | Победила дрозофила |
| 6 | [Реляционная модель данных](weeks/w06_relational_model.ru.html) | Глава 5 | Ничья |
| 7 | [Реляционные операции](weeks/w07_relational_operations.ru.html) | Глава 6 | Победила дрозофила |
| 8 | [**ПОВТОРЕНИЕ к середине семестра**](weeks/w08_midterm_review.ru.html) | Главы 1–6 | Победил АбаБот |
| 9 | [SQL ① Определение данных](weeks/w09_sql_ddl.ru.html) | Глава 7 | Победил АбаБот |
| 10 | [SQL ② Манипулирование данными](weeks/w10_sql_dml.ru.html) | Глава 7 | Ничья |
| 11 | [Пять этапов проектирования БД](weeks/w11_database_design_process.ru.html) | Глава 8 | Победила дрозофила |
| 12 | [Нормализация](weeks/w12_normalization.ru.html) | Глава 9 | С условием |
| 13 | [Транзакции · восстановление · управление конкурентным доступом](weeks/w13_transaction_recovery_concurrency.ru.html) | Глава 10 | Победила дрозофила |
| 14 | [Прикладные технологии баз данных](weeks/w14_database_applications.ru.html) | — | Победил АбаБот |
| 15 | [**ПОВТОРЕНИЕ к экзамену**](weeks/w15_final_review.ru.html) | Главы 7–10 | Ничья |

Номера недель в расписании Notion (например, «10-я неделя — нормализация») не совпадают с этим сайтом. Блок N в каждом занятии ведёт на соответствующую страницу Notion.

## Структура

```
index.html                  첫 화면 (15회차 목차, 도구 안내, 보관함)
weeks/w01~w15_*.html        회차 페이지 (단일 파일)
data/KG_00_registry.json    시리즈 지식 그래프 등록부
cover_manifest.json         표지 그림 현황 (16장 모두 반영, 2026-11-22)
assets/img/                 표지 WebP (1600·960) · src/ 원본 PNG
docs/
  COVER_PROMPTS_data_base_design.md   표지 16장 생성 지시문
  REVIEW_supoja_persona.md            수포자 기준(P1~P7)·페르소나 감사 보고서
build/
  build.py                  빌드 (python3 build/build.py)
  pages/index.py, w01~w15.py  회차별 원고
  lab.css, lab.js, kgx.js   공통 스타일·위젯·지식 색인
  minisql.js                SQL 실습실 엔진 (MariaDB 문법 일부를 흉내 냄)
  sprites/                  캐릭터 표정 (96px)
archive/database_01of04/    이전 판 (보관, 더 이상 고치지 않음)
```

## Сборка

```bash
python3 build/build.py
```

После изменения `build/pages/wNN.py` запустите сборку: пересоздадутся `weeks/`, `index.html`, `data/` и `cover_manifest.json`.

## О среде SQL

Среда — не настоящий MariaDB, а небольшой движок, имитирующий синтаксис курса (CREATE·ALTER·DROP, ограничения, SELECT·JOIN·GROUP BY·подзапросы, представления, транзакции).
Сообщения об ошибках следуют номерам ошибок MariaDB, но индексы (`CREATE INDEX`, `EXPLAIN`) и реальные права доступа (GRANT·REVOKE) не поддерживаются.
Перед заданиями и экзаменом проверьте запросы ещё раз в настоящем MariaDB (установка — инструкция 1-й недели).

## Предыдущий репозиторий

Этот репозиторий объединил [adminmrobo/database_01of04](https://github.com/adminmrobo/database_01of04) («Лаборатория проектирования баз данных — вечерний класс», занятия 1–4).
Файлы и история коммитов прежней версии хранятся в `archive/database_01of04/` и больше не редактируются.

---

<a id="vi"></a>

# Phòng thí nghiệm Thiết kế Cơ sở dữ liệu — Giải thích buổi 15

Trang web biến bài giảng «Thiết kế cơ sở dữ liệu» (Đại học Gangnam, học kỳ 2 năm 2025) thành **trang giải thích phòng thí nghiệm** theo từng buổi.
Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm và AbaBot giải khái niệm qua thang 4 bậc trong mỗi buổi, và qua trận đối đầu Ruồi giấm với AbaBot cho thấy tiêu chí đánh giá.
Bài thực hành SQL chạy ngay trên **phòng thực hành trong trình duyệt (động cơ mô phỏng MariaDB)** với ví dụ trong trang Notion, không cần cài đặt.

- **Tác giả** Ahn Sangsun (Giám đốc điều hành M-Robo)
- **Giáo trình** Kim Yeonhui, 『Nhập môn cơ sở dữ liệu』 (ấn bản 3), Hanbit Academy — cần kiểm tra năm xuất bản
- **Trang bài giảng Notion** https://mrobo2016.notion.site/2025-2-1ab17a4520ed81cd9040dbae826a48ad
- **Giấy phép** CC BY-NC 4.0 (không dùng vì mục đích thương mại, ghi nguồn)

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 ngôn ngữ ở menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào trực tiếp địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Mở ngay |
|---|---|---|
| 한국어 | `index.html` | [Mở ngay](https://adminmrobo.github.io/data_base_design/index.html) |
| English | `index.en.html` | [Mở ngay](https://adminmrobo.github.io/data_base_design/index.en.html) |
| 中文 | `index.zh.html` | [Mở ngay](https://adminmrobo.github.io/data_base_design/index.zh.html) |
| 日本語 | `index.ja.html` | [Mở ngay](https://adminmrobo.github.io/data_base_design/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Mở ngay](https://adminmrobo.github.io/data_base_design/index.uz.html) |
| Русский | `index.ru.html` | [Mở ngay](https://adminmrobo.github.io/data_base_design/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Mở ngay](https://adminmrobo.github.io/data_base_design/index.vi.html) |
<!-- /i18n:langtable -->

## Xem

- Trang đầu — https://adminmrobo.github.io/data_base_design/index.vi.html (sau khi bật GitHub Pages)
- Nếu tải tệp về, chỉ cần mở `index.html` bằng trình duyệt. Mỗi trang đã gộp CSS·JS·hình ảnh vào một tệp.

## Buổi 15

| Buổi | Trang | Giáo trình | Đối đầu |
|---|---|---|---|
| 1 | [Hướng dẫn sử dụng môn học](weeks/w01_course_guide.vi.html) | — | Ruồi giấm thắng |
| 2 | [Dữ liệu và cơ sở dữ liệu](weeks/w02_data_and_database.vi.html) | Chương 1 | AbaBot thắng |
| 3 | [DBMS](weeks/w03_dbms.vi.html) | Chương 2 | Có điều kiện |
| 4 | [Hệ thống cơ sở dữ liệu](weeks/w04_database_system.vi.html) | Chương 3 | AbaBot bị loại |
| 5 | [Mô hình hóa dữ liệu (E-R)](weeks/w05_er_modeling.vi.html) | Chương 4 | Ruồi giấm thắng |
| 6 | [Mô hình dữ liệu quan hệ](weeks/w06_relational_model.vi.html) | Chương 5 | Hòa |
| 7 | [Phép toán dữ liệu quan hệ](weeks/w07_relational_operations.vi.html) | Chương 6 | Ruồi giấm thắng |
| 8 | [**ÔN GIỮA KỲ**](weeks/w08_midterm_review.vi.html) | Chương 1~6 | AbaBot thắng |
| 9 | [SQL ① Định nghĩa dữ liệu](weeks/w09_sql_ddl.vi.html) | Chương 7 | AbaBot thắng |
| 10 | [SQL ② Thao tác dữ liệu](weeks/w10_sql_dml.vi.html) | Chương 7 | Hòa |
| 11 | [5 bước thiết kế cơ sở dữ liệu](weeks/w11_database_design_process.vi.html) | Chương 8 | Ruồi giấm thắng |
| 12 | [Chuẩn hóa](weeks/w12_normalization.vi.html) | Chương 9 | Có điều kiện |
| 13 | [Giao dịch · phục hồi · kiểm soát đồng thời](weeks/w13_transaction_recovery_concurrency.vi.html) | Chương 10 | Ruồi giấm thắng |
| 14 | [Kỹ thuật ứng dụng cơ sở dữ liệu](weeks/w14_database_applications.vi.html) | — | AbaBot thắng |
| 15 | [**ÔN CUỐI KỲ**](weeks/w15_final_review.vi.html) | Chương 7~10 | Hòa |

Số tuần trong lịch Notion (ví dụ tuần 10 chuẩn hóa) không khớp với trang này. Ô N của mỗi buổi trỏ đến trang Notion tương ứng.

## Cấu trúc

```
index.html                  첫 화면 (15회차 목차, 도구 안내, 보관함)
weeks/w01~w15_*.html        회차 페이지 (단일 파일)
data/KG_00_registry.json    시리즈 지식 그래프 등록부
cover_manifest.json         표지 그림 현황 (16장 모두 반영, 2026-11-22)
assets/img/                 표지 WebP (1600·960) · src/ 원본 PNG
docs/
  COVER_PROMPTS_data_base_design.md   표지 16장 생성 지시문
  REVIEW_supoja_persona.md            수포자 기준(P1~P7)·페르소나 감사 보고서
build/
  build.py                  빌드 (python3 build/build.py)
  pages/index.py, w01~w15.py  회차별 원고
  lab.css, lab.js, kgx.js   공통 스타일·위젯·지식 색인
  minisql.js                SQL 실습실 엔진 (MariaDB 문법 일부를 흉내 냄)
  sprites/                  캐릭터 표정 (96px)
archive/database_01of04/    이전 판 (보관, 더 이상 고치지 않음)
```

## Build

```bash
python3 build/build.py
```

Sau khi sửa `build/pages/wNN.py` và chạy lại, `weeks/`, `index.html`, `data/`, `cover_manifest.json` sẽ được tạo lại.

## Về phòng thực hành SQL

Phòng thực hành không phải MariaDB thật mà là động cơ nhỏ mô phỏng các cú pháp cần cho môn học (CREATE·ALTER·DROP, ràng buộc, SELECT·JOIN·GROUP BY·truy vấn con, view, giao dịch).
Thông báo lỗi theo mã lỗi của MariaDB, nhưng không hỗ trợ chỉ mục (`CREATE INDEX`, `EXPLAIN`) và quyền thực tế (GRANT·REVOKE).
Trước bài tập và kỳ thi, hãy chạy thử thêm một lần trên MariaDB thật (cài đặt: hướng dẫn tuần 1).

## Kho lưu trữ trước đây

Kho này đã gộp [adminmrobo/database_01of04](https://github.com/adminmrobo/database_01of04) («Thiết kế cơ sở dữ liệu — phòng thí nghiệm ban đêm», tuần 1~4).
Tệp và lịch sử commit của bản cũ được lưu trong `archive/database_01of04/` và không còn được chỉnh sửa.

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Phòng thí nghiệm Thiết kế Cơ sở dữ liệu — Giải thích buổi 15

Trang web biến bài giảng «Thiết kế cơ sở dữ liệu» (Đại học Gangnam, học kỳ 2 năm 2025) thành **trang giải thích phòng thí nghiệm** theo từng buổi.
Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm và AbaBot giải khái niệm qua thang 4 bậc trong mỗi buổi, và qua trận đối đầu Ruồi giấm với AbaBot cho thấy tiêu chí đánh giá.
Bài thực hành SQL chạy ngay trên **phòng thực hành trong trình duyệt (động cơ mô phỏng MariaDB)** với ví dụ trong trang Notion, không cần cài đặt.

- **Tác giả** Ahn Sangsun (Giám đốc điều hành M-Robo)
- **Giáo trình** Kim Yeonhui, 『Nhập môn cơ sở dữ liệu』 (ấn bản 3), Hanbit Academy — cần kiểm tra năm xuất bản
- **Trang bài giảng Notion** https://mrobo2016.notion.site/2025-2-1ab17a4520ed81cd9040dbae826a48ad
- **Giấy phép** CC BY-NC 4.0 (không dùng vì mục đích thương mại, ghi nguồn)

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 ngôn ngữ ở menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào trực tiếp địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Mở ngay |
|---|---|---|
| 한국어 | `index.html` | [Mở ngay](https://adminmrobo.github.io/data_base_design/index.html) |
| English | `index.en.html` | [Mở ngay](https://adminmrobo.github.io/data_base_design/index.en.html) |
| 中文 | `index.zh.html` | [Mở ngay](https://adminmrobo.github.io/data_base_design/index.zh.html) |
| 日本語 | `index.ja.html` | [Mở ngay](https://adminmrobo.github.io/data_base_design/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Mở ngay](https://adminmrobo.github.io/data_base_design/index.uz.html) |
| Русский | `index.ru.html` | [Mở ngay](https://adminmrobo.github.io/data_base_design/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Mở ngay](https://adminmrobo.github.io/data_base_design/index.vi.html) |
<!-- /i18n:langtable -->

## Xem

- Trang đầu — https://adminmrobo.github.io/data_base_design/index.vi.html (sau khi bật GitHub Pages)
- Nếu tải tệp về, chỉ cần mở `index.html` bằng trình duyệt. Mỗi trang đã gộp CSS·JS·hình ảnh vào một tệp.

## Buổi 15

| Buổi | Trang | Giáo trình | Đối đầu |
|---|---|---|---|
| 1 | [Hướng dẫn sử dụng môn học](weeks/w01_course_guide.vi.html) | — | Ruồi giấm thắng |
| 2 | [Dữ liệu và cơ sở dữ liệu](weeks/w02_data_and_database.vi.html) | Chương 1 | AbaBot thắng |
| 3 | [DBMS](weeks/w03_dbms.vi.html) | Chương 2 | Có điều kiện |
| 4 | [Hệ thống cơ sở dữ liệu](weeks/w04_database_system.vi.html) | Chương 3 | AbaBot bị loại |
| 5 | [Mô hình hóa dữ liệu (E-R)](weeks/w05_er_modeling.vi.html) | Chương 4 | Ruồi giấm thắng |
| 6 | [Mô hình dữ liệu quan hệ](weeks/w06_relational_model.vi.html) | Chương 5 | Hòa |
| 7 | [Phép toán dữ liệu quan hệ](weeks/w07_relational_operations.vi.html) | Chương 6 | Ruồi giấm thắng |
| 8 | [**ÔN GIỮA KỲ**](weeks/w08_midterm_review.vi.html) | Chương 1~6 | AbaBot thắng |
| 9 | [SQL ① Định nghĩa dữ liệu](weeks/w09_sql_ddl.vi.html) | Chương 7 | AbaBot thắng |
| 10 | [SQL ② Thao tác dữ liệu](weeks/w10_sql_dml.vi.html) | Chương 7 | Hòa |
| 11 | [5 bước thiết kế cơ sở dữ liệu](weeks/w11_database_design_process.vi.html) | Chương 8 | Ruồi giấm thắng |
| 12 | [Chuẩn hóa](weeks/w12_normalization.vi.html) | Chương 9 | Có điều kiện |
| 13 | [Giao dịch · phục hồi · kiểm soát đồng thời](weeks/w13_transaction_recovery_concurrency.vi.html) | Chương 10 | Ruồi giấm thắng |
| 14 | [Kỹ thuật ứng dụng cơ sở dữ liệu](weeks/w14_database_applications.vi.html) | — | AbaBot thắng |
| 15 | [**ÔN CUỐI KỲ**](weeks/w15_final_review.vi.html) | Chương 7~10 | Hòa |

Số tuần trong lịch Notion (ví dụ tuần 10 chuẩn hóa) không khớp với trang này. Ô N của mỗi buổi trỏ đến trang Notion tương ứng.

## Cấu trúc

```
index.html                  첫 화면 (15회차 목차, 도구 안내, 보관함)
weeks/w01~w15_*.html        회차 페이지 (단일 파일)
data/KG_00_registry.json    시리즈 지식 그래프 등록부
cover_manifest.json         표지 그림 현황 (16장 모두 반영, 2026-11-22)
assets/img/                 표지 WebP (1600·960) · src/ 원본 PNG
docs/
  COVER_PROMPTS_data_base_design.md   표지 16장 생성 지시문
  REVIEW_supoja_persona.md            수포자 기준(P1~P7)·페르소나 감사 보고서
build/
  build.py                  빌드 (python3 build/build.py)
  pages/index.py, w01~w15.py  회차별 원고
  lab.css, lab.js, kgx.js   공통 스타일·위젯·지식 색인
  minisql.js                SQL 실습실 엔진 (MariaDB 문법 일부를 흉내 냄)
  sprites/                  캐릭터 표정 (96px)
archive/database_01of04/    이전 판 (보관, 더 이상 고치지 않음)
```

## Build

```bash
python3 build/build.py
```

Sau khi sửa `build/pages/wNN.py` và chạy lại, `weeks/`, `index.html`, `data/`, `cover_manifest.json` sẽ được tạo lại.

## Về phòng thực hành SQL

Phòng thực hành không phải MariaDB thật mà là động cơ nhỏ mô phỏng các cú pháp cần cho môn học (CREATE·ALTER·DROP, ràng buộc, SELECT·JOIN·GROUP BY·truy vấn con, view, giao dịch).
Thông báo lỗi theo mã lỗi của MariaDB, nhưng không hỗ trợ chỉ mục (`CREATE INDEX`, `EXPLAIN`) và quyền thực tế (GRANT·REVOKE).
Trước bài tập và kỳ thi, hãy chạy thử thêm một lần trên MariaDB thật (cài đặt: hướng dẫn tuần 1).

## Kho lưu trữ trước đây

Kho này đã gộp [adminmrobo/database_01of04](https://github.com/adminmrobo/database_01of04) («Thiết kế cơ sở dữ liệu — phòng thí nghiệm ban đêm», tuần 1~4).
Tệp và lịch sử commit của bản cũ được lưu trong `archive/database_01of04/` và không còn được chỉnh sửa.

---

<a id="en"></a>

# Database Design Lab — Session 15 Commentary

This site turns the lectures of Gangnam University's "Database Design" (Fall 2025) into a **lab commentary page** for each session.
Doctor, assistant Haru, the Fruit Fly Researcher, and AbaBot explain each concept over a four-step ladder, and a Fruit Fly vs. AbaBot showdown shows the criteria for judgment.
SQL exercises from the Notion practice pages run **directly in the in-browser SQL lab (a MariaDB-like engine)** with no installation.

- **Author** Ahn Sangsun (CEO, M-Robo Inc.)
- **Textbook** Kim Yeonhee, *Introduction to Database* (3rd ed.), Hanbit Academy — publication year needs checking
- **Notion lecture page** https://mrobo2016.notion.site/2025-2-1ab17a4520ed81cd9040dbae826a48ad
- **License** CC BY-NC 4.0 (non-commercial use, attribution required)

## Languages

This series is available in the Korean original and six translations.

- To choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to a Korean page, if your browser language is supported, the page moves to that language version. Opening a translated address keeps that version.
- Append `?lang=en` (for example) to the address to open that language directly.
- Language files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/data_base_design/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/data_base_design/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/data_base_design/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/data_base_design/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/data_base_design/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/data_base_design/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/data_base_design/index.vi.html) |
<!-- /i18n:langtable -->

## Viewing

- Home page — https://adminmrobo.github.io/data_base_design/index.en.html (after enabling GitHub Pages)
- If you downloaded the files, open `index.html` in a browser. Each page includes its CSS, JS, and figures in a single file.

## Week 15

| Session | Page | Textbook | Showdown |
|---|---|---|---|
| 1 | [Course user guide](weeks/w01_course_guide.en.html) | — | Fruit Fly wins |
| 2 | [Data and databases](weeks/w02_data_and_database.en.html) | Ch. 1 | AbaBot wins |
| 3 | [DBMS](weeks/w03_dbms.en.html) | Ch. 2 | Conditional |
| 4 | [Database systems](weeks/w04_database_system.en.html) | Ch. 3 | AbaBot disqualified |
| 5 | [Data modeling (E-R)](weeks/w05_er_modeling.en.html) | Ch. 4 | Fruit Fly wins |
| 6 | [Relational data model](weeks/w06_relational_model.en.html) | Ch. 5 | Draw |
| 7 | [Relational operations](weeks/w07_relational_operations.en.html) | Ch. 6 | Fruit Fly wins |
| 8 | [**Midterm REVIEW**](weeks/w08_midterm_review.en.html) | Ch. 1–6 | AbaBot wins |
| 9 | [SQL ① Data definition](weeks/w09_sql_ddl.en.html) | Chapter 7 | AbaBot wins |
| 10 | [SQL ② Data manipulation](weeks/w10_sql_dml.en.html) | Chapter 7 | Draw |
| 11 | [Five-step database design process](weeks/w11_database_design_process.en.html) | Chapter 8 | Fruit Fly wins |
| 12 | [Normalization](weeks/w12_normalization.en.html) | Chapter 9 | Conditional |
| 13 | [Transactions · recovery · concurrency control](weeks/w13_transaction_recovery_concurrency.en.html) | Chapter 10 | Fruit Fly wins |
| 14 | [Database application technologies](weeks/w14_database_applications.en.html) | — | AbaBot wins |
| 15 | [**Final REVIEW**](weeks/w15_final_review.en.html) | Ch. 7–10 | Draw |

Week numbers in the Notion schedule (for example, Week 10 normalization) do not match this site. The N box in each session links to the corresponding Notion page.

## Structure

```
index.html                  첫 화면 (15회차 목차, 도구 안내, 보관함)
weeks/w01~w15_*.html        회차 페이지 (단일 파일)
data/KG_00_registry.json    시리즈 지식 그래프 등록부
cover_manifest.json         표지 그림 현황 (16장 모두 반영, 2026-11-22)
assets/img/                 표지 WebP (1600·960) · src/ 원본 PNG
docs/
  COVER_PROMPTS_data_base_design.md   표지 16장 생성 지시문
  REVIEW_supoja_persona.md            수포자 기준(P1~P7)·페르소나 감사 보고서
build/
  build.py                  빌드 (python3 build/build.py)
  pages/index.py, w01~w15.py  회차별 원고
  lab.css, lab.js, kgx.js   공통 스타일·위젯·지식 색인
  minisql.js                SQL 실습실 엔진 (MariaDB 문법 일부를 흉내 냄)
  sprites/                  캐릭터 표정 (96px)
archive/database_01of04/    이전 판 (보관, 더 이상 고치지 않음)
```

## Build

```bash
python3 build/build.py
```

After editing `build/pages/wNN.py`, run the build to regenerate `weeks/`, `index.html`, `data/`, and `cover_manifest.json`.

## About the SQL lab

The lab is not a real MariaDB. It is a small engine that imitates the syntax needed for this course (CREATE·ALTER·DROP, constraints, SELECT·JOIN·GROUP BY·subqueries, views, transactions).
Error messages follow MariaDB's error numbers, but indexes (`CREATE INDEX`, `EXPLAIN`) and real privileges (GRANT·REVOKE) are not supported.
Before assignments or exams, run your queries once more on a real MariaDB (installation: see the Week 1 guide).

## Previous repository

This repository absorbed [adminmrobo/database_01of04](https://github.com/adminmrobo/database_01of04) ("Database Design — Night Lab", Weeks 1–4).
Files and commit history from the previous version are kept in `archive/database_01of04/` and are no longer edited.

---

<a id="zh"></a>

# 数据库设计研究室 — 第15次讲解

这是把江南大学《数据库设计》（2025 学年第 2 学期）课程按每次讲课做成**研究室讲解页面**的网站。
博士、助手 Haru、果蝇研究员、算盘宝每次用 4 格阶梯讲解概念，并通过果蝇与算盘宝的对决展示判断标准。
SQL 实践直接在浏览器内的**实验室（模拟 MariaDB 的引擎）**中运行 Notion 实践页面的示例，无需安装。

- **作者** 安相善（M-Robo 公司 CEO）
- **教材** 金妍熙，《数据库概论》（第 3 版），Hanbit Academy — 出版年份待核实
- **Notion 课程页面** https://mrobo2016.notion.site/2025-2-1ab17a4520ed81cd9040dbae826a48ad
- **许可** CC BY-NC 4.0（非商业使用，需署名）

## 语言

本系列有韩语原版和 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言受支持，会切换到该语言版本。通过翻译版网址进入则直接打开。
- 在网址末尾加上 `?lang=en` 等即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/data_base_design/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/data_base_design/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/data_base_design/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/data_base_design/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/data_base_design/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/data_base_design/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/data_base_design/index.vi.html) |
<!-- /i18n:langtable -->

## 查看

- 首页 — https://adminmrobo.github.io/data_base_design/（开启 GitHub Pages 后）
- 如果下载了文件，用浏览器打开 `index.html` 即可。每个页面的 CSS、JS 和图片都包含在同一文件中。

## 第15讲

| 次 | 页面 | 教材 | 对决 |
|---|---|---|---|
| 1 | [课程使用说明](weeks/w01_course_guide.zh.html) | — | 果蝇胜 |
| 2 | [数据与数据库](weeks/w02_data_and_database.zh.html) | 第1章 | 算盘宝胜 |
| 3 | [DBMS](weeks/w03_dbms.zh.html) | 第2章 | 有条件 |
| 4 | [数据库系统](weeks/w04_database_system.zh.html) | 第3章 | 算盘宝失格 |
| 5 | [数据建模 (E-R)](weeks/w05_er_modeling.zh.html) | 第4章 | 果蝇胜 |
| 6 | [关系数据模型](weeks/w06_relational_model.zh.html) | 第5章 | 平局 |
| 7 | [关系数据运算](weeks/w07_relational_operations.zh.html) | 第6章 | 果蝇胜 |
| 8 | [**期中 REVIEW**](weeks/w08_midterm_review.zh.html) | 第1~6章 | 算盘宝胜 |
| 9 | [SQL ① 数据定义](weeks/w09_sql_ddl.zh.html) | 第7章 | 算盘宝胜 |
| 10 | [SQL ② 数据操作](weeks/w10_sql_dml.zh.html) | 第7章 | 平局 |
| 11 | [数据库设计五阶段](weeks/w11_database_design_process.zh.html) | 第8章 | 果蝇胜 |
| 12 | [规范化](weeks/w12_normalization.zh.html) | 第9章 | 有条件 |
| 13 | [事务 · 恢复 · 并发控制](weeks/w13_transaction_recovery_concurrency.zh.html) | 第10章 | 果蝇胜 |
| 14 | [数据库应用技术](weeks/w14_database_applications.zh.html) | — | 算盘宝胜 |
| 15 | [**期末 REVIEW**](weeks/w15_final_review.zh.html) | 第7~10章 | 平局 |

Notion 日程表中的周次编号（例如第10周 规范化）与本网站不同。每次课的 N 方框指向对应的 Notion 页面。

## 结构

```
index.html                  첫 화면 (15회차 목차, 도구 안내, 보관함)
weeks/w01~w15_*.html        회차 페이지 (단일 파일)
data/KG_00_registry.json    시리즈 지식 그래프 등록부
cover_manifest.json         표지 그림 현황 (16장 모두 반영, 2026-11-22)
assets/img/                 표지 WebP (1600·960) · src/ 원본 PNG
docs/
  COVER_PROMPTS_data_base_design.md   표지 16장 생성 지시문
  REVIEW_supoja_persona.md            수포자 기준(P1~P7)·페르소나 감사 보고서
build/
  build.py                  빌드 (python3 build/build.py)
  pages/index.py, w01~w15.py  회차별 원고
  lab.css, lab.js, kgx.js   공통 스타일·위젯·지식 색인
  minisql.js                SQL 실습실 엔진 (MariaDB 문법 일부를 흉내 냄)
  sprites/                  캐릭터 표정 (96px)
archive/database_01of04/    이전 판 (보관, 더 이상 고치지 않음)
```

## 构建

```bash
python3 build/build.py
```

修改 `build/pages/wNN.py` 后运行，将重新生成 `weeks/`、`index.html`、`data/` 和 `cover_manifest.json`。

## 关于 SQL 实验室

实验室不是真正的 MariaDB，而是模拟本课程所需语法（CREATE·ALTER·DROP、约束条件、SELECT·JOIN·GROUP BY·子查询、视图、事务）的小型引擎。
错误信息遵循 MariaDB 的错误编号，但不支持索引（`CREATE INDEX`、`EXPLAIN`）和实际权限（GRANT·REVOKE）。
作业或考试前，请在真实的 MariaDB 中再运行一次（安装方法见第1周说明）。

## 之前的仓库

本仓库已合并 [adminmrobo/database_01of04](https://github.com/adminmrobo/database_01of04)（「数据库设计 — 夜间研究室」，第1~4周）。
旧版本的文件与提交记录保存在 `archive/database_01of04/` 中，不再修改。

---

<a id="ja"></a>

# データベース設計研究室 — 第15回解説

江南大学「データベース設計」（2025年2学期）の講義を回ごとの**研究室解説ページ**にしたサイトです。
博士・助手のハル・ショウジョウバエ研究員・アバボットが回ごとに概念を4マスのはしごで解き、ショウジョウバエとアバボットの対決で判断基準を示します。
SQL実習はNotionの実習ページの例題を、**インストール不要のブラウザ内実習室（MariaDB風エンジン）**でそのまま実行できます。

- **著者** アン・サンソン（(株)M-Robo 代表）
- **教材** キム・ヨンヒ『データベース概論』（第3版）、ハンビット・アカデミー — 出版年は要確認
- **Notion講義ページ** https://mrobo2016.notion.site/2025-2-1ab17a4520ed81cd9040dbae826a48ad
- **ライセンス** CC BY-NC 4.0（非営利利用、出典表示）

## 言語

このシリーズは韓国語の原本と外国語版6つで見ることができます。

- 選び方：画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて来ると、ブラウザの言語が対応言語の場合、その言語版に移ります。翻訳版のアドレスで来た場合はそのまま開きます。
- アドレスの最後に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐに見る |
|---|---|---|
| 한국어 | `index.html` | [すぐに見る](https://adminmrobo.github.io/data_base_design/index.html) |
| English | `index.en.html` | [すぐに見る](https://adminmrobo.github.io/data_base_design/index.en.html) |
| 中文 | `index.zh.html` | [すぐに見る](https://adminmrobo.github.io/data_base_design/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐに見る](https://adminmrobo.github.io/data_base_design/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐに見る](https://adminmrobo.github.io/data_base_design/index.uz.html) |
| Русский | `index.ru.html` | [すぐに見る](https://adminmrobo.github.io/data_base_design/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐに見る](https://adminmrobo.github.io/data_base_design/index.vi.html) |
<!-- /i18n:langtable -->

## 表示

- トップ画面 — https://adminmrobo.github.io/data_base_design/（GitHub Pagesを有効にした後）
- ファイルをダウンロードした場合は `index.html` をブラウザで開けばOKです。各ページのCSS・JS・図は1つのファイルに入っています。

## 第15回

| 回 | ページ | 教科書 | 対決 |
|---|---|---|---|
| 1 | [科目の利用説明書](weeks/w01_course_guide.ja.html) | — | ショウジョウバエの勝ち |
| 2 | [データとデータベース](weeks/w02_data_and_database.ja.html) | 1章 | アバボットの勝ち |
| 3 | [DBMS](weeks/w03_dbms.ja.html) | 2章 | 条件付き |
| 4 | [データベースシステム](weeks/w04_database_system.ja.html) | 3章 | アバボット失格 |
| 5 | [データモデリング (E-R)](weeks/w05_er_modeling.ja.html) | 4章 | ショウジョウバエの勝ち |
| 6 | [関係データモデル](weeks/w06_relational_model.ja.html) | 5章 | 引き分け |
| 7 | [関係データ演算](weeks/w07_relational_operations.ja.html) | 6章 | ショウジョウバエの勝ち |
| 8 | [**中間REVIEW**](weeks/w08_midterm_review.ja.html) | 1〜6章 | アバボットの勝ち |
| 9 | [SQL① データ定義](weeks/w09_sql_ddl.ja.html) | 7章 | アバボットの勝ち |
| 10 | [SQL② データ操作](weeks/w10_sql_dml.ja.html) | 7章 | 引き分け |
| 11 | [データベース設計 5段階](weeks/w11_database_design_process.ja.html) | 8章 | ショウジョウバエの勝ち |
| 12 | [正規化](weeks/w12_normalization.ja.html) | 9章 | 条件付き |
| 13 | [トランザクション・回復・並行制御](weeks/w13_transaction_recovery_concurrency.ja.html) | 10章 | ショウジョウバエの勝ち |
| 14 | [データベース応用技術](weeks/w14_database_applications.ja.html) | — | アバボットの勝ち |
| 15 | [**期末REVIEW**](weeks/w15_final_review.ja.html) | 7〜10章 | 引き分け |

Notionの日程表の週番号（例：10週目 正規化）はこのサイトとは異なります。各回のNマスが該当するNotionページを指しています。

## 構成

```
index.html                  첫 화면 (15회차 목차, 도구 안내, 보관함)
weeks/w01~w15_*.html        회차 페이지 (단일 파일)
data/KG_00_registry.json    시리즈 지식 그래프 등록부
cover_manifest.json         표지 그림 현황 (16장 모두 반영, 2026-11-22)
assets/img/                 표지 WebP (1600·960) · src/ 원본 PNG
docs/
  COVER_PROMPTS_data_base_design.md   표지 16장 생성 지시문
  REVIEW_supoja_persona.md            수포자 기준(P1~P7)·페르소나 감사 보고서
build/
  build.py                  빌드 (python3 build/build.py)
  pages/index.py, w01~w15.py  회차별 원고
  lab.css, lab.js, kgx.js   공통 스타일·위젯·지식 색인
  minisql.js                SQL 실습실 엔진 (MariaDB 문법 일부를 흉내 냄)
  sprites/                  캐릭터 표정 (96px)
archive/database_01of04/    이전 판 (보관, 더 이상 고치지 않음)
```

## ビルド

```bash
python3 build/build.py
```

`build/pages/wNN.py` を直してから実行すると、`weeks/`・`index.html`・`data/`・`cover_manifest.json` が作り直されます。

## SQL実習室について

実習室は実際のMariaDBではなく、この講義に必要な文法（CREATE・ALTER・DROP、制約、SELECT・JOIN・GROUP BY・副問い合わせ、ビュー、トランザクション）を真似た小さなエンジンです。
エラーメッセージはMariaDBのエラー番号に従いますが、索引（`CREATE INDEX`・`EXPLAIN`）と実際の権限（GRANT・REVOKE）には対応していません。
課題・試験の前には、実際のMariaDBでもう一度実行してみてください（インストール：1週目の案内）。

## 以前のリポジトリ

このリポジトリは [adminmrobo/database_01of04](https://github.com/adminmrobo/database_01of04)（「データベース設計 — 夜間研究室」、1〜4週）を取り込みました。
以前の版のファイルとコミット履歴は `archive/database_01of04/` に保管しており、これ以上は修正しません。

---

<a id="uz"></a>

# Ma'lumotlar bazasi loyihalash laboratoriyasi — 15-dars sharhi

Kangnam universiteti «Ma'lumotlar bazasini loyihalash» (2025-yil 2-semestr) kursi har bir dars uchun **laboratoriya sharhi sahifasi** sifatida tayyorlangan sayt.
Doktor, yordamchi Haru, Meva pashshasi tadqiqotchisi va AbaBot har darsda tushunchani 4 pog'onali zinapoyada yechadi va Fruit fly bilan AbaBot bellashuvi orqali mezonni ko'rsatadi.
SQL mashqlari Notion mashq sahifasidagi misollarni **o'rnatishsiz brauzerdagi mashq xonasida (MariaDB'ga o'xshash mexanizm)** bevosita ishga tushiradi.

- **Muallif** Ahn Sangsun (M-Robo kompaniyasi rahbari)
- **Darslik** Kim Yonhi, «Ma'lumotlar bazasi asoslari» (3-nashr), Hanbit Academy — nashr yili tekshirilishi kerak
- **Notion kurs sahifasi** https://mrobo2016.notion.site/2025-2-1ab17a4520ed81cd9040dbae826a48ad
- **Litsenziya** CC BY-NC 4.0 (tijoriy bo'lmagan foydalanish, manbani ko'rsatish)

## Tillar

Bu seriya koreyscha asl nusxa va 6 ta chet tilidagi nusxa bilan o'qilishi mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro'yxatidan yoki o'ng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreyscha sahifaga birinchi kirganingizda, brauzer tili qo'llab-quvvatlanadigan bo'lsa, o'sha tildagi nusxaga o'tadi. Tarjima manzili orqali kirsangiz, o'sha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shsangiz, o'sha tilda to'g'ridan-to'g'ri ochiladi.
- Tilli nusxa fayli `nom.til_kodi.html` ko'rinishida bo'ladi.

<!-- i18n:langtable -->
| Tillar | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/data_base_design/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/data_base_design/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/data_base_design/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/data_base_design/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/data_base_design/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/data_base_design/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/data_base_design/index.vi.html) |
<!-- /i18n:langtable -->

## Ko'rish

- Bosh sahifa — https://adminmrobo.github.io/data_base_design/index.uz.html (GitHub Pages yoqilgandan keyin)
- Fayllarni yuklab olgan bo'lsangiz, `index.html` faylini brauzerda oching. Har bir sahifada CSS, JS va rasmlar bitta faylga joylashgan.

## 15-dars

| Dars | Sahifa | Darslik | Bellashuv |
|---|---|---|---|
| 1 | [Kurs qo'llanmasi](weeks/w01_course_guide.uz.html) | — | Fruit fly g'olib |
| 2 | [Ma'lumotlar va ma'lumotlar bazasi](weeks/w02_data_and_database.uz.html) | 1-bob | AbaBot g'olib |
| 3 | [DBMS](weeks/w03_dbms.uz.html) | 2-bob | Shartli |
| 4 | [Ma'lumotlar bazasi tizimi](weeks/w04_database_system.uz.html) | 3-bob | AbaBot diskvalifikatsiya |
| 5 | [Ma'lumotlar modellashtirish (E-R)](weeks/w05_er_modeling.uz.html) | 4-bob | Fruit fly g'olib |
| 6 | [Munosabatli ma'lumotlar modeli](weeks/w06_relational_model.uz.html) | 5-bob | Durrang |
| 7 | [Munosabatli ma'lumotlar amallari](weeks/w07_relational_operations.uz.html) | 6-bob | Fruit fly g'olib |
| 8 | [**Oraliq TAKRORI**](weeks/w08_midterm_review.uz.html) | 1–6-boblar | AbaBot g'olib |
| 9 | [SQL ① Ma'lumotlarni aniqlash](weeks/w09_sql_ddl.uz.html) | 7-bob | AbaBot g'olib |
| 10 | [SQL ② Ma'lumotlar bilan ishlash](weeks/w10_sql_dml.uz.html) | 7-bob | Durrang |
| 11 | [Ma'lumotlar bazasini loyihalash 5 bosqich](weeks/w11_database_design_process.uz.html) | 8-bob | Fruit fly g'olib |
| 12 | [Normallashtirish](weeks/w12_normalization.uz.html) | 9-bob | Shartli |
| 13 | [Tranzaksiya · tiklash · parallel boshqarish](weeks/w13_transaction_recovery_concurrency.uz.html) | 10-bob | Fruit fly g'olib |
| 14 | [Ma'lumotlar bazasi ilovalari texnologiyalari](weeks/w14_database_applications.uz.html) | — | AbaBot g'olib |
| 15 | [**Yakuniy TAKRORI**](weeks/w15_final_review.uz.html) | 7–10-boblar | Durrang |

Notion jadvalidagi hafta raqamlari (masalan, 10-hafta normallashtirish) bu saytdan farq qiladi. Har bir dars N katagi tegishli Notion sahifasiga olib boradi.

## Tuzilma

```
index.html                  첫 화면 (15회차 목차, 도구 안내, 보관함)
weeks/w01~w15_*.html        회차 페이지 (단일 파일)
data/KG_00_registry.json    시리즈 지식 그래프 등록부
cover_manifest.json         표지 그림 현황 (16장 모두 반영, 2026-11-22)
assets/img/                 표지 WebP (1600·960) · src/ 원본 PNG
docs/
  COVER_PROMPTS_data_base_design.md   표지 16장 생성 지시문
  REVIEW_supoja_persona.md            수포자 기준(P1~P7)·페르소나 감사 보고서
build/
  build.py                  빌드 (python3 build/build.py)
  pages/index.py, w01~w15.py  회차별 원고
  lab.css, lab.js, kgx.js   공통 스타일·위젯·지식 색인
  minisql.js                SQL 실습실 엔진 (MariaDB 문법 일부를 흉내 냄)
  sprites/                  캐릭터 표정 (96px)
archive/database_01of04/    이전 판 (보관, 더 이상 고치지 않음)
```

## Yig'ish

```bash
python3 build/build.py
```

`build/pages/wNN.py` faylini o'zgartirib ishga tushirsangiz, `weeks/`, `index.html`, `data/` va `cover_manifest.json` qayta yaratiladi.

## SQL mashq xonasi haqida

Mashq xonasi haqiqiy MariaDB emas, balki bu kurs uchun kerakli sintaksisni (CREATE·ALTER·DROP, cheklovlar, SELECT·JOIN·GROUP BY·ichki so'rov, ko'rinish, tranzaksiya) taqlid qiluvchi kichik mexanizm.
Xato xabarlari MariaDB xato raqamlariga mos, lekin indekslar (`CREATE INDEX`, `EXPLAIN`) va haqiqiy huquqlar (GRANT·REVOKE) qo'llab-quvvatlanmaydi.
Vazifa va imtihondan oldin haqiqiy MariaDB'da bir marta ham sinab ko'ring (o'rnatish: 1-hafta yo'riqnomasi).

## Oldingi repozitoriy

Bu repozitoriy [adminmrobo/database_01of04](https://github.com/adminmrobo/database_01of04) («Ma'lumotlar bazasini loyihalash — kechki laboratoriya», 1–4-haftalar) ni o'z ichiga oldi.
Oldingi nusxaning fayllari va commit tarixi `archive/database_01of04/` da saqlanadi va endi o'zgartirilmaydi.

---

<a id="ru"></a>

# Лаборатория проектирования баз данных — разбор 15-го занятия

Сайт с разбором занятий курса «Проектирование баз данных» (Ганнамский университет, осень 2025) в виде **страниц лаборатории** по каждому занятию.
Доктор, ассистентка Хару, Исследователь-дрозофила и АбаБот на каждом занятии разбирают понятие по четырёхклеточной лестнице и показывают критерии через поединок дрозофилы и АбаБота.
Практика SQL: примеры из страниц занятий Notion запускаются **прямо в браузере, в учебной среде (имитация MariaDB)**, без установки.

- **Автор** Ан Сансун (генеральный директор M-Robo)
- **Учебник** Ким Ёнхи, «Введение в базы данных» (3-е изд.), Hanbit Academy — год издания требует проверки
- **Страница курса в Notion** https://mrobo2016.notion.site/2025-2-1ab17a4520ed81cd9040dbae826a48ad
- **Лицензия** CC BY-NC 4.0 (некоммерческое использование, с указанием авторства)

## Языки

Эта серия доступна на корейском оригинале и на 6 иностранных языках.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбор запоминается в браузере.
- Автоматический переход: при первом входе на корейскую страницу, если язык браузера поддерживается, страница откроется в этом языке. Если вы открыли адрес перевода, он откроется как есть.
- Можно дописать к адресу, например `?lang=en`, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Языки | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/data_base_design/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/data_base_design/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/data_base_design/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/data_base_design/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/data_base_design/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/data_base_design/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/data_base_design/index.vi.html) |
<!-- /i18n:langtable -->

## Открыть

- Главная страница — https://adminmrobo.github.io/data_base_design/index.ru.html (после включения GitHub Pages)
- Если вы скачали файлы, откройте `index.html` в браузере. CSS, JS и изображения каждой страницы находятся в одном файле.

## 15 занятий

| Занятие | Страница | Учебник | Поединок |
|---|---|---|---|
| 1 | [Руководство по курсу](weeks/w01_course_guide.ru.html) | — | Победила дрозофила |
| 2 | [Данные и базы данных](weeks/w02_data_and_database.ru.html) | Глава 1 | Победил АбаБот |
| 3 | [DBMS](weeks/w03_dbms.ru.html) | Глава 2 | С условием |
| 4 | [Система баз данных](weeks/w04_database_system.ru.html) | Глава 3 | АбаБот дисквалифицирован |
| 5 | [Моделирование данных (E-R)](weeks/w05_er_modeling.ru.html) | Глава 4 | Победила дрозофила |
| 6 | [Реляционная модель данных](weeks/w06_relational_model.ru.html) | Глава 5 | Ничья |
| 7 | [Реляционные операции](weeks/w07_relational_operations.ru.html) | Глава 6 | Победила дрозофила |
| 8 | [**ПОВТОРЕНИЕ к середине семестра**](weeks/w08_midterm_review.ru.html) | Главы 1–6 | Победил АбаБот |
| 9 | [SQL ① Определение данных](weeks/w09_sql_ddl.ru.html) | Глава 7 | Победил АбаБот |
| 10 | [SQL ② Манипулирование данными](weeks/w10_sql_dml.ru.html) | Глава 7 | Ничья |
| 11 | [Пять этапов проектирования БД](weeks/w11_database_design_process.ru.html) | Глава 8 | Победила дрозофила |
| 12 | [Нормализация](weeks/w12_normalization.ru.html) | Глава 9 | С условием |
| 13 | [Транзакции · восстановление · управление конкурентным доступом](weeks/w13_transaction_recovery_concurrency.ru.html) | Глава 10 | Победила дрозофила |
| 14 | [Прикладные технологии баз данных](weeks/w14_database_applications.ru.html) | — | Победил АбаБот |
| 15 | [**ПОВТОРЕНИЕ к экзамену**](weeks/w15_final_review.ru.html) | Главы 7–10 | Ничья |

Номера недель в расписании Notion (например, «10-я неделя — нормализация») не совпадают с этим сайтом. Блок N в каждом занятии ведёт на соответствующую страницу Notion.

## Структура

```
index.html                  첫 화면 (15회차 목차, 도구 안내, 보관함)
weeks/w01~w15_*.html        회차 페이지 (단일 파일)
data/KG_00_registry.json    시리즈 지식 그래프 등록부
cover_manifest.json         표지 그림 현황 (16장 모두 반영, 2026-11-22)
assets/img/                 표지 WebP (1600·960) · src/ 원본 PNG
docs/
  COVER_PROMPTS_data_base_design.md   표지 16장 생성 지시문
  REVIEW_supoja_persona.md            수포자 기준(P1~P7)·페르소나 감사 보고서
build/
  build.py                  빌드 (python3 build/build.py)
  pages/index.py, w01~w15.py  회차별 원고
  lab.css, lab.js, kgx.js   공통 스타일·위젯·지식 색인
  minisql.js                SQL 실습실 엔진 (MariaDB 문법 일부를 흉내 냄)
  sprites/                  캐릭터 표정 (96px)
archive/database_01of04/    이전 판 (보관, 더 이상 고치지 않음)
```

## Сборка

```bash
python3 build/build.py
```

После изменения `build/pages/wNN.py` запустите сборку: пересоздадутся `weeks/`, `index.html`, `data/` и `cover_manifest.json`.

## О среде SQL

Среда — не настоящий MariaDB, а небольшой движок, имитирующий синтаксис курса (CREATE·ALTER·DROP, ограничения, SELECT·JOIN·GROUP BY·подзапросы, представления, транзакции).
Сообщения об ошибках следуют номерам ошибок MariaDB, но индексы (`CREATE INDEX`, `EXPLAIN`) и реальные права доступа (GRANT·REVOKE) не поддерживаются.
Перед заданиями и экзаменом проверьте запросы ещё раз в настоящем MariaDB (установка — инструкция 1-й недели).

## Предыдущий репозиторий

Этот репозиторий объединил [adminmrobo/database_01of04](https://github.com/adminmrobo/database_01of04) («Лаборатория проектирования баз данных — вечерний класс», занятия 1–4).
Файлы и история коммитов прежней версии хранятся в `archive/database_01of04/` и больше не редактируются.

---

<a id="vi"></a>

# Phòng thí nghiệm Thiết kế Cơ sở dữ liệu — Giải thích buổi 15

Trang web biến bài giảng «Thiết kế cơ sở dữ liệu» (Đại học Gangnam, học kỳ 2 năm 2025) thành **trang giải thích phòng thí nghiệm** theo từng buổi.
Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm và AbaBot giải khái niệm qua thang 4 bậc trong mỗi buổi, và qua trận đối đầu Ruồi giấm với AbaBot cho thấy tiêu chí đánh giá.
Bài thực hành SQL chạy ngay trên **phòng thực hành trong trình duyệt (động cơ mô phỏng MariaDB)** với ví dụ trong trang Notion, không cần cài đặt.

- **Tác giả** Ahn Sangsun (Giám đốc điều hành M-Robo)
- **Giáo trình** Kim Yeonhui, 『Nhập môn cơ sở dữ liệu』 (ấn bản 3), Hanbit Academy — cần kiểm tra năm xuất bản
- **Trang bài giảng Notion** https://mrobo2016.notion.site/2025-2-1ab17a4520ed81cd9040dbae826a48ad
- **Giấy phép** CC BY-NC 4.0 (không dùng vì mục đích thương mại, ghi nguồn)

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 ngôn ngữ ở menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào trực tiếp địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Mở ngay |
|---|---|---|
| 한국어 | `index.html` | [Mở ngay](https://adminmrobo.github.io/data_base_design/index.html) |
| English | `index.en.html` | [Mở ngay](https://adminmrobo.github.io/data_base_design/index.en.html) |
| 中文 | `index.zh.html` | [Mở ngay](https://adminmrobo.github.io/data_base_design/index.zh.html) |
| 日本語 | `index.ja.html` | [Mở ngay](https://adminmrobo.github.io/data_base_design/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Mở ngay](https://adminmrobo.github.io/data_base_design/index.uz.html) |
| Русский | `index.ru.html` | [Mở ngay](https://adminmrobo.github.io/data_base_design/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Mở ngay](https://adminmrobo.github.io/data_base_design/index.vi.html) |
<!-- /i18n:langtable -->

## Xem

- Trang đầu — https://adminmrobo.github.io/data_base_design/index.vi.html (sau khi bật GitHub Pages)
- Nếu tải tệp về, chỉ cần mở `index.html` bằng trình duyệt. Mỗi trang đã gộp CSS·JS·hình ảnh vào một tệp.

## Buổi 15

| Buổi | Trang | Giáo trình | Đối đầu |
|---|---|---|---|
| 1 | [Hướng dẫn sử dụng môn học](weeks/w01_course_guide.vi.html) | — | Ruồi giấm thắng |
| 2 | [Dữ liệu và cơ sở dữ liệu](weeks/w02_data_and_database.vi.html) | Chương 1 | AbaBot thắng |
| 3 | [DBMS](weeks/w03_dbms.vi.html) | Chương 2 | Có điều kiện |
| 4 | [Hệ thống cơ sở dữ liệu](weeks/w04_database_system.vi.html) | Chương 3 | AbaBot bị loại |
| 5 | [Mô hình hóa dữ liệu (E-R)](weeks/w05_er_modeling.vi.html) | Chương 4 | Ruồi giấm thắng |
| 6 | [Mô hình dữ liệu quan hệ](weeks/w06_relational_model.vi.html) | Chương 5 | Hòa |
| 7 | [Phép toán dữ liệu quan hệ](weeks/w07_relational_operations.vi.html) | Chương 6 | Ruồi giấm thắng |
| 8 | [**ÔN GIỮA KỲ**](weeks/w08_midterm_review.vi.html) | Chương 1~6 | AbaBot thắng |
| 9 | [SQL ① Định nghĩa dữ liệu](weeks/w09_sql_ddl.vi.html) | Chương 7 | AbaBot thắng |
| 10 | [SQL ② Thao tác dữ liệu](weeks/w10_sql_dml.vi.html) | Chương 7 | Hòa |
| 11 | [5 bước thiết kế cơ sở dữ liệu](weeks/w11_database_design_process.vi.html) | Chương 8 | Ruồi giấm thắng |
| 12 | [Chuẩn hóa](weeks/w12_normalization.vi.html) | Chương 9 | Có điều kiện |
| 13 | [Giao dịch · phục hồi · kiểm soát đồng thời](weeks/w13_transaction_recovery_concurrency.vi.html) | Chương 10 | Ruồi giấm thắng |
| 14 | [Kỹ thuật ứng dụng cơ sở dữ liệu](weeks/w14_database_applications.vi.html) | — | AbaBot thắng |
| 15 | [**ÔN CUỐI KỲ**](weeks/w15_final_review.vi.html) | Chương 7~10 | Hòa |

Số tuần trong lịch Notion (ví dụ tuần 10 chuẩn hóa) không khớp với trang này. Ô N của mỗi buổi trỏ đến trang Notion tương ứng.

## Cấu trúc

```
index.html                  첫 화면 (15회차 목차, 도구 안내, 보관함)
weeks/w01~w15_*.html        회차 페이지 (단일 파일)
data/KG_00_registry.json    시리즈 지식 그래프 등록부
cover_manifest.json         표지 그림 현황 (16장 모두 반영, 2026-11-22)
assets/img/                 표지 WebP (1600·960) · src/ 원본 PNG
docs/
  COVER_PROMPTS_data_base_design.md   표지 16장 생성 지시문
  REVIEW_supoja_persona.md            수포자 기준(P1~P7)·페르소나 감사 보고서
build/
  build.py                  빌드 (python3 build/build.py)
  pages/index.py, w01~w15.py  회차별 원고
  lab.css, lab.js, kgx.js   공통 스타일·위젯·지식 색인
  minisql.js                SQL 실습실 엔진 (MariaDB 문법 일부를 흉내 냄)
  sprites/                  캐릭터 표정 (96px)
archive/database_01of04/    이전 판 (보관, 더 이상 고치지 않음)
```

## Build

```bash
python3 build/build.py
```

Sau khi sửa `build/pages/wNN.py` và chạy lại, `weeks/`, `index.html`, `data/`, `cover_manifest.json` sẽ được tạo lại.

## Về phòng thực hành SQL

Phòng thực hành không phải MariaDB thật mà là động cơ nhỏ mô phỏng các cú pháp cần cho môn học (CREATE·ALTER·DROP, ràng buộc, SELECT·JOIN·GROUP BY·truy vấn con, view, giao dịch).
Thông báo lỗi theo mã lỗi của MariaDB, nhưng không hỗ trợ chỉ mục (`CREATE INDEX`, `EXPLAIN`) và quyền thực tế (GRANT·REVOKE).
Trước bài tập và kỳ thi, hãy chạy thử thêm một lần trên MariaDB thật (cài đặt: hướng dẫn tuần 1).

## Kho lưu trữ trước đây

Kho này đã gộp [adminmrobo/database_01of04](https://github.com/adminmrobo/database_01of04) («Thiết kế cơ sở dữ liệu — phòng thí nghiệm ban đêm», tuần 1~4).
Tệp và lịch sử commit của bản cũ được lưu trong `archive/database_01of04/` và không còn được chỉnh sửa.
