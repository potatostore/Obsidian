---
tags:
  - seed
aliases: []
created: 2026-09-25
---
# 위키 로그

추가만 하는 작업 기록. 형식: `## [YYYY-MM-DD] 종류 | 대상`

## [2026-09-25] setup | 대학생활 LLM 위키 초기 구성
- 스키마 `CLAUDE.md` 작성: 제자리 위키화, 삭제·이동 전 허락, 편집 전 백업 규칙
- 허브 14개 생성 (`Hub/`): 대학생활 → 학업·전공 지식(영역 지도 9개)·프로젝트·경험
- 기존 노트는 수정하지 않음. 허브에서 링크만 연결함 (일지·독서·창업 노트는 제외)
- `_wiki/index.md`, `_wiki/log.md`, `Experience/` 생성
- 추가 예정 허브: 독서, 진로·취업, 창업·아이디어, 일상·습관

## [2026-09-25] schema | Calendar 카테고리 추가
- 사용자 요청: 날짜 노트(할 일·경험 기록)를 그래프에서 Calendar 카테고리로 묶기
- `.obsidian-agent/wiki_calendar.py` 작성 → `Hub/Calendar.md` + `Calendar 2024/2025/2026` 생성 (날짜 노트 111개 연결, 노트 자체는 수정 안 함)
- `대학생활` 허브, `CLAUDE.md`(구조·Calendar 규칙·lint 항목), index 갱신

## [2026-09-25] setup | 한글 파일명 정규화
- `University/2-1`의 5개 파일(금융공학, 논리회로설계, 컴퓨터 자료구조, 컴퓨터구조, 컴퓨터실험2) 이름을 NFD → NFC로 바꿈 (사용자 허락, 내용 동일 확인, 원본 백업)

## [2026-09-25] ingest | 파일럿: 3-1 DB + ShoppingMall + 9월 날짜 노트
- 제자리 위키화: [[DB]] (type/course), [[ShoppingMall - 트러블 슈팅 기록]] (type/project), [[copilot-addendum]] (태그만), [[2026-09-16]]·[[2026-09-17]] (frontmatter + type/journal), [[DB(DataBase)]]·[[ORM(Oriented Relational Mapping)]]·[[Redis]] (type/concept)
- 새 개념 페이지: [[트랜잭션]], [[무결성 제약조건]] (수업 ↔ 프로젝트를 잇는 다리)
- 새 경험 페이지 7개 (`Experience/`), [[경험]]·[[데이터베이스 지도]] 허브 갱신
- 틀린 지식 목록을 사용자에게 보고함 (본문은 수정하지 않음, 승인 대기)
- 스키마 보완: 오류는 보고 후 승인 시 수정, 콜아웃 줄 종류, AI 덧붙임 파일 규칙, NFC 파일명 규칙

## [2026-09-25] schema | ingest 대상 찾기 규칙
- 대상 미지정 시 마지막 ingest 이후 바뀐 노트를 찾아 목록부터 보여주도록 추가. 노트 작성은 자유, ingest는 사후 작업임을 명시

## [2026-09-27] schema | 위키 관리 파일 숨기기
- 사용자 요청: `_wiki/` → `.wiki/`, `CLAUDE.md` → `.claude/CLAUDE.md`로 이동 (Obsidian은 점 폴더를 무시함)
- 스키마 안의 경로 갱신, 그래프 필터(`-path:"_wiki" -file:"CLAUDE"`) 제거
- 이동 전 원본은 `.obsidian-agent/cache/wiki-backup/2026-09-27/`에 백업

## [2026-10-16] ingest | 웹프로그래밍 중간고사 범위 강의자료
- 새 과목 페이지: [[웹프로그래밍]] (type/course), 사용자가 만든 빈 파일을 채움. 출처는 강의자료 PDF 3~5장(97쪽)
- 슬라이드 밖 내용은 (보충) 표시. organizer 태그 오인을 피하려고 # 바로 뒤 글자는 &#35; 엔티티로 씀
- [[학업]] 3-2에 링크 추가, index에 3-2 과목 섹션 추가

## [2026-11-02] ingest | ShoppingMall - TODO 새 페이지
- 사용자 요청으로 Project/ShoppingMall/ShoppingMall - TODO.md 생성 (type/project). 근거는 ShoppingMall 저장소 main 1e1e7f3과 docs/claude-work-log/ 기록
- [[프로젝트]] 허브의 ShoppingMall 섹션과 index 프로젝트 섹션에 링크 추가
- 클라우드 세션(Linux)에서 커밋: 새 파일명이 ASCII라 NFC/NFD 중복 위험 없음, 기존 파일은 내용만 수정. 편집 전 원본은 .obsidian-agent/cache/wiki-backup/2026-11-02/에 백업

