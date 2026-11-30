## MIP-1 생명주기 월 1회 검토 결과 — 2026년 11월

**작성일: 2026-11-25** · **관측 시각: 2026-11-25 14:49\~17:26 KST**

> 발행일은 본 문서를 포함한 커밋이 이 저장소의 기본 브랜치에 병합된 시각입니다. 작성·관측 시각과 발행 시각이 다를 수 있으며, 본문은 관측 시각을 기준으로 씁니다.

**관측 기준:** registry와 서비스 상태 응답, Q3 공개 파일, 대시보드 배포 파일, Algora 보존 정리 기록, Medium RSS, 공시 저장소 상태는 2026-11-25 14:49 KST에 확인했습니다. Algora 화면 표시의 재확인은 같은 날 14:52 KST(홈 세 경로를 각각 3회), Alpha 상세 점검의 하위 항목 확인은 15:19 KST, City·Algora 상태 응답의 세부와 Signal 홈 초기 HTML의 보조 확인은 16:22 KST, 대시보드 공개 시세 API의 GOPAX 응답과 Q3 보고서 §2.4가 연결한 GOPAX 주소의 확인은 17:25 KST입니다. 완료일은 실제 공개 반영일입니다. §6의 links 반영 기록과 §4의 Medium 새 글 1건(11월 26일 공개 RSS 확인)만 이 관측 뒤의 값입니다.

