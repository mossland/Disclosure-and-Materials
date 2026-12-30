## MIP-1 생명주기 월 1회 검토 결과 — 2026년 12월

**검토 기준일: 2026-12-28 · 기준 관측 시각: 2026-12-28 08:25–08:27 KST · 거래소 후속 관측: 2026-12-30 09:51 KST · 공개 기한: 2026-12-31 KST**

> 발행일은 본 문서를 포함한 커밋이 이 저장소의 기본 브랜치에 병합된 시각입니다. 작성·관측 시각과 발행 시각이 다를 수 있으며, 본문은 관측 시각을 기준으로 씁니다. 이 검토는 각 절에 적은 출처, 기준일과 범위 안에서 확인한 내용을 정리한 것이며, 여기에 없는 항목의 상태까지 나타내지는 않습니다.

[MIP-1 제4조](https://github.com/mossland/Disclosure-and-Materials/blob/main/disclosures/2026/2026-09-02_mip-1-lifecycle-policy-vote-results.md)와 [공시 예고 관리 목록(TRACKING) #5](https://github.com/mossland/Disclosure-and-Materials/blob/main/disclosures/TRACKING.md)에 따라 공식 서비스의 등급, 운영 상태, 공개 안내와 실제 동작을 검토했습니다. 별도 표기가 없는 시각은 한국 시각(KST)입니다. 끝에 Z가 붙은 시각은 UTC입니다.

### 핵심 요약

- **공식 서비스는 19개입니다.** 12월 1일 SIGNINE을 Lab으로 등재해 18개가 됐고, 12월 15일 Physical Simulation Lab을 Lab으로 등재해([links #46](https://github.com/MosslandOpenDevs/links/pull/46), registry v1.1.3) 기말 19개가 됐습니다. Beta 8개, Lab 9개, Archive 2개이며 Core는 없습니다. 기존 17개의 등급은 그대로입니다.
- **등록된 상태 주소 17개 모두 12월 28일 08:26 KST 관측에서 HTTP 200을 반환했습니다.** Media와 Physical Simulation Lab에는 상태 주소가 없습니다. 홈페이지 카드 16개와 공시 센터 표 17개는 각각 표시 범위 안에서 registry 등급과 일치했습니다.
- **Beta 8개 모두 제3조 부담당자 예외를 유지합니다.** Alpha의 상세 점검에는 상시 외부 백업 미설정 경고(`db_backup: warn`)가 남았습니다. 재단은 12월 2일 정기 외부 복제를 예외로 결정하고 같은 날 운영 장비 밖에 사본 한 벌을 보관했으며, 복원 시험은 하지 않았습니다.
- **19개 서비스의 정리 방향을 정했습니다.** 유지 9개(12월 15일 등재 1개 포함), 읽기 전용 보관 예정 6개(Alpha·BRIDGE·MOSS.AO·Mossland Signal·City·Recipe), 2027년 1월 결정 2개(Governance Monitor·NPC), 이미 Archive 2개(Algora·Media)입니다. 2027년 1월 중(1월 11–15일 예정 주간 기준) 보존 준비와 영향 확인을 마친 대상부터 순차 진행하며, 준비가 미충족된 대상은 다음 회차로 순연합니다. Alpha 기능과 MCP의 종료일은 정하지 않았습니다.
- **MOSS.AO는 12월 6일 유료 모델 생성을 중단했습니다.** 로컬 모델 토론은 계속되며 누적 기획안은 304건에서 멈췄습니다.
- **Algora의 10월 1–11일 자동 정리(171,041행 삭제)에 대한 처리 방침을 확정했습니다.** 이는 삭제를 별도 안건으로 다루도록 한 MIP-1 원칙에서 이탈한 사례로, 사후 추인 안건을 상정하지 않고 경위와 영향을 공개하며 잔존 자료를 보존하기로 결정했습니다(§3).
- **Alpha의 SignalMap 이전을 보류했습니다.** 다섯 조건 중 (1)–(4)는 미충족이고 (5)는 일부 확인에 그쳤으며, 공개 데이터 release를 Alpha가 직접 읽는 기능도 구현하지 않았습니다(§5).
- **공개 표시와 자료 정합을 갱신했습니다.** 12월 3일 공시 대시보드 시장 표기를 정정했고, 12월 13일 공개 문서 26개의 작성 방식 표시를 보완했으며(12월 14–15일·24일 후속 정정 별도 기재), 12월 24일 `alpha #50`으로 확인한 5개 페이지 중 `/agents` 1곳에 정책 링크를 반영했습니다. 공식 GitHub 계정 프로필 README 1건은 12월 28일 관측에서 표시 보완 대상으로 분류했고, 12월 30일 [mossland/mossland #3](https://github.com/mossland/mossland/pull/3)로 작성 방식 표시를 보완했습니다(§4). Q3 근거 파일 6개는 10월 원본 SHA-256과 일치하고, Q3 보고서(`index.html`)는 12월 14일 v1.0.1 개정본과 일치합니다(§4).
- **registry 밖 이름 13곳의 결과는 유지 4 · 정리 6 · 잠정 유지 1 · 변경 경위 미확인 2입니다.** 12월 2일 정리한 6곳과 변경 경위 미확인 2곳은 12월 28일 권한 DNS 서버 4대 조회에서 IPv4 주소(A 레코드)가 반환되지 않았습니다(§5).

### 1. 검토 대상과 상태 응답

[공식 서비스 목록(registry)](https://links.moss.land/ecosystem-registry.json) v1.1.3의 32개 항목 중 생명주기 등급(`lifecycle`)을 가진 **19개**가 대상입니다(12월 1일 등재 SIGNINE 포함 기초 18개 + 12월 15일 등재 Physical Simulation Lab 1개). 외부 링크·자료 13개는 제외하고 목록 화면에서 숨긴 행은 포함했습니다. 등급은 Core(상시 운영), Beta(운영 중·변동 가능), Lab(실험), Archive(종료·보존) 네 가지입니다. 운영 상태(`status`)와 등급은 따로 기록합니다.

12월 28일 08:26 KST에 등록된 상태 주소(`statusUrl`) 17개를 조회했습니다. 17개 모두 HTTP 200을 반환했습니다. 16개는 자체 상태가 `ok`였고 City는 자매 서비스 6개의 상태를 집계해 반환했습니다(6개 `ok`). Media와 Physical Simulation Lab에는 등록된 상태 주소가 없습니다. 마지막 열에는 홈페이지 카드와 공시 센터 표에서 등급이 같은지, 개별 서비스가 어떤 기능을 안내하는지 적었습니다(§5).

| 서비스 | 등급 | 등록된 운영 상태 | 12월 28일 08:26 KST 상태 응답과 확인 사항 | 안내 대조와 대표 기능 |
|---|---|---|---|---|
| Mossland | Beta | operational | HTTP 200 · `ok` · 12/3 홈페이지 개편 | 공시 일치, 홈 카드 없음 · 공식 홈페이지 |
| Disclosure | Beta | operational | HTTP 200 · `ok` · 시장 영역 표기 정정(§3·§4) | 양쪽 일치 · 공시 자료 |
| Passport | Beta | beta | HTTP 200 · `ok` · `founding_2026` 마감 2027-01-01 09:00 KST(§6) | 양쪽 일치 · 지갑 인증·위임 |
| Agora | Beta | operational | HTTP 200 · `ok` | 양쪽 일치 · 공개 의사결정 |
| links | Beta | operational | HTTP 200 · `ok` · 표시 시각은 빌드 시각(12/17, 커밋 `816b9d3`) | 양쪽 모두 미표시 · 공식 링크 모음 |
| Mossverse | Beta | beta | HTTP 200 · `ok` | 양쪽 일치 · 가상 세계 |
| Alpha | Beta | operational | HTTP 200 · `ok` · 상세 호출은 `warn`(아래) | 양쪽 일치 · 시장 요약·질문 답변 |
| SignalMap | Beta | operational | HTTP 200 · `ok` · 12/3 수집기 안내 정리, 12/7 보안 헤더 5종 유지(§3) | 양쪽 일치 · 주제별 여론 지도 |
| Signal | Lab | operational | HTTP 200 · `ok` · `signalCount` 52 · 12/7 registry 상태 `operational` 정정 | 양쪽 일치 · 확률과 AI 추정 비교 |
| City | Lab | operational | HTTP 200 · 자체 `status` 없이 자매 서비스 6개 상태 집계(6개 `ok`) | 양쪽 일치 · AI 도시 |
| NPC | Lab | operational | HTTP 200 · `ok` | 양쪽 일치 · AI 주민 |
| Recipe | Lab | operational | HTTP 200 · `ok` | 양쪽 일치 · 레시피 갤러리 |
| MOSS.AO | Lab | operational | HTTP 200 · `ok` · 12/6 유료 모델 생성 중지(§3) | 양쪽 일치 · AI 에이전트 조율 |
| BRIDGE | Lab | operational | HTTP 200 · `ok` | 양쪽 일치 · 거버넌스 실험 |
| Governance Monitor | Lab | operational | HTTP 200 · `ok` · 응답 시각은 빌드 시각(12/7, 커밋 `e552e18`) | 양쪽 일치 · 서비스 모니터링 |
| SIGNINE | Lab | operational | HTTP 200 · `ok` · 12/1 신규 등재 | 양쪽 일치 · 비트코인 지표·알림 |
| Physical Simulation Lab | Lab | operational | 상태 주소 없음 · 12/15 신규 등재(정적 GitHub Pages) | 양쪽 일치 · 물리 시뮬레이션 연구 공개 |
| Media | Archive | deprecated | 상태 주소 없음 · 종료 기록으로 유지 | 양쪽 모두 미표시 · 종료 기록 대조 |
| Algora | Archive | deprecated | HTTP 200 · `ok` · `archived: true`, 정지 시각은 11월 회차와 같음 | 양쪽 일치 · 읽기 전용 기록 |

**응답 중단 기록.** 12월 7일 City를 두 차례 업데이트하는 동안 응답이 중단된 것이 자체 기록에 남았습니다. 첫 업데이트에서는 두 번에 걸쳐 합계 20초 남짓, 두 번째 업데이트에서는 약 28초였습니다. 위 표는 특정 시점의 상태 응답입니다. 월간 가동률과 개별 작업의 성공 여부는 별도로 집계하지 않았으며, 17개 상태 주소 응답만으로 19개 서비스 전체의 상시 정상 동작을 단정하지 않습니다.

**Alpha 상세 점검.** 12월 28일 08:26 KST 조회에서 12개 하위 항목 중 10개 `ok`, 1개 `warn`(`db_backup`), 1개 `info`(`audit_cron`)였습니다. `db_backup` 경고는 일일 사본을 운영 장비 밖으로 정기 복제하지 않는다는 뜻입니다(§3). `audit_cron`은 12월 8일부터 중단한 주간 인용 측정에 관한 안내입니다. 색인 페이지 수(`seo_pages`)는 11월 25일 2,698개에서 12월 28일 2,977개로 늘었습니다.

### 2. 제3조 부담당자 예외

MIP-1에서 부담당자는 담당자와 함께 배포와 복구 권한을 가진 두 번째 운영자입니다. 8개 Beta 서비스 모두 `secondMaintainer`가 비어 있고 `lifecycleReason`에 제3조 예외 사유가 있습니다. 9월 이후 새로 지정된 부담당자나 Core 승격은 없습니다.

| 대상 | 현재 기록 | 12월 28일 기준 검토 결과 |
|---|---|---|
| Mossland · Disclosure · Passport · Agora · links | 부속서 A의 Core 후보, 부담당자 미지정 시 Beta 게시 | Beta와 제3조 예외 유지 |
| Mossverse · Alpha | 부속서 A의 Beta, 부담당자 미지정 | Beta와 제3조 예외 유지. Alpha는 읽기 전용 보관 예정(§5) |
| SignalMap | 부속서 A의 Beta, Core 지향, 부담당자 미지정 | Beta와 제3조 예외 유지 |
| SIGNINE | 12/1 Lab 신규 등재. 배포·복구 권한을 가진 부담당자는 확인 전이라고 registry에 적음 | Lab 유지. 2027년 3월 월검토에서 이용 지표와 함께 다시 봄 |
| Physical Simulation Lab | 12/15 Lab 신규 등재. 정적 GitHub Pages 초기 연구 공개 | Lab 유지 |

담당자와 부담당자 두 사람의 배포·복구 권한을 모두 확인하기 전에는 Core로 승격하지 않습니다. SIGNINE과 Physical Simulation Lab은 Lab이므로 Beta 예외 8개에 포함하지 않습니다.

### 3. 11월에 남긴 차이의 처리 결과

[11월 월검토](https://github.com/mossland/Disclosure-and-Materials/blob/main/disclosures/2026/2026-11-25_lifecycle-monthly-review.md) §3·§4의 후속입니다. 실제 정정과 사유를 붙인 유지·예외 결정을 구분했습니다. 재확인만 한 항목은 정정 실적에 넣지 않았습니다.

| 항목 | 12월 28일까지 확인한 사실 | 처리 결과와 남은 일 |
|---|---|---|
| BRIDGE | [README](https://github.com/MosslandOpenDevs/bridge-2026#readme)는 보관 전환일을 미정으로 안내하며, 12월 13일 작성 방식 표시를 추가했습니다(§4). | 읽기 전용 보관 예정 유지. 동결과 등급 변경은 시행 전입니다. |
| Algora | `archived: true`와 정지 시각(`2026-10-12T03:04:37Z`)이 유지됩니다. 11월과 12월 28일 관측 시점까지 공개 보존 정리 실행 기록은 0건입니다. | 10월 1–11일 삭제·9월 내용 가림·결론 문서 목록 미복원의 처리 방침을 아래에서 확정했습니다. registry 사유의 `best-effort-frozen` 표현은 [links #49](https://github.com/MosslandOpenDevs/links/pull/49)로 정정했습니다. 다만 links 화면의 ‘실험’ 칩, `llms.txt`의 Labs 묶음 표기, Passport 메인 화면의 ‘실험 단계’ 칩은 2027년 1월 분류 기준 정비 대상으로 남아 있습니다. |
| Alpha 백업 | 12월 2일 운영 장비 밖에 사본 한 벌을 보관했고 해시·무결성 검사를 통과했습니다. 12월 28일 상세 점검에서도 `db_backup: warn`이 유지됩니다. | 정기 외부 복제는 사유를 붙인 예외로 결정했습니다(아래). 복원·롤백 시험은 미실시입니다. |
| Alpha 브리프·메모 | 12월 28일 조회에서 9월 14일 [국문](https://alpha.moss.land/brief/2026-09-14)은 HTTP 200, [영문](https://alpha.moss.land/en/brief/2026-09-14)은 404이며 `sitemap.xml`에 해당 영문 주소 링크는 0건입니다. registry 메모는 11월 25일 관측값 2,698개를 인용합니다. | 보관 전환 예정 서비스이므로 누락된 1일치 영문 번역을 새로 작성하지 않고 국문 본문만 유지하기로 확정했습니다(사유를 붙인 유지). registry 메모의 색인 수(2,977개)와 기준일(2026-12-28)은 [links #49](https://github.com/MosslandOpenDevs/links/pull/49)로 갱신했습니다. |
| Mossland Signal | 12월 28일 조회에서 상태 응답의 `signalCount`는 52개이며, [홈](https://signal.moss.land/) 초기 HTML에는 `00`과 기본 AI 안내·정책 링크가 있습니다. | 초기 HTML의 `00`은 클라이언트 렌더링 로딩 초기값이며 실화면에서는 실제 수치가 표시되고 보관 전환 예정이라 서버 렌더링 개편 실익이 없어 현행 유지로 결정했습니다(사유를 붙인 유지). Lab 등급을 알리는 ‘실험’ 표시는 유지합니다. links README의 표시 제거 예시는 [links #49](https://github.com/MosslandOpenDevs/links/pull/49)로 정정했습니다. |
| City | 12월 28일 상태 응답이 자매 서비스 6개를 모두 `ok`로 집계합니다. | 10월 안내 정정을 유지합니다. 이 응답으로 자정 기록 기능의 가동을 판단하지 않았습니다. |
| Media | 사이트는 종료됐고 SignalMap이 편집 기준을 이어받았습니다. | registry의 `Absorbed into SignalMap` 문구를 [links #49](https://github.com/MosslandOpenDevs/links/pull/49)로 ‘서비스는 종료했고 SignalMap은 편집 기준을 이어받았다’는 취지로 정정했습니다. |
| MOSS.AO 상태 주소 | 12월 28일 [기본 응답](https://ao.moss.land/api/health)은 `ok`, [별도 상태 응답](https://ao.moss.land/api/status)은 `operational`이며 두 유료 단계 모두 `enabled: false`입니다. | `/api/health`는 경량 생존 확인 전용으로 유지하고, 유료 단계와 하위 구성요소 상태는 `/api/status`에서 확인하도록 공개 안내를 보완하기로 결정했습니다(사유를 붙인 유지). |
| 대시보드 | 시장 영역의 유통량 표기를 12월 3일 정정했습니다. | 공개 응답 밖의 유통 일정 영문 설명은 미확인입니다(§4). |
| AI 안내와 승인 표현 | 12월 24일 `alpha #50`으로 Alpha `/agents` 초기 HTML에 정책 링크를 반영했으나 나머지 4개 페이지는 미반영입니다. MOSS.AO `/projects`의 `approved` 표현은 유지됩니다. | 서비스별 확인 결과와 공개 문서 표시 정정·보완 대상을 §4에 적었습니다. |
| registry 검토 시각 | 12월 28일 08:26 KST 기준 `lifecycleReviewedAt`은 `2026-11-25T05:49:01Z`입니다. | [links #49](https://github.com/MosslandOpenDevs/links/pull/49)로 12월 28일 08:26:23 KST 기준 시각(`2026-12-27T23:26:23Z`)으로 갱신했습니다(§6). |

#### Alpha의 백업 예외와 남은 위험

9월 월검토 §5-⑥에서 이월한 항목입니다. 재단은 12월 2일 Alpha의 읽기 전용 보관 방향을 정하면서, 전환 전까지는 일일 사본을 같은 운영 장비에 유지하고 별도의 정기 외부 복제는 설정하지 않기로 결정했습니다(사유를 붙인 예외). 계속 쌓이는 데이터를 장기 운영하는 대신 보관 전환에 필요한 시점의 기록을 따로 확보하는 방식을 택했습니다.

브리프, Ask 답변, AI 페르소나 글, 가격 예측과 결과를 포함한 12월 2일 사본 한 벌을 운영 장비 밖에 보관했습니다. SHA-256이 원본과 같았고 무결성 검사도 통과했습니다. 이 사본에는 이후 변경분이 없으므로 전환 직전에 한 번 더 보관할 계획입니다. 사본으로 서비스를 복원하거나 이전 상태로 되돌리는 시험은 하지 않았습니다. 전환 전 운영 장비를 잃으면 마지막 외부 사본 이후 기록을 잃을 수 있으며, 상세 상태 응답의 `db_backup: warn`은 전환 때까지 유지됩니다.

#### Algora의 보존 상태와 과거 삭제·가림 처리 방침

[MIP-1 최초 분류](https://github.com/mossland/Disclosure-and-Materials/blob/main/disclosures/2026/2026-09-02_mip-1-lifecycle-policy-vote-results.md#L75-L90)에서 Algora는 9월 2일 Archive로 분류됐습니다. 실제 읽기 전용 전환은 10월 12일 12:04 KST(`2026-10-12T03:04:37Z`)였습니다. 12월 28일에도 상태 응답은 `archived: true`였습니다.

[공개 보존 정리 기록](https://algora.moss.land/api/activity?type=SYSTEM_STATUS) 중 10월 1–11일의 11회 실행이 보고한 삭제량은 합계 171,041행입니다. 11월과 12월 28일 관측 시점까지의 추가 실행 기록은 0건이었습니다. 전환 이전 재시작 때 소실된 결론 문서의 공개 목록은 원본 소실로 복원할 수 없어 미복원으로 확정했으며, 현재 남아 있는 기록을 보존합니다.

- **10월 1–11일 삭제 처리 방침:** 9월 2일 Archive 분류 이후, 10월 1일부터 11일까지 자동 정리 과정에서 171,041행이 삭제되었습니다. 이는 삭제를 별도 안건으로 다루도록 한 MIP-1 원칙에서 이탈한 사례입니다. 이미 발생한 삭제를 사후 의결로 소급 승인할 수 없고 현재 추가 삭제를 추진하지 않으므로, 별도 추인 안건을 상정하지 않고 경위와 영향을 공개하며 남아 있는 자료를 보존하기로 결정했습니다. 향후 삭제는 별도 안건으로 다룹니다.
- **9월 내용 가림 처리 방침:** 9월에 기록한 내용 가림과 중립 안내문 전환은 MIP-1의 서비스 종료·삭제 절차가 아니라 개인정보와 권리 보호를 위한 자체 사유에 따른 조치로 유지합니다.

#### 12월의 주요 변경

| 날짜(KST) | 대상 | 반영한 내용 | 공개 확인 경로 |
|---|---|---|---|
| 12/1 | SIGNINE | Lab 등재와 공개 이름 확정 | [links #41](https://github.com/MosslandOpenDevs/links/pull/41) · [links #42](https://github.com/MosslandOpenDevs/links/pull/42) |
| 12/3 | Mossland · Disclosure | 홈페이지·공시 센터 개편, SIGNINE 카드와 Algora 보존 안내, 시장 영역 문구 정정 | [홈페이지](https://www.moss.land/) · [공시 센터](https://disclosure.moss.land/) |
| 12/3 · 12/7 | SignalMap | 검색·AI 수집기 안내 정리 후 대표 화면에 보안 헤더 5종 반영 | [수집기 안내](https://signalmap.moss.land/robots.txt) · [대표 화면](https://signalmap.moss.land/) |
| 12/6 | MOSS.AO | 유료 모델 생성 중단, 공시와 공식 홈 연혁의 AO 설명 정정 | [agentic-orchestrator #5102](https://github.com/MosslandOpenDevs/agentic-orchestrator/pull/5102) · [상태 응답](https://ao.moss.land/api/status) · [홈페이지](https://www.moss.land/) |
| 12/7 | Passport | 개인정보처리방침 v1.3 개정 | [Passport 개인정보처리방침](https://passport.moss.land/privacy) |
| 12/7 | links · City · Monitor · 관련 문서 | AO 생성 중단을 registry 메모, 화면과 소개문에 반영 | [links #43](https://github.com/MosslandOpenDevs/links/pull/43) · [City](https://city.moss.land/) · [pixel-agent-lab #34](https://github.com/MosslandOpenDevs/pixel-agent-lab/pull/34) · [MosslandDeveloperSupportProgram #8](https://github.com/MosslandOpenDevs/MosslandDeveloperSupportProgram/pull/8) · [MossDAO #6](https://github.com/MosslandOpenDevs/MossDAO/pull/6) · [mossland/Projects #8](https://github.com/mossland/Projects/pull/8) |
| 12/10 | Q1 · Q2 리포트 | Q1 v2.3 · Q2 v1.5 정정 발행(Q3 파일 무변경) | [Disclosure-and-Materials #39](https://github.com/mossland/Disclosure-and-Materials/pull/39) |
| 12/10 | links 등 4개 저장소 | 에이전트 보증 프로필의 상시 검사 종료 및 기록 보존 | [links #45](https://github.com/MosslandOpenDevs/links/pull/45) |
| 12/11 | 공식 블로그 | SIGNINE 국·영문 소개 글 게시(§6) | [국문](https://medium.com/mossland-blog/%EC%8B%9C%EA%B7%B8%EB%82%98%EC%9D%B8-%EC%A7%80%ED%91%9C%EB%8A%94-%ED%95%9C%EA%B3%B3%EC%97%90-%EC%95%8C%EB%A6%BC%EC%9D%80-%EB%82%B4-%EC%A1%B0%EA%B1%B4%EB%8C%80%EB%A1%9C-ac092d30f0de) · [영문](https://medium.com/mossland-blog/introducing-signine-62dc0f920c8d) |
| 12/13 | 공개 저장소 11곳 | 문서 26개의 작성 방식과 정책 링크 보완 | §4 공개 문서의 AI 작성 표시 정정 |
| 12/14 | Q3 리포트 · TRACKING | Q3 보고서 v1.0.1 문구 정정(수치 무변경) 및 `TRACKING.md` 말미 AI 표시 추가 | [Disclosure-and-Materials #41](https://github.com/mossland/Disclosure-and-Materials/pull/41) · [Disclosure-and-Materials #42](https://github.com/mossland/Disclosure-and-Materials/pull/42) |
| 12/15 | Physical Simulation Lab · 공시 README · Agora | `physical-sim-lab` Lab 등재(v1.1.3), 공시 루트 README TRACKING 링크 추가, Agora README AI 표시 보완 | [links #46](https://github.com/MosslandOpenDevs/links/pull/46) · [Disclosure-and-Materials #43](https://github.com/mossland/Disclosure-and-Materials/pull/43) · [Agora #10](https://github.com/MosslandOpenDevs/Agora/pull/10) |
| 12/17 | links | `github-mossland` 영문 표기를 공식 프로필 소개와 일치하도록 정정 | [links #48](https://github.com/MosslandOpenDevs/links/pull/48) |
| 12/24 | Alpha · 공개 저장소 | Alpha `/agents` 푸터와 README의 기존 안내 문구를 정책 v1.0 링크로 교체, 공개 저장소 README 표시 정비 및 휴면 저장소 2곳 GitHub 보관 전환 | [alpha #50](https://github.com/MosslandOpenDevs/alpha/pull/50) · §4 후속 정정 |

**MOSS.AO 운영.** 로컬 모델 토론은 계속됩니다. 12월 6일 유료 모델을 쓰는 2차 검토를 중단하면서 누적 기획안은 304건에서 멈췄습니다. 사이트와 기존 기록은 계속 열려 있고 등급은 Lab입니다.

### 4. Q3 보고서에서 넘겨받은 공개 후속

#### AI 표시와 설명 정정

[AI 생성 콘텐츠 표시 정책 v1.0](https://github.com/mossland/Disclosure-and-Materials/blob/main/disclosures/2026/2026-09-16_ai-content-labelling-policy.md)에 따라 서비스 화면과 발행물의 표시를 구분해 확인했습니다.

| 대상 | 12월 28일 확인 결과 | 처리 상태와 후속 확인 |
|---|---|---|
| Alpha | 12월 24일 [alpha #50](https://github.com/MosslandOpenDevs/alpha/pull/50)으로 [페르소나(`/agents`)](https://alpha.moss.land/agents) 하단의 기존 안내 문구를 정책 v1.0 링크로 교체했고, 12월 28일 해당 페이지의 초기 HTML에서 정책 링크를 확인했습니다. 반면 [홈](https://alpha.moss.land/) · [영문 홈](https://alpha.moss.land/en) · [Ask](https://alpha.moss.land/ask) · [BTC](https://alpha.moss.land/asset/btc) 4개 페이지의 초기 HTML에서는 공통 표준 안내와 정책 링크를 찾지 못했습니다. Ask의 AI 답변·예시 질문 표시, 페르소나의 자동 생성·사람 검토 없음 안내, 가격 예측 자동 기록 설명은 유지됩니다. | 확인한 5개 페이지 중 `/agents` 1곳에만 정책 링크가 반영됐습니다. 나머지 4개 페이지의 전역 공통 표준 안내와 가격 판단 추가 주의 문구는 미반영으로 유지합니다. 읽기 전용 보관 예정 방향에 따라 전역 UI 신규 개발을 시행하지 않으며 새 완료일을 정하지 않았습니다. |
| MOSS.AO | 12월 28일 조회에서 [기획안 화면](https://ao.moss.land/projects)에 기본 AI 안내와 정책 링크가 있고 `approved` 표현도 남아 있습니다. 홈페이지의 프로젝트 연혁은 자동 승인과 사람 승인을 구분합니다. | AO 자체 화면에 자동 승인과 사람 판단의 구별을 반영하는 작업은 미이행입니다. 기존 기획안의 상태만으로 사람이 채택했다고 볼 수 없으며 새 완료일을 정하지 않았습니다. |
| 8월 28일 AO 소개 글 | [국문](https://medium.com/p/7d2175e1714f)과 [영문](https://medium.com/p/3081df113e3e)의 11월 6일 정정 안내가 RSS에 남아 있습니다. | 원래 제목과 본문의 사람 선택 관련 표현은 유지됩니다. |
| 10월 Medium 글 4건 | 두 주제의 국·영문에 작성 방식과 정책 링크가 유지됩니다. | 12월 28일 공식 RSS 재확인 |
| 11월 25일 [김장 봉사 글](https://medium.com/p/83b1c50eed76) | 12월 13일과 12월 28일 공식 RSS에서 ‘AI 보조 · 사람 검토’ 표시와 정책 v1.0 링크를 확인했습니다. | 누락을 처음 인지한 날과 표시를 추가한 시각은 확인되지 않아 §7의 7일 기한 준수 여부는 판단하지 않았습니다. |
| 12월 Medium 신규 글 6건 | 12월 11일 SIGNINE 소개 글([국문](https://medium.com/mossland-blog/%EC%8B%9C%EA%B7%B8%EB%82%98%EC%9D%B8-%EC%A7%80%ED%91%9C%EB%8A%94-%ED%95%9C%EA%B3%B3%EC%97%90-%EC%95%8C%EB%A6%BC%EC%9D%80-%EB%82%B4-%EC%A1%B0%EA%B1%B4%EB%8C%80%EB%A1%9C-ac092d30f0de) · [영문](https://medium.com/mossland-blog/introducing-signine-62dc0f920c8d)), 12월 22일 디지털자산기본법([국문](https://medium.com/mossland-blog/%EA%B5%AD%ED%9A%8C%EC%97%90-%EB%B0%9C%EC%9D%98%EB%90%9C-%EB%94%94%EC%A7%80%ED%84%B8%EC%9E%90%EC%82%B0%EA%B8%B0%EB%B3%B8%EB%B2%95-%EC%BD%94%EC%9D%B8-%EC%9D%B4%EC%9A%A9%EC%9E%90%EC%97%90%EA%B2%8C-%EB%AC%B4%EC%97%87%EC%9D%B4-%EB%8B%AC%EB%9D%BC%EC%A7%88%EA%B9%8C-7e98b980ec8c) · [영문](https://medium.com/mossland-blog/what-koreas-proposed-digital-asset-basic-act-would-change-for-crypto-users-9dcc03ed429e)), 12월 24일 꼭두(Kokdu) 개발 노트([국문](https://medium.com/mossland-blog/%EA%BC%AD%EB%91%90-kokdu-%EA%B0%9C%EB%B0%9C-%EB%85%B8%ED%8A%B8-%EA%B7%B8%EB%A6%BC-%EC%86%8D-%EC%BA%90%EB%A6%AD%ED%84%B0%EB%A5%BC-%EC%9B%B9%EC%97%90%EC%84%9C-%EC%9B%80%EC%A7%81%EC%9D%B4%EA%B8%B0%EA%B9%8C%EC%A7%80-7497b323db63) · [영문](https://medium.com/mossland-blog/kokdu-dev-notes-making-an-illustrated-character-move-on-the-web-d23eb8e282c1)) 모두 12월 28일 [공식 RSS](https://medium.com/feed/mossland-blog)에서 작성 방식 표시와 정책 v1.0 링크를 확인했습니다. | SIGNINE 두 글은 12월 11일 게시 당일 RSS에 표시가 없었으나 12월 12일까지 보완됐습니다(정확한 추가 시각 미확인). 12월 22일·24일 글 4건은 12월 28일 RSS에서 표시를 확인했습니다. |

11월 미이행 항목 가운데 대시보드 시장 표기는 정정했습니다. Alpha의 공통 표준 안내는 정책 §9의 순차 반영 대상이며 일괄 적용 기한이 없습니다. 페르소나 가격 안내와 AO의 승인 표현은 이용자가 출력을 해석하는 데 필요한 추가 설명입니다.

#### 공개 문서의 AI 작성 표시 정정

12월 12일에 확인한 38개 파일 중 **26개의 본문을 12월 13일에 정정했습니다.** 보관·동결 문서 10개는 이 월검토에서 안내하고, 코드 예시 2개는 기존 커밋의 표시를 인정했습니다. [11월 월검토](https://github.com/mossland/Disclosure-and-Materials/blob/main/disclosures/2026/2026-11-25_lifecycle-monthly-review.md#L98)에 기록한 일부 누락은 11월 3일을 인지일로 잡아도 정책 §7의 정정 기한인 11월 10일을 넘겼습니다. 12월 14일 이후의 추가 정정과 신규 확인 사항은 기존 26개 집계에 합산하지 않고 시점별로 분리해 기록합니다.

**12월 13일 본문 정정 26개.** 공개 저장소 11곳의 README 16개와 기타 문서 10개에 누락된 작성 방식과 정책 링크를 추가했습니다. 담당자가 문서 전체와 주요 사실을 확인한 뒤 해당 수정분에 ‘AI 보조 · 사람 검토’를 표시했습니다. 12월 6–7일 MOSS.AO 관련 변경 때 표시가 빠진 README 8개도 여기에 포함됩니다.

[.github #8](https://github.com/MosslandOpenDevs/.github/pull/8) · [MossDAO #7](https://github.com/MosslandOpenDevs/MossDAO/pull/7) · [MosslandDeveloperSupportProgram #9](https://github.com/MosslandOpenDevs/MosslandDeveloperSupportProgram/pull/9) · [StoryVerse #3](https://github.com/MosslandOpenDevs/StoryVerse/pull/3) · [mossland-promptfolio #3](https://github.com/MosslandOpenDevs/mossland-promptfolio/pull/3) · [bridge-2026 #51](https://github.com/MosslandOpenDevs/bridge-2026/pull/51) · [agentic-orchestrator #5105](https://github.com/MosslandOpenDevs/agentic-orchestrator/pull/5105) · [pixel-agent-lab #35](https://github.com/MosslandOpenDevs/pixel-agent-lab/pull/35) · [links #47](https://github.com/MosslandOpenDevs/links/pull/47) · [mossland/Projects #9](https://github.com/mossland/Projects/pull/9) · [Disclosure-and-Materials #40](https://github.com/mossland/Disclosure-and-Materials/pull/40)

정정한 문서 중 [공시 목록 README](https://github.com/mossland/Disclosure-and-Materials/blob/f9726dd2661fbce2dc9f7ad8a3f8f2edae7bdc25/README.md#L186-L187)에는 9월 17일 정책 시행 이후 추가하거나 수정한 일부 목록 항목에 한해 AI 보조와 사람 검토 사실을 국·영문으로 표시했습니다. 연결된 공시 본문은 변경하지 않았습니다.

**12월 14–15일 후속 정정.** 12월 14일 [Disclosure-and-Materials #42](https://github.com/mossland/Disclosure-and-Materials/pull/42)로 `disclosures/TRACKING.md` 말미에 AI 작성 표시와 정책 링크를 추가했고(기존 표 무변경), 12월 15일 [MosslandOpenDevs/Agora #10](https://github.com/MosslandOpenDevs/Agora/pull/10)으로 12월 11일 PR #9 수정분에 누락된 작성 방식 표시와 정책 링크를 보완했습니다(정책 §7 7일 기한 내 정정).

**12월 24일 후속 정정과 공개 저장소 정비.** 기존 12월 13일 집계(26개)와 별도로 아래 공개 저장소 문서의 표시를 정비했습니다.
- [MosslandOpenDevs/alpha #50](https://github.com/MosslandOpenDevs/alpha/pull/50): `README.md`의 기존 안내 문구를 정책 v1.0 링크로 교체하고, 12월 정정분에 한정한 `AI-assisted · human-reviewed` 표시를 추가했습니다(Alpha 전체 콘텐츠로 확장하지 않음).
- 신규 공개 연구 저장소 3곳(`voting-lab`·`parallel-cities-oss`·`kokdu`)과 `physical-sim-lab` 다국어 README(`README.md`·`README.ko.md`·`README.ja.md`)에서 12월 28일 기준 작성 방식 표시와 정책 v1.0 링크를 확인했습니다(`kokdu`는 [kokdu #1](https://github.com/MosslandOpenDevs/kokdu/pull/1)·[#2](https://github.com/MosslandOpenDevs/kokdu/pull/2)로 보완). 위 신규 연구 저장소 3곳은 공식 registry의 19개 서비스에 포함되지 않습니다.
- 휴면 공개 저장소 2곳([mossland-city-life-sim #1](https://github.com/MosslandOpenDevs/mossland-city-life-sim/pull/1), [awesome-korean-crypto-ai #5](https://github.com/MosslandOpenDevs/awesome-korean-crypto-ai/pull/5))에 유지보수 종료 안내와 작성 방식 표시를 반영한 뒤 GitHub 저장소를 보관(Archive) 상태로 전환했습니다. 이는 GitHub 저장소 관리 조치이며, 공식 registry의 생명주기 Archive 서비스 2개(Algora·Media)와 별개입니다.

**12월 28일 추가 확인 대상(계정 프로필 README 1건).** 공식 GitHub 계정 프로필 README(`mossland/mossland`)는 12월 24일 AI 보조로 일부 표현과 배지 속성을 수정했습니다([mossland/mossland #2](https://github.com/mossland/mossland/pull/2)). AI 보조 사실과 README에 작성 방식 표시를 추가하지 않았다는 점은 PR 본문에 적혀 있으며, 12월 28일 월검토에서 이 README를 표시 보완 대상으로 분류했습니다. 이후 12월 30일 [mossland/mossland #3](https://github.com/mossland/mossland/pull/3)로 README 말미에 12월 수정분 작성 방식 표시와 정책 v1.0 링크를 추가했습니다(12월 24일 #2 병합 당시 미추가 이력은 정책 §7에 따라 보존합니다). 이 검토는 공개 저장소 전체의 표시 완료를 주장하지 않습니다.

**보관·동결 문서 10개의 작성 방식 안내.** 아래 수정분은 변경 커밋에 AI 공동 작성 기록이 있었지만 독자에게 보이는 작성 방식 표시가 빠져 있었습니다. 이 안내는 해당 수정분에 한정합니다. 커밋 기록만으로 당시의 사람 검토 여부를 확인할 수 없습니다.

| 저장소 | 원문과 해당 위치 | 파일 수 | 수정 내용과 근거 |
|---|---|---:|---|
| Algora | [README.md](https://github.com/MosslandOpenDevs/Algora/blob/b4f4c66c6a2a215cb62f55eb6f9c9cc5572c4a72/README.md#L10) · [README.ko.md](https://github.com/MosslandOpenDevs/Algora/blob/b4f4c66c6a2a215cb62f55eb6f9c9cc5572c4a72/README.ko.md#L10) · [CHANGELOG.md](https://github.com/MosslandOpenDevs/Algora/blob/b4f4c66c6a2a215cb62f55eb6f9c9cc5572c4a72/CHANGELOG.md#L13) | 3 | 보관 상태와 변경 이력 · [Algora #52](https://github.com/MosslandOpenDevs/Algora/pull/52) · [#53](https://github.com/MosslandOpenDevs/Algora/pull/53) |
| agentic-assurance-profile | [README.md](https://github.com/MosslandOpenDevs/agentic-assurance-profile/blob/93af1723a54d7750322962616112dcad0333c36d/README.md#L10) · [README.ko.md](https://github.com/MosslandOpenDevs/agentic-assurance-profile/blob/93af1723a54d7750322962616112dcad0333c36d/README.ko.md#L12) | 2 | 검증 체계의 운영 종료와 보관 안내 · [agentic-assurance-profile #84](https://github.com/MosslandOpenDevs/agentic-assurance-profile/pull/84) |
| governance-sandbox | [README.md](https://github.com/MosslandOpenDevs/governance-sandbox/blob/560e25a1c18fc8742316cdc83932b1e60a9f478a/README.md#L12) · [CHANGELOG.md](https://github.com/MosslandOpenDevs/governance-sandbox/blob/560e25a1c18fc8742316cdc83932b1e60a9f478a/CHANGELOG.md#L10) · [docs/ROADMAP.md](https://github.com/MosslandOpenDevs/governance-sandbox/blob/560e25a1c18fc8742316cdc83932b1e60a9f478a/docs/ROADMAP.md#L3) | 3 | 검증 결과와 보관 전환 · [governance-sandbox #2](https://github.com/MosslandOpenDevs/governance-sandbox/pull/2) |
| study-os | [README.md](https://github.com/MosslandOpenDevs/study-os/blob/69adc7e777ede121d64db3cc221665458f7f7c00/README.md#L9) | 1 | 유지 조건과 보관 사유 · [study-os #31](https://github.com/MosslandOpenDevs/study-os/pull/31) |
| links | [AGENTIC_ASSURANCE.md](https://github.com/MosslandOpenDevs/links/blob/34df49b18bffa710f868ca3d3964194643b3a143/AGENTIC_ASSURANCE.md#L3) | 1 | 12월에 추가한 동결 안내 문단 · [links #45](https://github.com/MosslandOpenDevs/links/pull/45) |

12월 13일에 처음 네 저장소의 문서 9개는 읽기 전용 보관 상태를 유지하기로 했습니다. links의 문서 1개는 [기록 동결 방침](https://github.com/MosslandOpenDevs/links/blob/74ba29cd159c35ac1be8776698a351407c0289d4/AGENTS.md#L3-L10)에 따라 그대로 둡니다. [links README 정정](https://github.com/MosslandOpenDevs/links/pull/47)은 README에만 적용됩니다. 이 가운데 12월 10일 변경분은 보관 문서 6개와 links 동결 기록 1개입니다. 이 7개와 앞서 확인한 Algora 문서 3개는 원본을 보존하기 위해 정책 §5에 따라 이번 월검토에서 작성 방식과 수정 근거를 안내합니다. 안내일은 이 월검토의 발행일입니다. 10개 모두 원문 정정 건수에서 제외하며, 정책 §7의 7일 내 정정으로 집계하지 않습니다.

**Algora 코드 예시 2개.** [ARCHITECTURE.md](https://github.com/MosslandOpenDevs/Algora/blob/b4f4c66c6a2a215cb62f55eb6f9c9cc5572c4a72/ARCHITECTURE.md#L301-L302) · [ARCHITECTURE.ko.md](https://github.com/MosslandOpenDevs/Algora/blob/b4f4c66c6a2a215cb62f55eb6f9c9cc5572c4a72/ARCHITECTURE.ko.md#L301-L302)의 [변경 내역](https://github.com/MosslandOpenDevs/Algora/pull/53)을 확인했습니다. 국·영문 모두 코드 블록 안의 이벤트 이름과 인증 관련 주석만 두 줄씩 바뀌었습니다. 이 변경에 한해 정책 §5의 코드 표시 기준을 적용해 커밋의 AI 공동 작성 기록으로 갈음했습니다. 두 파일의 설명문은 그대로 보존했습니다.

#### ④-1 대시보드와 보고서의 공통 데이터

**분기 카드와 공개 자료.** 12월 28일 08:26 KST [공시 대시보드](https://disclosure.moss.land/) 배포 파일에서 Q3 카드가 가리키는 [개발 집계 파일](https://mossland.github.io/Disclosure-and-Materials/disclosures/2026-q3/development-data.json)의 주소와 고정 SHA-256을 다시 확인했습니다. 공개 파일에서 계산한 값과 같았습니다.

`bbc756a2135a2904b1ac1775d1fd85bd81a7feb53c166117fdc53aa9d4fde4f5`

**시장 표기.** 12월 3일 유통량과 총발행량의 비율에서 ‘24h’를 뺐습니다. 12월 28일 화면과 배포 파일에서도 국문 ‘유통량/총발행량’과 영문 ‘Circ / Total Supply’를 확인했습니다. 거래량 비율에는 24시간 표시가 남아 있습니다. [국문](https://disclosure.moss.land/api/expected_release)·[영문](https://disclosure.moss.land/api/expected_release?lang=en) 유통 일정 응답은 각각 2행이고 설명이 모두 있었습니다. 10월에 기록한 공개 응답 밖 다른 행의 영문 설명은 이번 조회로 확인할 수 없었습니다.

**GOPAX 화면과 공개 API.** 12월 28일 08:26 KST 기준 관측에서는 공시 화면의 중립 안내(‘고팍스 시세 없음’)와 함께 [수집 상태(`data-freshness`)](https://disclosure.moss.land/api/data-freshness) 수집기가 `suspended`(`pair_unavailable`, HTTP 404 code 10059)였고, Q3 §2.4가 인용한 거래소 공개 시세 API도 HTTP 404였으며, [GOPAX 지정 시세 API](https://disclosure.moss.land/api/getTickerKrw?exchange=gopax)는 11월 6일 과거값을 반환했습니다. 이후 12월 29일 06:35 KST 및 12월 30일 09:51 KST 후속 관측에서는 공시 수집기가 `active`(수집기 전환 기록 시각 12월 28일 13:00 KST) 상태였고 거래소 공개 시세 API와 지정 시세 API가 다시 응답함을 확인했습니다. 다만 정상 응답을 받은 12월 29일–30일 각 확인 시점에 공개 API의 24시간 거래량은 0이었고, 거래소 공개 체결 API의 마지막 체결 기록은 2026년 10월 1일이었습니다. 공시 화면에 표시되는 GOPAX 가격은 거래소 API 반환값을 표시한 것이며, 실제 거래 재개나 거래지원 정상화를 확인하는 근거가 되지 않습니다. 거래지원 상태와 사유 판단은 거래소 공식 공지를 따릅니다. registry의 외부 링크 항목 `gopax` 상태(`operational`)는 19개 생명주기 대상 밖 외부 링크로 이번 회차에는 변경하지 않았으며 2027년 1월 회차에서 다시 확인합니다.

12월 10일 [Q1 리포트 v2.3과 Q2 리포트 v1.5](https://github.com/mossland/Disclosure-and-Materials/pull/39)가 발행됐습니다. 개발 집계 범위 등 정정 내역은 각 리포트의 개정 이력에 있습니다. 해당 개정에서 Q3 파일은 바꾸지 않았습니다.

#### ④-4 온체인 산출 근거의 공개 확인

12월 28일 08:26 KST에 아래 7개 공개 파일 모두 HTTP 200으로 응답했습니다. 이 가운데 **근거 파일 6개**의 SHA-256은 [10월 월검토](https://github.com/mossland/Disclosure-and-Materials/blob/main/disclosures/2026/2026-11-02_lifecycle-monthly-review.md) 때 기록한 원본 값과 모두 일치했습니다. **Q3 보고서 본문(`index.html`)**은 12월 14일 [Disclosure-and-Materials #41](https://github.com/mossland/Disclosure-and-Materials/pull/41)(커밋 `aca797da`)로 검토 범위 서술과 영문 작성 방식 표시만 v1.0.1로 정정됐으며(수치·표·결론 무변경), 12월 28일 관측 SHA-256이 v1.0.1 개정본과 일치했습니다(`1543c102ce00eb8fd619bff2ee6b650ea37897e0205a2efb1ea27dd321f76e1b`). 파일의 동일성을 확인했으며 개발 집계나 온체인 수량을 새로 산출하지 않았습니다.

[Q3 보고서(v1.0.1)](https://mossland.github.io/Disclosure-and-Materials/disclosures/2026-q3/) · [안건 자격](https://mossland.github.io/Disclosure-and-Materials/disclosures/2026-q3/agora-eligibility.json) · [개발 집계](https://mossland.github.io/Disclosure-and-Materials/disclosures/2026-q3/development-data.json) · [개발 집계 해시](https://mossland.github.io/Disclosure-and-Materials/disclosures/2026-q3/development-data.json.sha256) · [온체인 수량](https://mossland.github.io/Disclosure-and-Materials/disclosures/2026-q3/onchain-supply.json) · [상태 JSON](https://mossland.github.io/Disclosure-and-Materials/disclosures/2026-q3/status-reading.json) · [상태 설명](https://mossland.github.io/Disclosure-and-Materials/disclosures/2026-q3/status-reading.md)

### 5. MIP-1 이행 기록과 Q4 과제

#### MIP-1 사후 사례 갱신

[Q3 보고서 §A.6](https://mossland.github.io/Disclosure-and-Materials/disclosures/2026-q3/#appA)의 수동 사후 사례 1건에 이번 검토 결과를 추가합니다. 신규 실시간 사례나 ④-2 에이전트 결정 사례로 더하지 않습니다.

| 항목 | 이번 회차 기록 |
|---|---|
| 의도한 변화 | 생명주기 등급, 운영 책임과 공개 설명이 실제 운영과 맞도록 관리 |
| 확인된 이행 | SIGNINE·Physical Simulation Lab Lab 등재, 19개 서비스 정리 방향 결정, MOSS.AO 유료 생성 중지, 시장 표기 정정, DNS 6곳 정리, Alpha 백업 예외 결정과 사본 확보, Algora 과거 삭제·가림 처리 방침 확정, 공개 문서 표시 정정, 계정 프로필 README 표시 보완 |
| 남은 부분 | 부담당자 예외, Alpha 4개 페이지와 AO 승인 표현, links 화면 Algora 칩·`llms.txt` 분류 기준 정비, 미등재 이름의 잔여 3곳, 보관 전환과 등급 변경 |
| 검증 범위 | AI 보조로 내부 실행 기록과 공개 응답을 대조했습니다. 독립 검증이나 MIP-1 전체 조항의 이행 완료로 집계하지 않습니다. |

#### 서비스 정리 방향

재단은 12월 2일 기존 18개 서비스의 정리 방향을 정했고, 12월 15일 등재한 Physical Simulation Lab을 유지(Lab)에 더해 19개 기준으로 관리합니다. **유지 9개(12월 15일 등재 1개 포함), 읽기 전용 보관 예정 6개, 2027년 1월 결정 2개, 이미 Archive 2개**입니다. 공시 의무와 보유자의 권리 기록, 다른 서비스가 읽는 데이터, 이용 현황과 운영 부담을 고려했습니다. 다시 만들 수 없는 기록은 전환 전에 보존하는 것을 원칙으로 합니다.

| 방향 | 서비스(현재 등급) | 사유 |
|---|---|---|
| 유지 (9) | Mossland · Disclosure · links (Beta) | 공시와 공식 안내를 제공하는 채널 |
| 유지 (9) | Passport · Agora (Beta) | 보유자의 인증·위임·의결 기록 |
| 유지 (9) | SignalMap (Beta) | 직접 이용이 확인돼 유지. 수집 범위는 2027년 1월 재검토 |
| 유지 (9) | Mossverse (Beta) | 이번 보관 전환 대상에서 제외 |
| 유지 (9) | SIGNINE (Lab) | 12/1 등재한 실험. 2027년 3월 월검토에서 다시 봄 |
| 유지 (9) | Physical Simulation Lab (Lab) | 12/15 등재한 정적 초기 연구 공개 |
| 읽기 전용 보관 예정 (6) | Alpha (Beta) | 관측된 웹 이용이 적고 이전 조건이 미충족. MCP는 보관 전환에 맞춰 종료할 계획이며 날짜는 미정 |
| 읽기 전용 보관 예정 (6) | BRIDGE (Lab) | 11월에 방향을 이미 공지. 제안이 모두 만료되고 결과가 없음 |
| 읽기 전용 보관 예정 (6) | MOSS.AO (Lab) | 유료 생성은 12/6에 먼저 중지. 사람이 채택한 결과가 확인되지 않음 |
| 읽기 전용 보관 예정 (6) | Mossland Signal (Lab) | 예측 원장을 보존한 뒤 새 AI 추정을 멈춤 |
| 읽기 전용 보관 예정 (6) | City (Lab) | 화면 대부분이 위 서비스들의 재표시 |
| 읽기 전용 보관 예정 (6) | Recipe (Lab) | 읽고 복사하는 콘텐츠라 서버 없이 제공 가능 |
| 2027년 1월 결정 (2) | Governance Monitor · NPC (Lab) | Monitor는 공식 홈 위젯이 읽는 통로, NPC는 대화 기록의 보존 기준을 먼저 정함 |
| 이미 Archive (2) | Algora · Media | 기록 보존과 설명 정정 진행(§3) |

동결 단계에서는 사이트와 기존 주소를 유지한 채 새 수집·생성·쓰기를 멈추는 방안을 검토합니다. **2027년 1월 중(1월 11–15일 예정 주간 기준) 서비스별 보존 준비와 영향 확인을 마친 대상부터 순차 진행하며, 준비가 미충족된 대상은 다음 회차로 순연합니다.** 개별 종료일과 등급 변경일은 실제 시행 회차의 월검토에 근거와 함께 공시합니다. 별도의 1월 보유자 안내 글 발행은 예고하지 않습니다. MIP-1에 따라 도메인·데이터·저장소 기록의 삭제에는 별도 안건이 필요합니다.

#### Q4 과제 ① · Alpha 이전 조건별 대조

[Q3 보고서 §13.1](https://mossland.github.io/Disclosure-and-Materials/disclosures/2026-q3/#s13)은 Alpha가 공개 관측 데이터 묶음(release)을 읽도록 하고, 주요 기능과 외부 AI 도구 연결 규격(MCP)의 SignalMap 이전을 다섯 조건으로 검토하도록 했습니다. **(1)–(4)는 미충족, (5)는 일부 확인에 그쳐 충족 여부 미확인**입니다. 이 결과는 이전 준비 상태를 나타내며, 서비스 장애를 뜻하지 않습니다.

| 조건 | 확인한 사실 | 결과와 한계 |
|---|---|---|
| (1) 브리프·Ask·시장 화면·출처 링크의 대체 경로 | 12월 1일 Alpha에서 날짜별 브리프, 자산 화면, 출처와 저장된 Ask 답변을 열었고, 12월 2일 17:04 KST 공개 화면 기준선을 보존했습니다. SignalMap에서 주제·영상·원본 링크를 따라갔습니다. | **미충족.** SignalMap에서 브리프·Ask·시장 화면을 대체할 경로를 만들지 않아 같은 작업을 완료할 수 없었습니다. |
| (2) 공통 ID·기준 시각·release 대조와 수신 실패 시 동작 | 공개 release 정보, Alpha의 상세 상태와 두 서비스의 입력 코드·문서를 대조했습니다. Alpha는 공개 데이터 묶음(release)을 사용하지 않습니다. | **미충족.** Alpha에서 사용 중인 공개 release와 기준 시각을 식별해 대조할 수 없습니다. ID 정합성, 수신 실패 시 마지막 정상 데이터 제공과 화면 표시도 검증하지 못했습니다. |
| (3) MCP 주소·메서드·도구명·응답 호환 | 12월 2일 17:05 KST에 현행 주소와 프로토콜 판(`2025-06-18`), 도구 12개 목록, 질문 도구를 제외한 11개 대표 응답을 보존했습니다. | **미충족.** 대체 MCP가 없어 주소·메서드·도구명·응답을 비교하지 못했습니다. |
| (4) 보존·복원·롤백 | §3의 데이터와 예측 이력을 대상으로 12월 2일 사본의 해시, 무결성, 표별 읽기 가능 여부를 확인했습니다. | **미충족.** 사본 보관까지 진행했고, 복원 기동과 롤백은 시험하지 않았습니다. |
| (5) 상태 확인과 실제 사용을 나눈 이용 영향·비용 비교 | 2026년 11월 1–30일(UTC) 접속 기록과 서비스 자체 기록을 집계했습니다. 전체 요청 약 56만 건 중 93%가 봇·프로그램이었고, 브라우저로 추정되는 방문은 82회(점검 방문 포함, 고유 이용자 수 아님)였습니다. MCP 주소 요청은 약 41만 8천 건으로 대부분 외부 상태 확인이었고, 질문 도구의 새 답변은 142건이었습니다. 같은 달 서비스 자체 집계 AI 호출 비용은 0.92달러였습니다. | **일부 확인 · 충족 여부 미확인.** 접속 기록만으로 전체 상태 확인과 도구 실행을 분리할 수 없었습니다. 질문 도구의 새 답변 142건은 전체 도구 실행 수를 나타내지 않습니다. 제공자 청구서와 서버 비용 배분은 확인하지 않았습니다. |

#### Q4 과제 ① · 시행과 보류 결정

**12월 2일 재단은 Alpha의 주요 기능과 MCP를 SignalMap으로 이전하는 방안을 보류했습니다.** 대체 경로, 공통 데이터 대조, 호환성, 복원·롤백 조건이 갖춰지지 않았기 때문입니다. 이용과 비용의 비교도 제한적입니다. Alpha는 기존 주소에서 읽기 전용으로 보관하는 방향을 택했습니다. 공개 release를 직접 읽고 수신 실패를 표시하는 기능은 구현하지 않았습니다.

**Alpha 기능과 MCP의 종료일은 정하지 않았습니다.** 1월의 동결 작업 예정 주간은 개별 기능의 종료일을 확정하지 않습니다. Q3 §13.1에 따라 미충족 사유를 남기고 종료일 결정은 보류합니다.

| 기능 | 보존하거나 종료하려는 범위 | 12월 28일 현재 |
|---|---|---|
| 날짜별 브리프 | 기존 주소·기록 보존, 신규 작성 중단 방향 | 전환 전 |
| 자산·주제·인물·사건·채널 탐색과 출처 | 기존 페이지·출처 링크 보존 | 전환 전 |
| Ask | 저장된 답변은 보존하고 새 질문 접수 종료 방향 | 종료일 미정 |
| AI 페르소나와 가격 예측 | 기존 글·예측 결과 보존, 새 생성 중단 방향 | 미결 예측의 채점 방식 미정 |
| ‘왜 움직였나’와 거시 지표 요약 | 기존 글 보존, 신규 생성 중단 방향 | 전환 전 |
| MCP 12개 도구 | SignalMap으로 이전하지 않고 Alpha의 보관 전환에 맞춰 종료하는 방향 | 종료일 미정 |
| 상태 응답 | 전환 때까지 유지 | 운영 중 |

이 결정은 이전 검토의 결과입니다. 실제 보관 전환은 아직 시행하지 않았고 등급도 Beta입니다.

#### Q4 과제 ② · 공식 안내와 실제 상태

12월 1일 기존 18개 서비스의 대표 기능과 이용자 안내를 점검했고, 12월 3일 홈페이지 개편과 12월 15일 Physical Simulation Lab 등재 이후 바뀐 설명을 반영해 12월 28일 홈페이지 카드, 공시 센터 목록, registry와 서비스별 공개 응답을 다시 대조했습니다. 아래는 관측한 화면의 범위입니다.

| 대조 대상 | 12월 28일 확인 결과 | 해석 |
|---|---|---|
| [홈페이지](https://www.moss.land/) 서비스 카드 | Beta 6 · Lab 9 · Archive 1. 표시한 **16개** 모두 registry 등급과 일치 | Mossland 자체, links, Media는 해당 카드 목록에 없습니다. 12월 15일 등재된 Physical Simulation Lab 반영과 보존 목록의 Algora를 확인했습니다. |
| [공시 센터](https://disclosure.moss.land/) 서비스 표 | Beta 7 · Lab 9 · Archive 1. 표시한 **17개** 모두 registry 등급과 일치 | links와 Media는 해당 표에 없습니다. Physical Simulation Lab 반영과 AO·BRIDGE·Algora 상태 표기를 확인했습니다. |
| 개별 서비스 | 상태 주소가 있는 17개에서 HTTP 200을 확인했고, Media는 종료 기록, Physical Simulation Lab은 정적 공개 페이지를 대조했습니다. | 이용자 작업의 성공 여부와 설명의 정확성은 각각 확인해야 합니다. |

**공식 안내 전반의 일치 여부는 아직 확정하지 않았습니다.** Media의 이전 범위, Signal의 초기 표시와 문서, Algora의 표시(links·Passport 포함), Alpha·AO의 설명 차이는 §3·§4에 기록했습니다. 9월과 10월에 처리한 항목은 이번 회차의 새 실적으로 세지 않습니다.

#### Q4 과제 ② · registry 밖 이름 13곳

[11월 월검토 §5](https://github.com/mossland/Disclosure-and-Materials/blob/main/disclosures/2026/2026-11-25_lifecycle-monthly-review.md)에서 11월 20일 고정한 13곳(11월 17일 인증서 투명성 기록 및 DNS A 레코드 기준)의 번호를 그대로 사용합니다. 이후 추가된 SIGNINE과 Physical Simulation Lab은 이 집계에 더하지 않았습니다. **호스트는 이름 대신 일련번호로 적고, 유형은 큰 분류만 적습니다.** 여기서 ‘정리’는 12월 2일 DNS에서 주소가 반환되지 않도록 조치한 뒤 확인했다는 뜻입니다.

| 일련번호 | 유형 | 처리 결과 | 기준일 | 비고 |
|---|---|---|---|---|
| H-01 | 폐지한 개발 환경 관련 주소 | 정리 | 2026-12-02 | 12/28 권한 DNS 4대 조회에서 A 레코드 없음 |
| H-02 | 등재 서비스 로그인 부속 주소 | 유지 | 2026-11-25 | 11월 회차 유지 확정(12월 DNS 재조회 대상 아님) |
| H-03 | 내부망 전용 주소 | 유지 | 2026-11-25 | 11월 회차 유지 확정(12월 DNS 재조회 대상 아님) |
| H-04 | 과거 서비스 부속 주소 | 변경 경위 미확인 | 2026-11-30 관측 | 11/17–30 사이 미반환 관측, 12/28 A 레코드 없음(정리 실적 미합산) |
| H-05 | 폐지한 개발 환경 관련 주소 | 정리 | 2026-12-02 | 12/28 권한 DNS 4대 조회에서 A 레코드 없음 |
| H-06 | 연결 서비스 없는 주소 | 정리 | 2026-12-02 | 12/28 권한 DNS 4대 조회에서 A 레코드 없음 |
| H-07 | 등재 서비스 기존 공식 링크 별칭 | 유지 | 2026-11-25 | 11월 회차 유지 확정(12월 DNS 재조회 대상 아님) |
| H-08 | 폐지한 개발 환경 관련 주소 | 정리 | 2026-12-02 | 12/28 권한 DNS 4대 조회에서 A 레코드 없음 |
| H-09 | 공식 공시 자료 파일 제공 주소 | 유지 | 2026-11-25 | 11월 회차 유지 확정(12월 DNS 재조회 대상 아님) |
| H-10 | 일시 중지 안내만 남았던 주소 | 정리 | 2026-12-02 | 12/28 권한 DNS 4대 조회에서 A 레코드 없음 |
| H-11 | 과거 서비스 부속 주소 | 변경 경위 미확인 | 2026-11-30 관측 | 11/17–30 사이 미반환 관측, 12/28 A 레코드 없음(정리 실적 미합산) |
| H-12 | 기타 | 잠정 유지 | 2026-12-02 | 유지 여부 미확정(12월 DNS 재조회 대상 아님) |
| H-13 | 폐지한 개발 환경 관련 주소 | 정리 | 2026-12-02 | 12/28 권한 DNS 4대 조회에서 A 레코드 없음 |

합계는 **유지 4 · 정리 6 · 잠정 유지 1 · 변경 경위 미확인 2 = 13곳**입니다(외부 링크 13개와는 별도 모집단입니다). 12월 2일 정리한 6곳은 당일 10:46–10:48 KST에 변경 직후 응답을 확인했고, 12월 28일 08:27 KST에 이 6곳과 H-04·H-11을 합한 8곳을 권한 DNS 서버 4대에서 조회한 32개 응답 모두에서 IPv4 주소(A 레코드)가 조회되지 않았습니다. 이 조회는 A 레코드 부재만 확인하며, H-04·H-11의 변경 경위를 입증하지 않으므로 두 곳을 정리 실적에 합산하지 않았습니다.

개별 이름의 공개 범위는 계속 보류합니다. 두 Q4 과제의 달성 여부는 Q4 리포트에서 판정합니다.

### 6. registry 갱신과 다음 회차

12월 28일 08:26 KST 기준 [공개 registry](https://links.moss.land/ecosystem-registry.json)는 `version: 1.1.3`입니다. 검토 시각 필드 `lifecycleReviewedAt`은 `2026-11-25T05:49:01Z`이고 12월 검토 반영 전 파일의 SHA-256은 아래와 같습니다.

`da86a26d33e5ff690b5473d54ad1bd727aedec4b7d3b40a1777bda037db90820`

11월 회차 반영([links #40](https://github.com/MosslandOpenDevs/links/pull/40)) 뒤 다음 여섯 건이 registry 파일을 변경했습니다. 12월 10일의 [links #45](https://github.com/MosslandOpenDevs/links/pull/45)와 12월 13일의 [links #47](https://github.com/MosslandOpenDevs/links/pull/47)은 registry 파일을 변경하지 않았습니다.

| 병합(KST) | 변경 |
|---|---|
| 12/1 08:20 | SIGNINE을 Lab으로 등재하고 상태 주소 추가([links #41](https://github.com/MosslandOpenDevs/links/pull/41)) |
| 12/1 08:41 | 공개 표시 이름을 SIGNINE으로([links #42](https://github.com/MosslandOpenDevs/links/pull/42)) |
| 12/7 07:53 | AO note에 12/6 유료 모델 생성 중지를 덧붙임([links #43](https://github.com/MosslandOpenDevs/links/pull/43)) |
| 12/7 08:43 | Mossland Signal의 운영 상태 표기를 `beta`에서 `operational`로([links #44](https://github.com/MosslandOpenDevs/links/pull/44)) |
| 12/15 11:42 | Physical Simulation Lab을 Lab으로 등재([links #46](https://github.com/MosslandOpenDevs/links/pull/46), v1.1.3) |
| 12/17 16:10 | `github-mossland` 영문 표기를 공식 프로필 소개와 일치하도록 정정([links #48](https://github.com/MosslandOpenDevs/links/pull/48)) |

12월 30일 [links #49](https://github.com/MosslandOpenDevs/links/pull/49)로 `lifecycleReviewedAt`(`2026-12-27T23:26:23Z` · 12월 28일 08:26:23 KST 기준), Alpha 메모(2,977개), Media 설명, Algora의 `best-effort-frozen` 사유 문구, README Signal 예시를 정정·라이브 반영했습니다(links 화면 Algora ‘실험’ 칩·`llms.txt` Labs 묶음 표기는 2027년 1월 분류 기준 정비 이월, 외부 링크 `gopax` 상태값 `operational` 유지).

**신규 서비스 소개 글(Q3 §13.2 상시 규범).**
- **SIGNINE:** 12월 1일 등재 후 같은 분기 안인 2026년 12월 11일 12:45 KST에 공식 블로그에 국·영문 소개 글을 게시했습니다([국문](https://medium.com/mossland-blog/%EC%8B%9C%EA%B7%B8%EB%82%98%EC%9D%B8-%EC%A7%80%ED%91%9C%EB%8A%94-%ED%95%9C%EA%B3%B3%EC%97%90-%EC%95%8C%EB%A6%BC%EC%9D%80-%EB%82%B4-%EC%A1%B0%EA%B1%B4%EB%8C%80%EB%A1%9C-ac092d30f0de) · [영문](https://medium.com/mossland-blog/introducing-signine-62dc0f920c8d)). 이에 앞서 12월 3일 공시 저장소에 [시그나인 공개 안내](https://github.com/mossland/Disclosure-and-Materials/pull/38)를 게시했습니다.
- **Physical Simulation Lab:** 12월 15일 Lab으로 등재된 정적 초기 연구 공개 저장소([README](https://github.com/MosslandOpenDevs/physical-sim-lab#readme))이며, 12월 28일 현재 별도의 공식 블로그 소개 글은 발행하지 않았습니다(Q3 §13.2 비채점 상시 규범상 미이행 1건 병기).

**Passport `founding_2026` 코호트 마감 시각.** 12월 28일 08:26 KST [Passport 투명성 응답](https://passport.moss.land/api/transparency)에서 `founding_2026`의 마감 시각이 **`2027-01-01T00:00:00.000Z`(2027년 1월 1일 09:00 KST)**이고 `open: true`임을 확인했습니다(12월 31일 자정 KST 마감이 아닙니다). 기존 스탬프·체크인·위임은 마감 이후에도 유지됩니다.

| 공개 의무 | 기한 | 12월 28일 현재 |
|---|---|---|
| TRACKING #5 생명주기 월검토 | 2026-12-31 | 11월분은 [11월 30일 병합](https://github.com/mossland/Disclosure-and-Materials/pull/36)으로 기한 당일 이행했습니다. 12월분은 §7의 기준을 따릅니다. |
| TRACKING #4 AX Sprint 실증 마일스톤 | 실증 착수 인지 후 14일 | [관리 목록](https://github.com/mossland/Disclosure-and-Materials/blob/main/disclosures/TRACKING.md)에 미발생(대기)으로 기록돼 있습니다. |
| TRACKING #6 참여율 화면 표시 | 집계 API의 검증 MOC 합계 반환 후 14일 | 12월 28일 [Passport 집계 API](https://passport.moss.land/api/governance-pack/aggregates)의 안건 2건 모두 `verifiedMocSum`이 `null`로, 반환 조건이 아직 발생하지 않았습니다. |

다음 월검토 기한은 2027년 1월 31일입니다. 보관 전환의 실제 진행 상황, 등급 변경과 근거, Monitor·NPC의 운영 방향과 §3–§5의 잔여 사항을 검토합니다. 각 항목의 완료 기한은 별도로 정해진 경우에만 적용합니다. MIP-1 제4조에 따라 이번 검토 결과를 2026 Q4 리포트에 기재합니다.

### 7. 기한과 발행 기준

12월분 공개 기한은 **2026년 12월 31일(KST)**입니다. 발행 시점은 이 공시를 포함한 커밋이 공시 저장소 기본 브랜치에 병합된 시각입니다. 담당자는 병합 기록의 한국 날짜를 기한과 대조해 [TRACKING #5](https://github.com/mossland/Disclosure-and-Materials/blob/main/disclosures/TRACKING.md)에 결과를 기록합니다.

### 8. 확인 경로와 관련 링크

- [공식 서비스 목록](https://links.moss.land/) · [registry JSON](https://links.moss.land/ecosystem-registry.json) · [스키마](https://links.moss.land/ecosystem-registry.schema.json) · [변경 이력](https://github.com/MosslandOpenDevs/links/pulls?q=is%3Apr+is%3Amerged)
- 서비스별 상태 주소는 registry의 `statusUrl`에서 확인할 수 있습니다. [Alpha 상세 점검](https://alpha.moss.land/api/health?detail=1&strict=1) · [AO 상태](https://ao.moss.land/api/status) · [Algora 보존 정리 기록](https://algora.moss.land/api/activity?type=SYSTEM_STATUS) · [Passport 투명성 응답](https://passport.moss.land/api/transparency)
- [공식 블로그 RSS](https://medium.com/feed/mossland-blog) · [AI 생성 콘텐츠 표시 정책](https://github.com/mossland/Disclosure-and-Materials/blob/main/disclosures/2026/2026-09-16_ai-content-labelling-policy.md) · [MIP-1 결과](https://github.com/mossland/Disclosure-and-Materials/blob/main/disclosures/2026/2026-09-02_mip-1-lifecycle-policy-vote-results.md)
- [Q3 보고서 §13](https://mossland.github.io/Disclosure-and-Materials/disclosures/2026-q3/#s13) · [11월 월검토](https://github.com/mossland/Disclosure-and-Materials/blob/main/disclosures/2026/2026-11-25_lifecycle-monthly-review.md) · [공시 예고 관리 목록](https://github.com/mossland/Disclosure-and-Materials/blob/main/disclosures/TRACKING.md)

---

### English Summary

**MIP-1 Lifecycle Monthly Review — December 2026**

This review is based on observations taken on 28 December 2026 (08:25–08:27 KST), with follow-up exchange API checks noted as of 30 December 2026 (09:51 KST). Publication is determined by the merge date of the commit containing this review on the default branch in Korea (KST) against the 31 December 2026 deadline. This review summarizes what we checked within the sources, dates, and scope stated in each section. It makes no statement about items not listed here.

- **Scope and availability.** Registry v1.1.3 lists 32 entries: 19 services with lifecycle grades and 13 external links or resources. SIGNINE joined as a Lab service on 1 December ([links #41](https://github.com/MosslandOpenDevs/links/pull/41), [#42](https://github.com/MosslandOpenDevs/links/pull/42)), and Physical Simulation Lab joined as a Lab service on 15 December ([links #46](https://github.com/MosslandOpenDevs/links/pull/46)), bringing the total from 18 to 19 (eight Beta, nine Lab, two Archive, and zero Core). All eight Beta services still carry Article 3 exceptions for lacking a designated second maintainer. All 17 registered status URLs returned HTTP 200 at 08:26 KST on 28 December (Media and Physical Simulation Lab have no status URL); City aggregated six sister services (all `ok`). Our own records show that City responses were interrupted during two updates on 7 December: twice during the first, for just over 20 seconds in total, and for about 28 seconds during the second. Point-in-time HTTP 200 responses do not measure monthly uptime or establish continuous operation across all 19 services.
- **Service direction and planned archiving.** Across the 19 services, nine are kept (including Physical Simulation Lab listed on 15 December), six are planned for read-only archiving (Alpha, BRIDGE, MOSS.AO, Mossland Signal, City, and Recipe), two remain for a January 2027 decision (Governance Monitor and NPC), and two are already in the Archive stage (Algora and Media). During January 2027 (based on a target work window of 11–15 January), services will proceed sequentially only after preservation readiness and impact checks are complete; any service not ready will move to a later round. Individual retirement dates and grade changes will be disclosed in the round in which they take effect. No separate January holder notice is promised.
- **Alpha.** The move to SignalMap is deferred (2 December decision). Conditions 1–4 remain unmet: no replacement workflows exist on SignalMap, Alpha does not read the public data release, no replacement MCP exists, and restoration and rollback have not been tested. Condition 5 was only partly assessed (1–30 November 2026 UTC: approximately 560,000 total requests with 93% bots/automated traffic, 82 estimated browser visits including staff checks, approximately 418,000 MCP requests mostly from external health monitors, 142 new Ask answers, and USD 0.92 in self-logged AI call costs; health checks could not be fully separated from tool executions and provider invoices were not reconciled). No retirement date has been set for Alpha features or MCP. The Foundation recorded a reasoned exception for recurring off-host replication: a one-time off-host copy made on 2 December passed hash and integrity checks, a final copy is planned before transition, and `db_backup: warn` remains (`seo_pages` rose from 2,698 on 25 November to 2,977 on 28 December; 10 of 12 detailed checks `ok`, 1 `warn`, 1 `info`). For the missing 14 September English brief (HTTP 404; Korean HTTP 200; 0 broken links in `sitemap.xml`), the Foundation decided not to create a one-day translation given the planned archiving direction.
- **Algora.** Classified as Archive on 2 September and converted to read-only on 12 October (`archived: true`), with 0 recorded cleanup runs in November and through the 28 December observation. Between 1 and 11 October, 11 automated cleanup runs deleted 171,041 rows in total — a deviation from the MIP-1 rule requiring a separate proposal for deletion. Because past deletions cannot be retroactively approved and no further deletions are planned, the Foundation decided not to submit a retroactive ratification proposal, to disclose the facts and impact, and to preserve the remaining records; any future deletion will require a separate proposal. The previously lost public list of decision documents is confirmed unrecoverable; the September content masking and neutral-notice updates are maintained on independent privacy and rights-protection grounds. Registry/links wording (`best-effort-frozen`, Lab chip) and Passport's main-page Lab chip remain known mismatches as of 28 December.
- **MOSS.AO, Signal, and Media.** MOSS.AO stopped paid-model generation (second-stage review) on 6 December; local discussion continues and `plans_created` remains at 304. `/api/health` is kept for lightweight liveness checks while paid-tier and component status are provided at `/api/status`; the `approved` wording on `/projects` remains unchanged. For Mossland Signal (`signalCount` 52 on 28 December), the initial HTML `00` is kept as a client-side loading placeholder because live values render in the browser, while the links README example still needed correction as of 28 December. As of 28 December, Media's `Absorbed into SignalMap` wording in the registry also needed correction to reflect retirement and editorial-policy continuity.
- **Labelling and public documents.** On 24 December ([alpha #50](https://github.com/MosslandOpenDevs/alpha/pull/50)), Alpha replaced the existing `/agents` footer notice with a link to Policy v1.0; the link was present in that page's initial HTML on 28 December; however, only 1 of the 5 checked pages (`/agents`) carries the link, and the other four pages and site-wide standard notice remain unapplied with no new completion date. On Medium, the 25 November kimchi volunteer post carried an AI-assisted, human-reviewed label and policy link as confirmed on 13 and 28 December (compliance with the seven-day deadline in §7 could not be assessed); all six December posts across three topics (11 December SIGNINE, 22 December Digital Asset Basic Act, and 24 December Kokdu dev notes, Korean and English) showed authoring labels and policy links in the official RSS feed on 28 December. For public repository documents, the 13 December batch corrected 26 files across 11 repositories (some overdue under §7), with 10 archived/frozen files covered by this review under Policy §5 (notice date = publication date; excluded from §7 seven-day counts) and 2 Algora code-example diffs covered by commit co-author credits. Separate follow-ups covered `TRACKING.md` (14 December, [Disclosure-and-Materials #42](https://github.com/mossland/Disclosure-and-Materials/pull/42)), `Agora` (15 December, [Agora #10](https://github.com/MosslandOpenDevs/Agora/pull/10), within 7 days), and 24 December updates (`alpha #50` README December-edit scope, `kokdu #1`–`#2`, and two archived dormant repositories `mossland-city-life-sim` and `awesome-korean-crypto-ai`, separate from the two lifecycle Archive services; three new public research repositories `voting-lab`, `parallel-cities-oss`, and `kokdu` are outside the 19 registered services). On 24 December, some wording and badge attributes in the official GitHub account profile README (`mossland/mossland`) were changed with AI assistance ([mossland/mossland #2](https://github.com/mossland/mossland/pull/2)). The PR description discloses the AI assistance and states that no authoring note was added to the README; in our 28 December review, we classified this README as needing that note. On 30 December, [mossland/mossland #3](https://github.com/mossland/mossland/pull/3) added the Policy v1.0 authoring footer for the December 2026 edits (preserving the prior omission record under Policy §7).
- **Disclosure data and Q3 files.** The dashboard corrected the circulating-to-total supply label on 3 December (`expected_release` returned two rows each in Korean and English on 28 December) and its pinned Q3 development-data SHA-256 matched the published file (`bbc756a2…`). For GOPAX, at 08:26 KST on 28 December the dashboard showed a neutral no-price notice, the exchange-specific ticker API returned a 6 November record, `data-freshness` showed `suspended` (HTTP 404 code 10059), and the Q3 §2.4 exchange endpoint returned HTTP 404. In follow-up checks on 29 December (06:35 KST) and 30 December (09:51 KST), the collector was `active` (collector transition logged at 13:00 KST on 28 December) and the exchange public ticker API and disclosure ticker API responded again; however, at each check with valid responses, 24-hour API volume was zero and the latest recorded trade on the public trades API was 1 October 2026. Prices displayed on the dashboard reflect exchange API values and do not establish resumed trading or normalized exchange support; official exchange notices govern listing and trading status. The external registry entry `gopax` (`operational`, outside the 19 lifecycle services) was left unchanged in this round and will be rechecked in January 2027. Q1 v2.3 and Q2 v1.5 revisions were published on 10 December ([Disclosure-and-Materials #39](https://github.com/mossland/Disclosure-and-Materials/pull/39)). All seven Q3 public files returned HTTP 200 on 28 December: the six evidence files matched their October original SHA-256 hashes, and `index.html` matched its 14 December v1.0.1 revision ([Disclosure-and-Materials #41](https://github.com/mossland/Disclosure-and-Materials/pull/41), `1543c102…`, figures unchanged).
- **Service surfaces and 13 hosts outside the registry.** Grades matched the registry across all 16 homepage cards (Beta 6, Lab 9, Archive 1) and all 17 disclosure table rows (Beta 7, Lab 9, Archive 1). For the 13 non-registry hosts fixed on 20 November (separate from the 13 external registry links), hosts are listed by serial number instead of name and types are given as broad categories only: four kept in November (H-02, H-03, H-07, H-09; not re-queried in December), six cleared from DNS on 2 December (H-01, H-05, H-06, H-08, H-10, H-13), one provisionally kept with final decision pending (H-12, category Other; not re-queried in December), and two with unconfirmed change history (H-04, H-11). On 28 December, all 32 queries across four authoritative DNS servers for the eight cleared or unconfirmed hosts returned no IPv4 A records.
- **Registry, norms, and follow-up.** Registry JSON wording (`best-effort-frozen`, Alpha note `2,977`, Media retirement/editorial-continuity wording, `lifecycleReviewedAt: 2026-12-27T23:26:23Z`) and the links README Signal example were subsequently updated in [links #49](https://github.com/MosslandOpenDevs/links/pull/49); the links page Algora Lab chip, `llms.txt` Labs note, and Passport's main-page Lab chip remain queued for January 2027, and the external `gopax` entry (`operational`) was left unchanged. SIGNINE published bilingual introductory blog posts on 11 December within the quarter of listing; Physical Simulation Lab (listed 15 December) had no separate introductory blog post as of 28 December (one unmet non-scored Q3 §13.2 norm). Passport's `founding_2026` cohort cutoff is confirmed as 00:00 UTC on 1 January 2027 (09:00 KST on 1 January 2027; `open: true`). TRACKING #4 remains pending, TRACKING #6 has not yet occurred (`verifiedMocSum: null` on both proposals), TRACKING #5 is due on 31 December 2026, and the next monthly review is due on 31 January 2027.

작성 방식: **AI 보조 · 사람 검토** (국문 본문 및 영문 요약 AI 번역 모두 담당자가 전문을 읽고 주요 사실·수치·인용을 확인·승인함) · [AI 생성 콘텐츠 표시 정책 v1.0](https://github.com/mossland/Disclosure-and-Materials/blob/main/disclosures/2026/2026-09-16_ai-content-labelling-policy.md)  
Authoring: **AI-assisted · human-reviewed** (both the Korean review and the AI-translated English summary were read and approved in full by a human reviewer against primary sources) · [AI-Generated Content Labelling Policy v1.0](https://github.com/mossland/Disclosure-and-Materials/blob/main/disclosures/2026/2026-09-16_ai-content-labelling-policy.md)
