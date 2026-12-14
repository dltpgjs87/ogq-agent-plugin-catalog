# OGQ 개발팀 AI 에이전트 플러그인: 기능 목록

OGQ 마켓사업본부 개발팀이 Claude Code에서 쓰는 플러그인 묶음의 기능 목록입니다.

이 저장소에는 목록만 있습니다. 플러그인 코드는 비공개 저장소에서 관리합니다.

- 기준일: 2026-12-14
- 구성: 플러그인 6개, 스킬 68개, 에이전트 10개, 훅 9개

## 한눈에 보기

| 플러그인 | 버전 | 하는 일 | 스킬 | 에이전트 | 훅 |
|---|---|---|--:|--:|--:|
| ogq-data | 1.41.0 | 운영 데이터 읽기 전용 조회와 분석 | 37 | 2 | 3 |
| ogq-dev | 2.6.14 | 개발 규약, 서비스 구조 지식, 설계·구현·리뷰 에이전트 | 7 | 5 | 1 |
| ogq-ops | 1.4.6 | 태스크 보드, 배포 이력, 운영팀 시험 안내, 주간 정리 | 5 | 2 | 0 |
| sentinel | 1.7.0 | AWS 명령 가드레일, 출력의 비밀값 가림, 배포·로그 확인 | 7 | 1 | 3 |
| lzx-dev | 1.7.3 | 작업 지휘, 공동 설계, 세션 인수인계, PR 작성 | 6 | 0 | 2 |
| lzx-work | 1.5.3 | 회의 전사와 회의록, 업무 기록, 문서 변환과 교정 | 6 | 0 | 0 |

## ogq-data: 운영 데이터 조회와 분석

공통 안전장치

- 모든 조회는 읽기 전용입니다. 검증기를 통과한 요청만 실행합니다.
- 금지로 지정한 컬럼은 조회할 수 없습니다. 결과에 섞인 민감한 값은 가려서 돌려주고, 실행 기록을 남깁니다.
- 한 번에 받는 행 수에 상한이 있습니다.
- 훅 3개는 안전장치를 시험할 때 쓰는 에이전트를 격리합니다. 이 에이전트는 조회 검증과 스키마 확인만 할 수 있고, 실행과 자격 파일 접근은 막힙니다.

운영 DB 조회 (14)

| 스킬 | 대상 |
|---|---|
| nom-db-query | 네이버 OGQ마켓의 구매, 환불, 회원 |
| chtp-db-query | 채팅+의 주문, 선물, 결제, 구독, 마케팅 패키지 |
| soop-db-query | SOOP OGQ마켓의 상품, 테마, 랭킹 |
| graf-db-query | 그라폴리오의 회원, 작품, 배경화면, 구매 |
| ocs-db-query | OGQ 크리에이터 스튜디오의 가입, AI 스튜디오, 메일 발송 |
| dam-db-query | 디지털 에셋, 크리에이터, 마켓 등재 |
| dai-db-query | 콘텐츠 등록과 심사 이력 |
| pay-db-query | OGQ Pay의 결제, 환불, 크레딧, 구독 청구 |
| oid-db-query | 통합 계정의 가입, 역할, 로그인 통계 |
| settlement-db-query | 정산, 출금, 세금계산서 |
| partner-db-query | 마켓 목록, 파트너, 크리에이터 등급 |
| promotion-db-query | 마켓 배너와 이벤트 |
| lcs-db-query | 이용권과 구독 이용 권한 |
| stats-db-query | 통계 지표의 이력 |

검색엔진 조회 (7)

| 스킬 | 대상 |
|---|---|
| nom-es-query | 네이버 OGQ마켓 검색어 |
| dam-es-query | 디지털 에셋 검색 색인 |
| dai-es-query | 콘텐츠 등록 원천 색인 |
| graf-es-query | 그라폴리오 검색과 피드 추천 색인 |
| sticker-search-es-query | 개별 스티커 검색 색인 |
| sticker-recommend-es-query | 개인화 스티커 추천 색인 |
| bizlog-es-query | 마켓 검색 로그 |

이벤트 로그와 데이터 웨어하우스 조회 (3)

| 스킬 | 대상 |
|---|---|
| nom-athena-query | 네이버 OGQ마켓 이벤트 로그와 시계열 |
| chtp-athena-query | 채팅+ 이벤트 로그 |
| ogq-athena-query | 전 마켓 매출, 콘텐츠, 크리에이터 스냅샷 |

웹 분석(GA4) 조회 (4)

| 스킬 | 대상 |
|---|---|
| nom-ga-query | 네이버 OGQ마켓 |
| chtp-ga-query | 채팅+ |
| graf-ga-query | 그라폴리오 |
| ocs-ga-query | OGQ 크리에이터 스튜디오 |

분석 레시피 (8)

| 스킬 | 만드는 것 |
|---|---|
| nom-active-users | 활성 사용자 추이, 세그먼트, 코호트 리텐션 |
| nom-content-top | 판매·조회·좋아요 가중 상위 콘텐츠와 이미지 특징 분석 대시보드 |
| nom-data-featured | 주간 인기 지면의 판매 기여도 |
| nom-event-analysis | 프로모션 전후 효과 대시보드 |
| nom-search-keywords | 검색어 수요, 급상승 검색어, 주제 묶음 |
| nom-sticker-usage-detail | 스티커 사용량 월간 상세 |
| nom-tracker | 신규 가입, 재구매율, 재구매 주기 추적 |
| nom-ga | GA4 보고서 파일을 읽어 DAU·WAU 리포트 작성 |