**근거:** [MIP-1 결과 공시](https://github.com/mossland/Disclosure-and-Materials/blob/main/disclosures/2026/2026-09-02_mip-1-lifecycle-policy-vote-results.md) 제4조의 월 1회 검토와 [공시 예고 관리 목록](https://github.com/mossland/Disclosure-and-Materials/blob/main/disclosures/TRACKING.md) #5입니다.

**용어:** registry = links.moss.land가 공개하는 공식 서비스 목록 파일 · lifecycle = MIP-1이 정한 등급(Core 상시 운영 / Beta 운영 중·변동 가능 / Lab 실험 / Archive 종료·보존) · 부담당자 = 담당자와 함께 배포·복구 권한을 갖는 두 번째 담당자(MIP-1 제2조) · statusUrl = 서비스별 상태 확인 주소 · note = registry에 적는 서비스별 메모 · health = statusUrl이 돌려주는 상태 응답 · 칩 = links 목록 카드의 표시 · H-번호 = 인증서 투명성 기록 기준으로 고정한 registry 밖 이름의 항목 번호(§5) · ④-N = Q3 §1.2의 ‘④ 공시·집계 체계 정비’ 산출물 번호. 끝에 Z가 붙은 시각은 UTC이며, 한국 시각은 9시간을 더합니다.

### 핵심 요약

- 11월분 검토 결과의 공개 기한은 [공시 예고 관리 목록](https://github.com/mossland/Disclosure-and-Materials/blob/main/disclosures/TRACKING.md) #5의 **2026-11-30**이며, 이 문서는 그 기한 안의 발행을 목표로 준비했습니다. 발행은 병합 시점이고, 기한 대비 판정은 병합 기록의 KST 날짜 기준으로 TRACKING #5에 적습니다(§7). 이 문서의 값은 11월 25일 관측값입니다.
- 검토 대상은 공식 registry에서 생명주기 등급이 있는 **17개 서비스**입니다. 9월·10월과 같이 Beta 8 · Lab 7 · Archive 2 · Core 0이며, 등급·운영 상태·부담당자 변경은 없습니다. 11월 25일 관측 당시 registry 파일은 11월 6일 반영본과 같았습니다.
- 16개 상태 주소는 모두 HTTP 200이었습니다. **Alpha의 호스트 밖 백업 경고는 계속되고**, 11월 중 서비스 응답 중단 기록은 §1에 적었습니다.
- **BRIDGE 공개 README의 지난 10월 20일 관문 문구는 11월 22일 정리됐습니다**(PR #47). README는 BRIDGE가 정적·읽기 전용 보관으로 바뀔 예정이며 날짜는 정하지 않았다고 적습니다. 공시 대시보드의 GOPAX 탭은 11월 9일 정정해, 거래 중단 동안 수치를 비우고 안내 띠를 표시합니다(§4).
- **10월 회차에 남긴 AI 표시·설명 정정(Alpha 사이트 전역 안내와 가격 설명 안내, MOSS.AO의 `approved` 표현, 대시보드 시장 영역 표기)은 이번 회차까지 반영하지 못했습니다**(§4). Medium에는 관측 시점까지 11월 새 글이 없었고(관측 뒤인 11월 25일 저녁에 1건 게시, §4), 10월 글 4건에 11월 2일 붙인 작성 방식 표시와 8월 28일 MOSS.AO 소개글 두 편에 11월 6일 붙인 정정 안내는 그대로 있습니다(공개 RSS 기준).
- **Q4 과제 ②의 registry 밖 이름 검토는 처음 결과를 냅니다**(§5). 인증서 투명성 기록 기준으로 13곳을 2026년 11월 20일에 분모로 고정했고, 이번 회차에 4곳을 ‘유지’로 확정했습니다. 나머지 결과는 정해지는 회차에 싣고, 이름은 보류합니다.
- Beta 8개의 제3조 예외와 Signal의 실험 칩을 유지합니다. Algora의 과거 삭제·내용 가림에 대한 정책 적용 판단은 이번에도 결론 내지 못해 미결로 남깁니다. registry 검토 시각은 이 문서 병합 전에 11월 25일 관측 시각 `2026-11-25T05:49:01Z`로 갱신했습니다(§6).

### 1. 검토 대상과 상태 응답

[공식 registry](https://links.moss.land/ecosystem-registry.json)는 30개 항목 중 17개에 `lifecycle`을 부여합니다. 나머지 13개는 외부 링크·자료 항목입니다. 17개 중 `statusUrl`이 있는 서비스는 16개이며, Media에는 없습니다. 공개 화면에서 숨겨진 registry 행도 검토 대상에 포함했습니다. 11월 25일 14:49 KST 관측에서 registry 파일은 10월 회차 반영 뒤의 값(SHA-256 `69d78556…`, §6)과 같았고, 17개의 등급·운영 상태·담당자 필드에 변경이 없었습니다.

| 서비스 | lifecycle | registry 운영 상태 | 11/25 14:49 KST 상태 응답 및 이번 회차 확인점 |
|---|---|---|---|
| Mossland | Beta | operational | HTTP 200 · `ok` |
| Disclosure | Beta | operational | HTTP 200 · `ok` · GOPAX 탭 정정(§4) |
| Passport | Beta | beta | HTTP 200 · `ok` |
| Agora | Beta | operational | HTTP 200 · `ok` |
| links | Beta | operational | HTTP 200 · `ok` · 응답 시각은 빌드 시각(11/6) |
| Mossverse | Beta | beta | HTTP 200 · `ok` |
| Alpha | Beta | operational | HTTP 200 · `ok` · 상세 호출은 `warn`(아래) |
| SignalMap | Beta | operational | HTTP 200 · `ok` · 11/16\~17 공개 사이트 응답 중단(아래) |
| Signal | Lab | beta | HTTP 200 · `ok` · AI 안내 유지(16:22 홈 초기 HTML), 실험 칩 유지 중 |
| City | Lab | operational | HTTP 200 · 자체 `status` 없이 자매 서비스 6개 상태 집계(16:22 확인 6개 `ok`, Algora는 `archived: true`) |
| NPC | Lab | operational | HTTP 200 · `ok` |
| Recipe | Lab | operational | HTTP 200 · `ok` |
| MOSS.AO | Lab | operational | HTTP 200 · `ok` · 등재 주소의 하위 구성요소 점검 부재는 계속됨 |
| BRIDGE | Lab | operational | HTTP 200 · `ok` · README 관문 문구 정리(§3) |
| Governance Monitor | Lab | operational | HTTP 200 · `ok` · 응답 시각은 빌드 시각 |
| Media | Archive | deprecated | statusUrl 없음 · 종료 기록으로 유지 |
| Algora | Archive | deprecated | HTTP 200 · `ok` · 아카이브 응답, 보존 정리 기록은 10월 회차와 같음 |

HTTP 200과 `ok`는 조회 시점의 응답이며, 월간 가동률이나 모든 작업의 성공을 뜻하지 않습니다. 11월 16일 오후부터 17일 새벽 사이 SignalMap 공개 사이트가 간헐적으로 응답하지 않았고(17일 04시 45분\~04시 50분 KST 확인 때 HTTP 502), 17일 04시 52분께 복구됐습니다(내부 기록 기준). 이 검토는 서비스별 가동 이력을 집계하지 않습니다. links와 Monitor의 `timestamp`는 각각의 `buildTime`과 같고, Algora는 아카이브 응답입니다. Alpha 상세 점검은 12개 중 11개 `ok`·1개 `warn`이며, 경고 항목은 호스트 밖 사본이 없는 `db_backup`입니다. Alpha의 색인 페이지 수(`seo_pages`)는 2,540에서 2,698로 늘었습니다.

### 2. 제3조 부담당자 예외

Beta 8개는 모두 `secondMaintainer`가 지정되지 않았고, 각 `lifecycleReason`에 제3조 예외 사유가 남아 있습니다. 9월 이후 registry에 부담당자 지정이나 Core 승격은 없습니다.

| 대상 | 현재 기록 | 11월 검토 결정 |
|---|---|---|
| Mossland · Disclosure · Passport · Agora · links | 부속서 A의 Core 후보, 부담당자 미지정 시 Beta 게시 | Beta와 제3조 예외 유지 |
| Mossverse · Alpha | 부속서 A의 Beta, 부담당자 미지정 | Beta와 제3조 예외 유지 |
| SignalMap | 부속서 A의 Beta, Core 지향, 부담당자 미지정 | Beta와 제3조 예외 유지 |

11월 검토에서도 Beta 8개의 기존 분류와 제3조 예외를 유지합니다. 담당자·부담당자의 배포·복구 권한 요건을 확인하기 전에는 Core로 승격하지 않습니다.

### 3. 10월에 남긴 차이의 처리 결과

아래 표는 [10월 월검토](https://github.com/mossland/Disclosure-and-Materials/blob/main/disclosures/2026/2026-11-02_lifecycle-monthly-review.md) §3·§4의 후속입니다.

| 항목 | 11월 25일까지 확인한 조치 | 남은 차이 또는 확인 사항 |
|---|---|---|
| BRIDGE 공개 README의 지난 관문 문구 | 11/22 08:37 KST [PR #47](https://github.com/MosslandOpenDevs/bridge-2026/pull/47) 병합(커밋 `cc8d5be`)으로 지난 10월 20일 항목을 포함한 운영 방향 검토 일정 문구를 정리. 11/25에 확인한 [README](https://github.com/MosslandOpenDevs/bridge-2026#readme)는 BRIDGE가 정적·읽기 전용 보관으로 바뀔 예정이고 날짜는 정하지 않았다고 적음(11/25 README SHA-256 `94dafcd2…`) | 전환 날짜와 registry 등급 변경은 미정. 전환 때 registry·관련 문서를 함께 고침 |
| Algora의 Archive 분류와 실제 동작 | 11/25 16:22 health에서 `archived: true`와 10월 회차와 같은 정지 시각 `2026-10-12T03:04:37Z` 재확인. 공개 아카이브의 보존 정리 기록은 10월 회차 관측(11/2)과 같은 응답. 11/25 홈 세 경로의 공개 HTML을 각각 3회 확인했고, 어느 응답에도 `Running`·`LIVE` 표시가 없었음 | registry `lifecycleReason`의 `best-effort-frozen` 표현과 links Algora 카드의 ‘실험’ 칩은 남아 있음. 자동 생성된 기존 제안의 `passed`·`voting` 표기는 읽기 전용 기록에 그대로(아카이브 안내 유지). 과거 삭제·내용 가림의 정책상 취급은 아래 별도 기록 |
| Alpha 호스트 밖 백업 | 11/25 상세 health에서 `db_backup: warn`, 호스트 밖 사본 없음 재확인 | 호스트 밖 사본 없음. 복원 시험 완료 근거는 확인하지 못함. 9월의 Q4 이월 상태 유지 |
| Alpha brief와 registry note | 11/25 관측에서 registry note는 11/2 관측값(`seo_pages` 2,540)을 적고 있어 현재 값(2,698)과 차이. note 정정은 §6의 links 반영에 포함 | 영문 9/14 brief의 누락은 이번 회차에 재확인하지 않음 |
| Signal 카운터·실험 칩·AI 안내 | 11/25 health `ok`(신호·예측 각 53건). 10/15 반영한 기본 AI 안내 유지(16:22 홈 초기 HTML). ‘실험’ 칩은 Lab 등급의 실험 서비스임을 알리기 위해 유지 | 홈 초기 HTML의 카운터는 여전히 `00`(16:22, 브라우저 렌더링은 미확인). [links README](https://github.com/MosslandOpenDevs/links#readme)의 빈 피드·데이터 등장 후 칩 제거 예시 정정은 아직 반영하지 않음(11/25 관측 기준) |
| City 일일 기록 안내 | 11/25 16:22 health에서 자매 서비스 6개 `ok` 집계 확인 | 자정 기록 기능을 새로 가동한 것으로 세지 않음(10월과 같음) |
| Media의 `Absorbed` 표현 | Archive와 종료 기록 유지 | registry에 `Absorbed into SignalMap` 표현이 남음. 문구 정정 미반영 |
| AO 등재 상태 주소 | 11/25 등재 health 응답 재확인 | 등재 `/api/health`가 하위 구성요소 점검을 보여주지 않는 한계 유지. 별도 `/api/status`는 이번 회차에도 재관측하지 않음 |
| 공시 대시보드 표기 | 11/9 GOPAX 탭 정정(§4). 시장 영역 ‘유통량/총발행량 (24h)’ 표기는 11/25 배포 파일에 그대로 있음 | 시장 영역 표기 정정 미반영, §4에 미이행으로 기록. 공개 응답 밖 일정 행의 영문 설명 누락(10월 회차 기록)은 이번 회차에 재확인하지 않음 |
| AI 표시·설명 정정의 잔여(Alpha 전역 안내·가격 설명 안내, AO `approved`) | 11/25 공개 HTML 재확인: Alpha 5개 페이지에 정책 §4 표준 안내 없음, 가격 설명 안내 없음, AO `/projects`의 `approved` 표현 그대로 | §4에 미이행으로 기록 |
| registry 검토 시각 | 11/25 관측 당시 registry에 기록된 검토 시각은 11/2였음 | 이번 회차 검토 시각(11/25) 반영과 배포 확인은 §6에 기록 |

#### Algora 전환과 과거 기록의 범위

10월 12일의 읽기 전용 전환은 11월 25일 관측에서도 유지되고 있습니다. [공개 아카이브의 보존 정리 기록](https://algora.moss.land/api/activity?type=SYSTEM_STATUS)의 11월 25일 응답은 10월 회차와 같았습니다. 10월 1\~11일 실행 기록 11건이 보고한 삭제량은 합계 171,041행이었고, 이 응답에는 11월 실행 기록이 없었습니다. 10월 회차에 적은 대로 이 합계를 정지 시점까지의 전체 삭제량으로 확정하지 않으며, 삭제의 적합성을 뜻하지도 않습니다.

9월에 기록한 내용 가림(실존 인물 이름 가림·중립 안내문 전환)과 과거 보존 정리에 대한 MIP-1 적용 판단은 이번 회차에도 결론 내지 못해 미결로 남깁니다. 삭제·개인정보 정정의 처리 기준은 관련 조항과 당시 기록을 대조해 판단할 예정이며, 새 기한은 두지 않습니다. 10월 회차에 확인한 바와 같이, 10월 12일 아카이브 전환으로는 앞선 재시작 때 소실된 결론 문서의 공개 목록이 복원되지 않았습니다.

### 4. Q3 보고서에서 넘겨받은 공개 후속

#### AI 표시와 설명 정정

| 서비스 또는 발행물 | 11/25 확인 | 남은 조치 |
|---|---|---|
| Alpha | 10/21 반영한 Ask 표시 유지(`/ask` 공개 HTML). 답글의 AI 페르소나 표시는 이번 회차에 재확인하지 않음. 사이트 전역의 정책 §4 표준 안내는 11/25 확인한 5개 페이지의 공개 HTML에 없음. 페르소나 가격 설명의 추가 안내도 없음 | 전역 표준 안내 반영(정책 §9 순차 반영 대상) · 가격 설명 안내 반영 |
| MOSS.AO 웹 | 기본 AI 안내와 정책 링크 유지. `/projects`의 `approved` 표현 그대로 | 자동으로 붙는 상태 표현과 실제 사람 판단의 구별 |
| 8/28 MOSS.AO 소개글 [국문](https://medium.com/p/7d2175e1714f)·[영문](https://medium.com/p/3081df113e3e) | 11/6에 붙인 정정 안내가 두 글 본문 끝에 그대로 있음(공개 RSS 기준) | 제목·본문의 ‘사람이 선택하는’ 취지 표현은 그대로(10월 회차와 같음) |
| Medium 글 | 11월 25일 14:49 KST 관측까지 11월 새 글 없음. 10월 글 4건의 작성 방식 표시와 정책 링크 유지(공개 RSS 기준). 관측 뒤인 11월 25일 18:37 KST에 새 글 1건(‘기술은 사람을 향합니다: 이웃을 위한 김장 봉사’)이 게시됨(11월 26일 공개 RSS 확인) | 새 글의 작성 방식 확인 결과는 다음 회차에 기록. 표시 누락이 확인되면 정책 §7의 인지 후 7일 이내 정정 기준을 적용 |

10월 회차에 남긴 Alpha의 전역 표준 안내·가격 설명 안내, MOSS.AO의 `approved` 표현, 대시보드 시장 영역의 ‘유통량/총발행량 (24h)’ 표기 정정은 11월 월검토 전 반영을 내부 목표로 두었으나 이번 회차까지 반영하지 못해 **미이행**으로 기록합니다. 이번 검토에 사용한 작업 기록에서는 정정 범위와 최종 문구를 확정한 내역을 확인하지 못했습니다. 새 기한은 두지 않고, 반영 결과는 반영된 회차의 월검토에 적습니다. 이 가운데 Alpha 전역 표준 안내는 정책 §9의 순차 반영 대상이어서 별도 일괄 기한이 없습니다. 가격 설명 안내와 `approved` 표현 정정은 10월 회차와 같이 추가 설명 정정으로 기록합니다.

[AI 생성 콘텐츠 표시 정책](https://github.com/mossland/Disclosure-and-Materials/blob/main/disclosures/2026/2026-09-16_ai-content-labelling-policy.md) §2·§4·§5에 따르면 AI 보조로 작성했거나 AI로 번역한 공개 README와 문서에는 본문 말미에 작성 방식과 정책 링크를 표시해야 합니다. 9월 30일 검토 초안에 일부 표시 누락이 기록돼 있었습니다. 11월 3일 점검에서도 정책 시행(9월 17일) 뒤 AI 공동 작성 커밋으로 수정된 일부 공개 README와 문서에서 누락을 확인했습니다. 담당자의 최초 인지일은 확인되지 않았습니다. 11월 3일을 기준으로 계산해도 정책 §7의 7일 정정 기한은 11월 10일이었고, 이번 회차까지 정정하지 못했습니다. 정정 예정일은 정하지 않았으며, 대상 저장소와 정리 결과(정정일 포함)는 반영된 회차의 월검토에 적습니다.

#### ④-1 대시보드와 보고서의 공통 데이터

**10월 23일 공개한 대시보드 Q3 분기 카드가 사용하는 자료 주소와 SHA-256 고정값을 11월 25일 배포 파일에서 확인했습니다.** 11월 25일 재확인에서 공개 [development-data.json](https://mossland.github.io/Disclosure-and-Materials/disclosures/2026-q3/development-data.json)을 포함한 보고서·근거 파일 7개는 모두 HTTP 200이고, 10월 회차 관측과 SHA-256이 같았습니다. 이번 확인은 파일 일치 확인이며 새 집계가 아닙니다.

**대시보드 GOPAX 탭은 2026년 11월 9일 정정했습니다.** 정정 전에는 10월 1일의 마지막 MOC-KRW 체결을 ‘24h’ 값으로 보여 주면서 오래된 값이라는 안내가 없었습니다. 최근 30일 고가·저가 칸에는 자리표시값이 나왔습니다. 정정 뒤에는 거래소가 거래를 중단한 동안 GOPAX 수치를 모두 비우고 안내 띠(GOPAX 공지 #2608, 2026년 11월 6일 15:53 KST부터 매매 일시 중단)를 표시하며, 24시간 넘게 수집되지 않은 거래소 탭도 비우고 음수 자리표시값은 쓰지 않습니다. 11월 25일 배포 파일에서 이 안내와 자동 전환 시각(2026년 12월 1일 00:00 KST 뒤 중립 문구)을 확인했습니다. 거래소 사정과 중단 사유는 이 문서의 대상이 아닙니다. 대시보드의 공개 시세 API(`/api/getTickerKrw`)는 GOPAX의 마지막 수집값(11월 6일 15:48 KST)을 수집 후 얼마나 지났는지 따로 표시하지 않고 돌려주고(11월 25일 17:25 KST 확인), links registry의 GOPAX 운영 상태 표기는 `operational` 그대로입니다. Q3 보고서 §2.4가 근거로 연결한 GOPAX 공식 API 주소는 11월 25일 17:25 KST 확인 때 HTTP 404 오류를 돌려줬고(내부 기록상 11월 6일부터), 보고서 파일은 바꾸지 않았습니다.

**시장 영역의 ‘유통량/총발행량 (24h)’ 표기는 남아 있습니다**(11/25 배포 파일 기준). 이 표기 정정은 위 ‘AI 표시와 설명 정정’의 미이행 기록에 포함합니다. 유통 일정 가운데 공개 응답에 나오지 않는 다른 일정 행의 영문 설명 누락(10월 회차 §4)은 이번 회차에 재확인하지 않았습니다. 이번 정정을 대시보드 모든 표시의 정합 완료로 확대하지 않습니다.

#### ④-4 온체인 산출 근거의 공개 확인

11월 25일 재확인에서 [onchain-supply.json](https://mossland.github.io/Disclosure-and-Materials/disclosures/2026-q3/onchain-supply.json)을 포함한 Q3 공개 파일 7개는 모두 HTTP 200이었고 10월 회차 관측과 SHA-256이 같았습니다. 이 재확인은 파일 일치 확인이며 새로운 온체인 재산출이 아닙니다.

### 5. MIP-1 이행 기록과 Q4 과제

#### MIP-1 사후 사례 갱신

이번 기록은 [Q3 보고서 §A.6](https://mossland.github.io/Disclosure-and-Materials/disclosures/2026-q3/)의 MIP-1 수동 사후 사례 1건을 갱신합니다. 의결 뒤 작성한 사후 기록이라는 성격을 유지하며, 신규 live 사례나 ④-2 에이전트 결정 사례에 더하지 않습니다.

| 항목 | 이번 회차 기록 |
|---|---|
| 의도한 변화 | 생명주기 등급·운영 책임·공개 설명의 연결 |
| 추가 확인된 이행 | BRIDGE README 관문 문구 정리, 대시보드 GOPAX 탭 정정, registry 밖 이름 4곳의 처리 결과 확정 |
| 남은 부분 | 부담당자 예외, Media 설명, AO 상태 확인 범위, AI 표시·설명 정정 잔여, 과거 Algora 삭제·내용 수정의 정책상 취급 등 |
| 실행과 검증 | AI 보조로 내부 실행 기록과 공개 응답을 대조함. 별도 검증자가 확인한 사례로 표시하지 않음 |
| 갱신 범위 | 확인된 이행과 잔여 사항을 추가 기록. MIP-1 전체 조항의 이행 완료로 확대하지 않음 |

#### Q4 서비스 정리와 표시 정합

Q3 §13이 내부 목표로 정한 Q4 과제는 **공통 데이터 소비와 제품 전환**, **서비스 정리와 표시 정합**의 두 개입니다. 이 월검토는 두 번째 과제 가운데 이번 회차에 확인한 항목의 처리 결과를 남기며, 첫 번째 과제는 이번 회차에 판정하지 않습니다. 달성 여부는 Q4 리포트의 스코어카드에서 판정합니다.

| 검토 범위 | 현재 처리 결과 |
|---|---|
| 10월 월검토 §3·§4의 표기 차이 | §3·§4에 항목별 처리 결과와 잔여 차이 기록 |
| 이미 공개한 registry 밖 호스트 5곳(comply · flow · null · pf · sv) | 9/27\~29 정리 사실은 9월 결과로 유지. 조회한 날(2026-11-17)에는 이름이 해석되지 않아 분모 밖 |
| 그 밖의 registry 밖 이름 | 인증서 투명성 기록 기준으로 분모를 고정하고, 이번 회차에 4곳의 처리 결과를 확정(아래) |

**registry 밖 이름 13곳을 정한 기준.** 11월 17일 재단 도메인의 인증서 투명성 기록을 조회했습니다(기준 시각 15:56:14 KST). 공식 registry에 등재된 이름과 재단 도메인 자체를 제외한 뒤, 같은 날 15:56:10–15:56:53 KST의 DNS 조회에서 IPv4 주소(A 레코드)가 확인된 이름을 셌습니다. 와일드카드 DNS를 통해 주소가 반환된 이름과 내부망 등 공인 주소가 아닌 주소를 가리킨 이름도 포함했습니다. 웹사이트의 응답 여부는 집계 조건에 포함하지 않았습니다. 이렇게 얻은 **13곳을 11월 20일에 고정**했습니다(고정한 증빙 파일의 체크섬 목록 자체의 SHA-256 `2022c79d9ed4817dc11cf19f2953691cfd8ec024cb695db51cfe93700ef4ef7e`). 와일드카드 인증서로만 포괄된 개별 이름은 그 인증서 기록에 따로 나타나지 않으므로, 이 수는 조회로 확인한 하한입니다. 각 번호는 다음 회차에도 같은 이름을 가리킵니다. 이름의 공개 범위는 처리 후 정합니다(Q3 §13.1).

| 번호 | 유형 | 처리 결과 | 사유 |
|---|---|---|---|
| H-02 | 등재 서비스의 로그인 단계 부속 주소 | 유지 | 등재 서비스의 로그인 단계에서 쓰는 부속 주소라, 그 서비스의 일부로 두고 상태도 그 서비스를 따릅니다 |
| H-03 | 내부망 주소만 가리키는 이름 | 유지 | 공개 인터넷에서 닿지 않는 내부망 주소만 가리키는 이름이라, 공개 서비스가 아닌 것으로 둡니다 |
| H-07 | 등재 서비스의 별칭 주소 | 유지 | 공식 안내의 옛 링크가 쓰는 등재 서비스의 별칭 주소라, 그 서비스의 일부로 두고 상태도 그 서비스를 따릅니다 |
| H-09 | 공식 공시 문서가 연결하는 자료 파일 주소 | 유지 | 공식 공시 문서가 직접 연결하는 자료 파일 주소라, 그 연결이 깨지지 않도록 둡니다 |

위 13곳 중 이번에 처리 결과를 확정한 곳은 표의 **4곳**입니다. 보조 항목 X-01은 종료한 서비스의 옛 링크를 등재 서비스로 연결하므로 유지합니다. X-01은 인증서 기록 밖에서 찾은 주소여서 13곳과 유지 4곳의 집계에서 모두 제외했습니다. 나머지 항목의 처리 결과는 정해지는 회차의 월검토에 싣습니다. 기준일 이후 발견되는 이름은 고정한 13곳과 별도로 기록합니다. 이번 회차에 registry에 새로 등재한 이름은 없습니다. 10월 회차에 적은 관련 공개 문서의 오래된 링크·상태 표현은 이번 회차에 다시 확인하지 않았습니다.

Q3 §13.1의 공식 안내 설명 전면 대조는 이번 회차에 하지 않았습니다. Alpha의 핵심 작업·MCP를 SignalMap으로 이전하는 검토(Q3 §13의 다섯 조건 기준)와 Alpha의 공개 release 읽기도 이번 회차에 확인하지 않았습니다.

Q3 §7.2에 적은 대로 Passport의 분기 후 인증 지갑 증가에는 자동화 관련 분류 기록이 포함되므로 이용 증가로 해석하지 않습니다. Season 1의 지표는 [최종 보고](https://github.com/mossland/Disclosure-and-Materials/blob/main/disclosures/2026/2026-11-16_moc-activation-season1-final-report.md)에 기록했으며 이 월검토에서 재측정하지 않습니다.

### 6. registry 갱신과 다음 회차

11월 25일 14:49 KST 공개 registry의 `lifecycleReviewedAt`은 `2026-11-02T06:57:06Z`이고, 파일 SHA-256은 아래와 같습니다. 이 값은 이번 갱신 전 관측입니다.

`69d78556da441f63fddc55dffb144cfa8f55c348becbc2f24dc3bf097892e056`

이 값은 `MosslandOpenDevs/links`에서 이 파일을 마지막으로 바꾼 [PR #39](https://github.com/MosslandOpenDevs/links/pull/39)(병합 커밋 `0b67119`, 11월 6일 20:11 KST)의 파일과 같습니다. 11월 6일 이 병합 뒤부터 11월 25일 관측 때까지 links의 기본 브랜치(main)에 새 커밋은 없었습니다.

이 문서를 병합하기 전에 `lifecycleReviewedAt`을 이번 회차 registry 관측 시각 `2026-11-25T05:49:01Z`로 갱신해 links에 반영했습니다(`MosslandOpenDevs/links` [PR #40](https://github.com/MosslandOpenDevs/links/pull/40), 커밋 `a5fd2c0`, 2026-11-30 15:24 KST 배포 확인). 반영 뒤 공개 파일 SHA-256은 아래와 같습니다.

`f53aed5d7641090b4b22aee9f93c7d643b59aef2d5119dd96ab554ed0a358e1b`

이 시각은 이전 값 `2026-11-02T06:57:06Z`에서 날짜 기준 23일 뒤이고, 11월 안의 검토 시각입니다. 같은 반영에서 Alpha note의 11월 2일 관측값을 이번 관측값(상세 호출 `worst_status: warn`, `seo_pages` 2,698)으로 정정했고, Signal의 ‘실험’ 칩은 이번 결정에 따라 유지합니다. 그 밖의 등급·칩·`statusUrl`·다른 서비스의 note는 바꾸지 않았습니다.

| 공개 의무 | 현재 회차 기한 | 이 문서의 처리 |
|---|---|---|
| TRACKING #5 생명주기 월검토 | 2026-11-30 | 이 문서와 같은 PR에서 11월분 이행 링크와 12월분 기한 2026-12-31을 반영. 병합 시각과 기한 대비 판정은 후속 기재 |
| TRACKING #2 Season 1 최종 보고 | 2026-11-19 | 11/24 최종 보고 공시 병합 후 같은 날 Agora 공식 스레드에 답글 게시. 관리 목록은 두 단계 중 늦은 답글 게시를 기준으로 기한 5일 초과로 기록 |
| TRACKING #3 월간 시즌 요약 | 10월분 2026-11-07 · 11월분 2026-12-07 | 10월분 11/7 발행(당일 이행). 11월분은 최종 보고로 갈음(11/24, 관리 목록 기록) |

차기 월검토(12월분, 기한 2026-12-31)에서는 §3·§4의 잔여 항목과 §5 미결 항목의 진행 상황을 확인합니다. §5에서는 그때까지 확정된 처리 결과를 기록합니다. 기한이 별도로 정해지지 않은 실행 항목을 다음 월검토일까지 모두 완료하겠다는 새 약속으로 해석하지 않습니다. MIP-1 제4조에 따라 이 검토 결과를 2026 Q4 리포트에도 기재합니다.

### 7. 기한에 대하여

11월분 검토 결과의 공개 기한은 [공시 예고 관리 목록](https://github.com/mossland/Disclosure-and-Materials/blob/main/disclosures/TRACKING.md) #5의 **2026-11-30**입니다. 발행은 병합 시점이고, 기한 대비 판정은 병합 기록의 KST 날짜 기준으로 확정해 TRACKING #5에 적습니다.

### 8. 확인 경로와 관련 링크

* [links.moss.land](https://links.moss.land/) · [registry JSON](https://links.moss.land/ecosystem-registry.json) · [registry 스키마](https://links.moss.land/ecosystem-registry.schema.json)
* [MosslandOpenDevs/links](https://github.com/MosslandOpenDevs/links) — registry 변경 이력: [PR #39](https://github.com/MosslandOpenDevs/links/pull/39) · PR #40
* 서비스별 statusUrl: registry의 `statusUrl` 필드(16개). 하위 점검: `https://alpha.moss.land/api/health?detail=1&strict=1`
* [BRIDGE README](https://github.com/MosslandOpenDevs/bridge-2026#readme) · [bridge-2026 PR #47](https://github.com/MosslandOpenDevs/bridge-2026/pull/47) · [Algora 보존 정리 기록](https://algora.moss.land/api/activity?type=SYSTEM_STATUS) · [Medium RSS](https://medium.com/feed/mossland-blog)
* [2026 Q3 리포트](https://mossland.github.io/Disclosure-and-Materials/disclosures/2026-q3/) §13·§B · [10월 월검토](https://github.com/mossland/Disclosure-and-Materials/blob/main/disclosures/2026/2026-11-02_lifecycle-monthly-review.md) · [MIP-1 결과 공시](https://github.com/mossland/Disclosure-and-Materials/blob/main/disclosures/2026/2026-09-02_mip-1-lifecycle-policy-vote-results.md)
* [공시 예고 관리 목록(TRACKING)](https://github.com/mossland/Disclosure-and-Materials/blob/main/disclosures/TRACKING.md) #5 · [AI 생성 콘텐츠 표시 정책 v1.0](https://github.com/mossland/Disclosure-and-Materials/blob/main/disclosures/2026/2026-09-16_ai-content-labelling-policy.md)

---

### English Summary

**MIP-1 Lifecycle Monthly Review — November 2026**

This is the November round of the monthly registry review required by MIP-1 Article 4. Values are as of 25 November 2026, 14:49–17:26 KST (main observation at 14:49, supplementary checks at 14:52, 15:19, 16:22 and 17:25), except the links update record and one later Medium article (checked via the public RSS on 26 November), which are later. Times ending in Z are UTC; add nine hours for KST.

- The public deadline for the November round is 30 November 2026 (TRACKING #5). This document was prepared for publication within that deadline; publication is the merge time, and the outcome against the deadline is recorded in TRACKING #5 by the merge date (KST) (§7).
- The review covers the 17 services with a lifecycle classification in the official registry: 8 Beta, 7 Lab, 2 Archive and no Core, unchanged from September and October. No classification, operational-status or maintainer field changed. At the 25 November check, the registry file matched the version published on 6 November.
- All 16 registered status URLs returned HTTP 200 at the 14:49 KST observation on 25 November. That does not establish monthly uptime or the success of all work. Between the afternoon of 16 November and the early hours of 17 November, the SignalMap public site responded intermittently (HTTP 502 when checked between 04:45 and 04:50 KST on 17 November) and recovered at about 04:52 KST on 17 November (per internal records). This review does not tally service availability history. Alpha’s detailed check still reports `warn` on `db_backup` because no off-host copy exists; completion of a restore test has not been verified, and September’s carry-over of that item to Q4 stands. Its indexed page count rose from 2,540 to 2,698; the missing English brief for 14 September was not rechecked this round.
- All eight Beta services still lack a designated second maintainer. This review retains their Beta classifications and Article 3 exceptions; Core promotion requires the maintainer and second-maintainer deployment and recovery rights to be confirmed. Signal keeps its experimental chip as a Lab-class experimental service, and its 15 October AI notice remains on the home page (initial HTML, 16:22 KST); the home page’s initial HTML still shows `00` counters (browser rendering not checked), and the links README example about removing the chip has not yet been aligned (as of the 25 November check). City’s status response again aggregated six sister services as `ok` (16:22 KST); as in October, this is not counted as the midnight record feature having been started. Two other carry-overs remain open and unchanged: Media’s registry wording `Absorbed into SignalMap`, and the limited scope of MOSS.AO’s registered health response, which shows no sub-component checks; AO’s separate processing-metrics endpoint was again not rechecked.
- BRIDGE’s public [README](https://github.com/MosslandOpenDevs/bridge-2026#readme) no longer lists the past 20 October item: [PR #47](https://github.com/MosslandOpenDevs/bridge-2026/pull/47) (merge commit `cc8d5be`, 22 November 08:37 KST) replaced the direction-review schedule with a statement that BRIDGE is to become a static, read-only archive, with no date set. The conversion date and any registry classification change remain open.
- Algora’s read-only conversion of 12 October remains in place: its status response at 16:22 KST on 25 November showed `archived: true` and the same stop time as in the October round, `2026-10-12T03:04:37Z`. The public archive response on 25 November matched the October round. Eleven runs dated 1–11 October reported a total of 171,041 deleted rows. The response contained no November run records. The total covers only those eleven runs, and the policy assessment of those deletions remains open. On 25 November, each of the three home-page paths was checked three times. None of the returned HTML showed a `Running` or `LIVE` label. The auto-generated proposals keep their `passed` and `voting` labels in the read-only record with the archive notice. The registry reason’s `best-effort-frozen` wording and the ‘experimental’ chip on Algora’s links card remain. The policy assessment also covers the earlier content masking. The Foundation plans to compare the relevant provisions with the records from that period to assess how deletions and personal-data corrections should be handled. No new deadline is set. As documented in the October review, the 12 October archive conversion did not restore the public Decision Packet list lost in earlier restarts.
- The labelling corrections left open in October, which the Foundation had aimed as an internal target to complete before the November review, were not completed by this round and are recorded as not fulfilled: Alpha’s site-wide standard notice and the additional notice on its persona price commentary were not in the public HTML of the five pages checked on 25 November, AO’s `approved` wording was unchanged, and the dashboard’s market label ‘Circ / Total Supply (24h)’ remained in the deployed file. The work records examined for this review contain no decision on the final scope or wording of the corrections. No new deadline is set. The review covering the period in which the changes are made will report the outcome. Alpha’s site-wide standard notice is a policy §9 phased-rollout item with no blanket deadline; the price-commentary notice and the `approved` wording are recorded, as in October, as further explanatory corrections. Alpha’s 21 October Ask label and MOSS.AO’s 21 October basic AI notice remain in place (public HTML, 25 November; Alpha’s persona reply labels were not rechecked), Signal’s 15 October notice remains in place (home-page initial HTML), and the 6 November correction notice on the 28 August MOSS.AO articles and the 2 November authoring lines on four Medium articles remain in place (public RSS); no new Medium article had been published in November as of the 14:49 KST observation on 25 November; one new article was published later that day (18:37 KST, confirmed via the public RSS on 26 November). The Foundation will report its findings on how the article was written in the next review. If a required label is missing, policy §7 calls for correction within seven days of identifying the omission. Under §§2, 4 and 5 of the labelling policy, AI-assisted or AI-translated public READMEs and documents must end with an authoring label and a policy link. A 30 September review draft recorded some missing labels. The 3 November check also found missing labels in some public READMEs and documents updated by commits marked as AI co-authored after the policy took effect on 17 September. The date the responsible person first became aware of the omissions could not be verified. Even counting from 3 November, the seven-day correction period under §7 ended on 10 November. The omissions remained unresolved in this round. No correction date is set; the repositories and the outcome, with the correction date, will be recorded in the round in which it is resolved.
- The disclosure dashboard’s GOPAX tab was corrected on 9 November 2026. Before the correction it showed the last MOC-KRW trade on GOPAX (1 October 2026) as a ‘24h’ value and a placeholder for the 30-day high and low without any stale marker. Since the correction, while the exchange has suspended trading the tab shows no figures and carries a notice band (GOPAX notice #2608, trading suspended from 15:53 KST on 6 November 2026); exchange tabs with no collection for more than 24 hours are also blanked and negative placeholders are no longer shown. The deployed file on 25 November carried the notice and its scheduled switch to a neutral wording after 00:00 KST on 1 December 2026. The exchange’s circumstances and the reason for the suspension are outside this document. The dashboard’s public ticker API (`/api/getTickerKrw`) still returns GOPAX’s last collected values (6 November, 15:48 KST) without an age indicator (checked at 17:25 KST on 25 November), and the registry’s GOPAX status remains `operational`. The official GOPAX API address cited as evidence in Q3 §2.4 returned an HTTP 404 error when checked at 17:25 KST on 25 November (since 6 November, per internal records); the report files are unchanged. The market label ‘Circ / Total Supply (24h)’ remains in the deployed file (recorded above as not fulfilled), and missing English in supply-schedule rows outside the public response, recorded in the October round, was not rechecked in this round. The dashboard bundle checked on 25 November still contained the data URL and expected SHA-256 hash for the Q3 card published on 23 October. On 25 November the Q3 report and its six supporting files, including [development-data.json](https://mossland.github.io/Disclosure-and-Materials/disclosures/2026-q3/development-data.json) and [onchain-supply.json](https://mossland.github.io/Disclosure-and-Materials/disclosures/2026-q3/onchain-supply.json), returned HTTP 200 and matched the October observation by SHA-256; this is a file check, not a new calculation.
- This round records the first results for names outside the registry under the second Q4 task in Q3 §13. The certificate-transparency records for the Foundation’s domain had a reference time of 15:56:14 KST on 17 November. After excluding the domain itself and names listed in the registry, the review counted names for which DNS returned an IPv4 address (A record) between 15:56:10 and 15:56:53 KST that day. This included names resolved through wildcard DNS and names pointing to non-public addresses. An HTTP response was not required. The resulting **13 names** were fixed on 20 November (SHA-256 of the frozen evidence checksum manifest: `2022c79d9ed4817dc11cf19f2953691cfd8ec024cb695db51cfe93700ef4ef7e`). Names covered only by a wildcard are not listed individually in that certificate’s record, so 13 is a lower bound for this lookup. Each number will continue to identify the same name, and the scope of naming will be decided after handling is complete (Q3 §13.1). **Four of the 13 names were kept.** H-02 is an address used during sign-in to a registered service. H-07 is an alias used in an older official link to a registered service. Each remains part of its respective service and follows its status. H-03 points only to an internal-network address that is unreachable from the public internet and is treated as outside the public service list. H-09 hosts files linked directly from official disclosures and is kept so those links continue to work. X-01 is a separate redirect that keeps old links from a closed service working. It was found outside the certificate records and is excluded from both the 13 names and the four outcomes. Results for the remaining names will be published as they are decided. Names discovered after the reference date are recorded separately from the fixed set. No name was added to the registry in this round. The five hosts cleaned up in September (comply, flow, null, pf and sv) did not resolve on 17 November and are outside the fixed set. The October follow-up on outdated links and status wording was not rechecked. The full comparison of official service descriptions under Q3 §13.1 remains open. This round did not assess the first Q4 task, including whether Alpha reads the public data release or whether to move its core tasks and MCP to SignalMap. The Q4 report’s scorecard will assess both tasks.
- At the 25 November 14:49 KST observation, the registry review timestamp was `2026-11-02T06:57:06Z`, with file SHA-256 `69d78556da441f63fddc55dffb144cfa8f55c348becbc2f24dc3bf097892e056`, which matches the file as last changed by links [PR #39](https://github.com/MosslandOpenDevs/links/pull/39) (merge commit `0b67119`, 6 November). No further commits landed on the links default branch between that merge and the 25 November observation. Before this document was merged, the timestamp was updated to this round’s registry observation time, `2026-11-25T05:49:01Z`, and reflected in links (`MosslandOpenDevs/links` [PR #40](https://github.com/MosslandOpenDevs/links/pull/40), commit `a5fd2c0`, deployment confirmed 2026-11-30 15:24 KST; file SHA-256 after deployment `f53aed5d7641090b4b22aee9f93c7d643b59aef2d5119dd96ab554ed0a358e1b`). That is 23 calendar days after the previous value and falls within November. The same change updated the Alpha note to this round’s observed values (detailed call `worst_status: warn`, `seo_pages` 2,698); Signal’s experimental chip is kept under this round’s decision, and other classifications, chips, `statusUrl` values and other services’ notes were not changed.
- TRACKING #5’s November item is due on 30 November; the same pull request as this document records the fulfilment link and the December deadline of 31 December, and the merge time and outcome against the deadline follow in a separate update. For TRACKING #2, the Season 1 final report was merged on 24 November and the required reply was posted to the official Agora thread later that day. The tracking list uses the later step to record fulfilment five days after the 19 November deadline. For TRACKING #3, the October season summary was published on its deadline of 7 November. The November summary (due 7 December) is covered by the final report published on 24 November, as recorded in the tracking list. As stated in Q3 §7.2, the post-quarter increase in Passport verified wallets includes records classified as automation-related and is not read as an increase in use; Season 1 metrics are in the [final report](https://github.com/mossland/Disclosure-and-Materials/blob/main/disclosures/2026/2026-11-16_moc-activation-season1-final-report.md) and are not re-measured here. The existing MIP-1 retrospective case is updated without adding a new live or agent-decision case. The December review, due on 31 December, will check progress on the outstanding items in §§3–4 and the open items in §5. It will report any §5 outcomes confirmed by then. Items without a separate deadline have no new completion date. Under Article 4, this review will also be reported in the 2026 Q4 report.

작성 방식: **AI 보조 · 사람 검토** · 영문 요약 **AI 번역 · 사람 검토** · [AI 생성 콘텐츠 표시 정책 v1.0](./2026-09-16_ai-content-labelling-policy.md) / Authoring: **AI-assisted · human-reviewed** · English summary **AI-translated · human-reviewed** · [AI-Generated Content Labelling Policy v1.0](./2026-09-16_ai-content-labelling-policy.md)

**모스랜드**
**Mossland**