## [2026-11-02] ingest | ShoppingMall - TODO 재구성
- 사용자 요청: 섹션을 작업 성격별(바로 할 일 / 결정 필요 / 테스트 / 기능 개발 / 인프라·데이터 / 정리)로 다시 나눔. 항목 내용은 유지, 정책 결정이 필요한 항목(멀티 디바이스, 탈퇴·삭제, 비밀번호 찾기)은 결정 필요로 이동
- 편집 전 원본은 .obsidian-agent/cache/wiki-backup/2026-11-02/Project/ShoppingMall/에 백업

## [2026-11-02] ingest | ShoppingMall - TODO 갱신 (PR 25)
- 4번 기능 개발 9개 항목을 PR 25 구현 완료로 체크, 1번에 "PR 25 머지 후" 할 일(로컬 DB 조치, E2E, API 명세서 반영) 추가, 5번에 다중 서버 스케줄러 항목 추가
- 편집 전 원본은 .obsidian-agent/cache/wiki-backup/2026-11-02/Project/ShoppingMall/ShoppingMall - TODO.before-PR25.md

## [2026-11-03] ingest | ShoppingMall - TODO 7번 추가
- PR 25 머지 반영(1번 체크), 타사 쇼핑몰 비교로 7번 "기능 개발 2차" 추가(배송지·배송 상태 → 비밀번호 변경 → 쿠폰 → 포인트 → 리뷰 순서, 그다음·의존성 필요 항목), 1~5 뼈대 PR 26 기록
- 저장소 docs/claude-work-log 삭제(PR 26)에 맞춰 근거 링크를 PR 설명·git 이력으로 변경
- 편집 전 원본은 .obsidian-agent/cache/wiki-backup/2026-11-03/Project/ShoppingMall/에 백업

## [2026-11-10] ingest | Drawthon - API 명세서 새 페이지
- 사용자 요청으로 Project/Drawthon/Drawthon - API 명세서.md 생성 (type/project). 근거는 drawthon_t1_backend main 4e958e6 + SecurityConfig 수정 상태에서 서버를 띄워 받은 /v3/api-docs와 curl 권한 실측
- [[프로젝트]] 허브에 Drawthon 섹션, index 프로젝트 섹션에 링크 추가
- 편집 전 원본은 .obsidian-agent/cache/wiki-backup/2026-11-10/에 백업
- 같은 날 갱신: 사용자 요청으로 API별 요청·응답 DTO 열과 DTO 필드 표(타입·필수·제약·설명) 추가
- 같은 날 갱신: 백엔드 구조 변경(회원 role 도입, User 도메인 삭제, 공고 컬럼 축소) 반영. API 22개 → 17개, 알려진 문제 섹션을 테이블 섹션으로 교체. 이전 본문은 .obsidian-agent/cache/wiki-backup/2026-11-10/Project/Drawthon/에 백업
- 같은 날 갱신: 사용자 요청으로 백틱(인라인 코드, 코드 블록) 전부 제거. JSON 예시는 한 줄 문단으로 바꿈

## [2026-11-10] ingest | Drawthon - MVP 시나리오 새 페이지
- 사용자 요청으로 Project/Drawthon/Drawthon - MVP 시나리오.md 생성 (type/project). 근거는 같은 날 백엔드 테스트·실제 호출 결과와 [[Drawthon - API 명세서]]
- 전체 흐름을 시나리오 0~5로 묶고 갈라지는 지점은 분기 표로 나눔. 사용자 요청에 맞춰 백틱 없이 작성
- [[프로젝트]] 허브와 index 프로젝트 섹션에 링크 추가. 편집 전 원본은 .obsidian-agent/cache/wiki-backup/2026-11-10/에 백업

## [2026-11-10] ingest | Drawthon - TODO 새 페이지
- 사용자 요청으로 Project/Drawthon/Drawthon - TODO.md 생성 (type/project). 같은 날 대화에서 나온 미착수 작업을 도메인별로 정리 (ShoppingMall - TODO 형식 참고, 백틱 없음)
- 근거: drawthon_t1_backend 코드와 feature/teammaker 브랜치(0a42ad7) 확인 결과, 리워드 2종 결정(2026-11-09)
- [[프로젝트]] 허브와 index 프로젝트 섹션에 링크 추가. 편집 전 원본은 .obsidian-agent/cache/wiki-backup/2026-11-10/에 백업
- 같은 날 갱신: 리워드는 표시만 하기로 결정(회원별 임금·봉사시간 저장 없음). 봉사시간 적립 결정 항목 완료 처리, 임금 컬럼 할 일을 금액 표시 여부 결정으로 바꿈