통계 수집 (1)

| 스킬 | 하는 일 |
|---|---|
| ogq-stats-extractor | 일간·주간·월간 통계 메시지를 표로 수집하고 연속성 검증 |

에이전트 (2)

| 에이전트 | 하는 일 |
|---|---|
| nom-data-analyst | 조회 초안 작성, 검증기 통과, 분석 리포트 작성 |
| sensitive-probe-subject | 조회 안전장치를 시험할 때 쓰는 격리된 시험용 에이전트 |

## ogq-dev: 개발 규약과 단계별 에이전트

| 스킬 | 하는 일 |
|---|---|
| ogq-backend-conventions | 백엔드 개발 규약과 서비스별 프로파일 |
| ogq-frontend-conventions | 프런트엔드 개발 규약과 서비스별 프로파일 |
| ogq-design-conventions | 디자인 기준 검토 절차와 서비스별 프로파일 |
| ogq-dev-profiler | 서비스 저장소를 읽어 개발 프로파일을 만들고 갱신 |
| ogq-architecture | 서비스 구조, 의존성, 이벤트 흐름 지식 |
| content-upload-review | 스테이징에서 콘텐츠 등록부터 심사 통과까지 시험 |
| market-delivery-check | 심사를 통과한 콘텐츠가 마켓에 전달됐는지 확인 |

| 에이전트 | 하는 일 |
|---|---|
| ogq-planner | 요구를 분석해 구현 명세 작성 |
| ogq-implementer | 명세에 따라 구현하고 빌드 검증 |
| ogq-reviewer | 변경을 독립 관점에서 검토 |
| ogq-architect | 서비스 구조와 영향 범위 안내 |
| ogq-designer | 디자인 기준 검토와 화면 점검 |

- 훅 1개: 세션을 시작할 때 설계 → 구현 → 검토 위임 절차를 안내합니다.

## ogq-ops: 운영과 태스크 관리

| 스킬 | 하는 일 |
|---|---|
| ogq-gh-tasks | 태스크 보드 조회, 현황 요약, 새 태스크 등록 초안 |
| deploy-history | 상용 배포 뒤 이력 갱신 체크리스트 |
| ops-test-guide | 운영팀이 스테이징 기능을 직접 시험하도록 안내 문서 작성 |
| weekly-digest | 주간 업무 정리 문서(이번 주 회고와 다음 주 계획) |
| nom-crawl | 웹 여론과 경쟁 마켓 동향 수집 |

| 에이전트 | 하는 일 |
|---|---|
| nom-pm | 태스크 현황 브리핑, 우선순위 제안, 업무 보고서 |
| nom-crawler | 웹 수집 실행 |

## sentinel: AWS 가드레일

훅 (3)

- AWS CLI 명령을 실행 전에 검사합니다. 역할에 따라 쓰기, 비용이 큰 조회, 비밀값 조회를 막습니다.
- 명령 출력에 섞인 비밀값(클라우드 키, 토큰, 개인키, 웹훅 주소)을 가립니다. 명령이 실패했을 때의 출력에도 적용합니다.

| 스킬 | 하는 일 |
|---|---|
| sentinel-deploy | 배포가 실제로 반영됐는지 확인(읽기 전용) |
| sentinel-infra | 인프라 조회 명령 안내 |
| sentinel-logs | 로그 진단 명령 생성. 좁은 범위부터 조회해 비용을 제한 |
| sentinel-profile | 계정과 프로필 안내 |
| sentinel-status | 가드레일 상태와 차단 이력 조회 |
| sentinel-tunnel | 사설망 접속 터널을 컨테이너로 켜고 끔 |
| db-tunnel | 로컬에서 내부 DB에 접속하는 터널 |

| 에이전트 | 하는 일 |
|---|---|
| ogq-devops | 배포 반영, 로그, 보안 기준 점검(읽기 전용) |

## lzx-dev: 개발 작업 방식

| 스킬 | 하는 일 |
|---|---|
| conductor | 작업 규모를 판정하고 단계를 지휘 |
| co-dev | 인터뷰로 요구를 다듬고 설계, 구현, 검증까지 함께 진행 |
| dual-agent-delivery | 두 모델을 나란히 써서 서로 검증 |
| agent-guide | 코딩 에이전트 지침 파일을 평가하고 생성 |
| handoff-prompt | 다음 세션이 이어받을 상태 요약 작성 |
| pr-backend | 백엔드 PR 본문 작성 |

- 훅 2개: 시간 상한이 없는 백그라운드 명령과, 백그라운드 작업의 출력을 반복해서 들여다보는 명령을 막습니다.

## lzx-work: 일반 업무

| 스킬 | 하는 일 |
|---|---|
| meeting-live | 회의 중 로컬 실시간 전사, 회의 뒤 재전사 |
| meeting-minutes | 회의 내용을 회의록으로 정리 |
| work-record | 일간 업무 기록 일괄 생성 |
| md-to-gdoc | 마크다운 리포트를 Google Docs로 변환 |
| md-to-pdf | 마크다운을 인쇄용 PDF로 변환 |
| ko-doc-polish | 한국어 기술 문서의 문체 교정 |