## [2026-12-11] update | 웹프로그래밍 기말고사 범위 추가
- [[웹프로그래밍]]에 14장 자바스크립트 기본 문법, 15장 함수와 이벤트, 16장 자바스크립트와 객체, 17장 문서 객체 모델(DOM), 운영체제와 웹 서버를 추가하고 기말 시험 대비 체크 섹션을 만듦. 출처는 사용자가 올린 기말고사 자료 PDF 5개
- 기존 시험 대비 체크는 중간 시험 대비 체크로 이름만 바꿈. 슬라이드에서 그림으로만 제시된 코드는 설명에 맞춰 다시 씀
- 사용자 선호에 맞춰 인라인 백틱 없이 작성(코드 블록만 사용). 편집 전 원본은 .obsidian-agent/cache/wiki-backup/2026-12-11/에 백업

## [2026-12-14] update | 웹프로그래밍 기말 최종 정리본 이어 붙임
- 사용자 요청으로 [[웹프로그래밍]] 노트 뒤쪽(위키 연결 callout 앞)에 기말고사 최종 정리본을 추가함. TOP 10 실수, 변수·연산자, 조건문·반복문, 함수·스코프, 이벤트·객체, DOM, 웹 서버, 헷갈리는 쌍, 체크리스트로 구성
- 백틱과 꺾쇠 없이 작성(코드는 코드 블록만). 편집 전 원본은 .obsidian-agent/cache/wiki-backup/2026-12-14/에 백업


## [2026-12-22] ingest | Project/Graphos 5개 문서 및 차트 5종
- 사용자 요청으로 Project/Graphos/에 5개 위키 페이지(type/project, domain/data-ai)와 Images/Graphos/ 차트 5종(fig1~fig5) 및 tables/v1_to_v8_all_metrics.csv 추가
- 추가 페이지: [[Graphos - v1~v8 완전 학습 가이드]], [[Graphos - 최종 보고서 초안]], [[Graphos - 정량 지표 통합표]], [[Graphos - 앱 코드 최적화 명세]], [[Graphos - v8 연말 종합 보고서]]
- 볼트 규칙(tags->aliases->created, organizer.py 호환 해시 제거, 인라인 백틱 제거, 4단계 계층, 위키 연결 콜아웃) 전량 적용 및 자동 검증 완료
- [[프로젝트]] 허브(Graphos 섹션 신설)와 .wiki/index.md 프로젝트 섹션 갱신. 편집 전 원본은 .obsidian-agent/cache/wiki-backup/2026-12-22/에 백업

## [2026-12-22] schema | RULE_TEXTBOOK_HIERARCHY 최상단 중복 제목 금지 및 대단원 H1 규칙 명문화
- 사용자 피드백에 따라 .obsidian-agent/formatting_rules.md와 .claude/CLAUDE.md에 최상단 파일명 중복 H1 금지 원칙을 명문화함 (Obsidian이 파일명을 제목으로 표시하므로 # 목차와 각 장/파트 대단원을 모두 # 으로 시작하고 하위를 ## -> ### -> #### 로 전개)
- Project/Graphos/ 5개 문서 전체에 동일 규칙을 즉시 반영 (중복 첫 H1 제거 + 모든 장/파트를 H1 기준으로 한 단계 승격, 계층 건너뜀 0건 검증)
- 편집 전 .obsidian-agent/formatting_rules.md와 .claude/CLAUDE.md 원본은 .obsidian-agent/cache/wiki-backup/2026-12-22/에 백업

## [2026-12-22] ingest | Graphos 실사용 아이폰 앨범 577장 평가지표·실측 보고서
- 추가: `Project/Graphos/Graphos - 실사용 아이폰 앨범 평가지표 및 실측 보고서.md`, `Project/Graphos/tables/real_album_577_benchmark.csv`, `Images/Graphos/fig6~fig9_*.png` 4종
- 실사용 개인 앨범 577장·31개 쿼리·7개 모델(Zero-Shot → v3 → v6 → v8) 블라인드 TREC 풀링 실측 결과 및 8대 앱 체감 평가지표 해설 반영 (개인 사진·파일명·PII 전면 제외, 익명 집계 수치만 수록)
- 갱신: `Hub/프로젝트.md`, `.wiki/index.md`
