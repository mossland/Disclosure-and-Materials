# 공시 예고 관리 목록 — Disclosure Tracking

후속 공시를 **예고한** 공시는, 발행 시점에 그 예고 항목을 이 목록에 등록합니다.

2026 Q2 분기 리포트 §13.1이 상시 운영 규범 「공시 예고 이행 절차」로 정한 것입니다:
(1) 후속 공시를 예고하는 공시는 발행 시점에 **예고 항목·트리거 사건·담당·기한**을 이 목록에 등록하고,
(2) 정부 과제·외부 협력 건은 공표·협약 체결·착수 시점을 **사전에 트리거로 고정**하며,
(3) 분기 리포트에서 예고된 공시 항목의 이행 여부를 **전수 점검**합니다.

이 목록이 없어서 Day 30 보고(2026-09-08)가 예고 기한을 넘겼습니다. 그 위반을 계기로 만든 문서이며,
빈 목록이 아니라 **미이행 항목이 남아 있는 상태로 시작**합니다.

## 담당 표기 규칙

담당은 MIP-1이 각 서비스·저장소에 부여한 **maintainer 핸들**로 적습니다. 개인 식별 정보는
이 공개 저장소에 두지 않습니다 (`AGENTIC_ASSURANCE.md` §9와 같은 취지).

## 기한 표기 규칙

- **날짜가 정해진 예고**는 그 날짜를 그대로 적습니다.
- **외부 사건에 종속되는 예고**(정부 발표, 협약 체결 등)는 재단이 통제할 수 없는 시점이므로,
  분기 경계로 판정하지 않고 **트리거 사건 + 그로부터의 대응 기한**으로 적습니다.
  Q2 리포트가 이 형식을 규범으로 정한 이유는, 2026-04-21 공시의 후속이 기한 없이 늘어져
  8월 4일에야 발행된 전례 때문입니다.

## 미이행 (Open)

| # | 예고 항목 | 예고한 공시 | 트리거 사건 | 담당 | 기한 | 상태 |
|---|---|---|---|---|---|---|
| 4 | AX Sprint 실증 마일스톤 공시 | [2026-08-04](2026/2026-08-04_ax-sprint-selection-and-agreement-follow-up.pdf) | 실증 착수 인지 | `MosslandOpenDevs` | 트리거 +14일 | 대기 (트리거 미발생) |
| 5 | MIP-1 생명주기 월 1회 검토 결과 | [2026-09-02](2026/2026-09-02_mip-1-lifecycle-policy-vote-results.md) 제4조 | 매월 | `MosslandOpenDevs` | 매월 말일 | 9월분 이행 — [2026-09-30 검토 결과](2026/2026-09-30_lifecycle-monthly-review.md), 2026-09-30 12:39 UTC 병합 ([PR #21](https://github.com/mossland/Disclosure-and-Materials/pull/21)). **10월분 기한 2026-10-31 초과** — [2026-11-02 검토 결과](2026/2026-11-02_lifecycle-monthly-review.md), 2026-11-06 11:22 UTC 병합 ([PR #29](https://github.com/mossland/Disclosure-and-Materials/pull/29), 6일 초과). 사유: 초안은 기한 전에 준비했으나 발행 전 사람 검토·승인이 기한 안에 끝나지 않았습니다(해당 문서 §7). Q3 후속(Alpha AI 표시 정정·MOSS.AO 기본 AI 안내 10/21, ④-1 대시보드 카드·표기 10/23, ④-4 공개 근거 10/19 공개·11/2 재확인)과 남은 조치는 해당 문서 §4. **11월분 기한 2026-11-30 당일 이행** — [2026-11-25 검토 결과](2026/2026-11-25_lifecycle-monthly-review.md), 2026-11-30 06:31 UTC 병합 ([PR #36](https://github.com/mossland/Disclosure-and-Materials/pull/36)). **12월분 기한 2026-12-31 기한 내 이행** — [2026-12-28 검토 결과](2026/2026-12-28_lifecycle-monthly-review.md), 2026-12-30 00:54 UTC 병합(기한 판정은 KST 기준, [PR #44](https://github.com/mossland/Disclosure-and-Materials/pull/44)). 2027년 1월분 기한 2027-01-31 |
| 6 | 참여율(%) 화면 표시 — 데이터 연동 완료 시 공시 | [2026-08-14](2026/2026-08-14_moc-activation-season1-vote-results.md) 원칙 2 | 집계 API가 검증 MOC 합계를 반환 | `MosslandOpenDevs` | 트리거 +14일 | 대기 (미구현) |

## 이행 완료 (Closed)

| # | 예고 항목 | 예고한 공시 | 기한 | 이행 | 비고 |
|---|---|---|---|---|---|
| 8 | Q3 리포트 §B를 확정 정책 기준으로 갱신 | [2026-09-16](2026/2026-09-16_ai-content-labelling-policy.md) §5·§9 | Q3 리포트 발행 당일 (2026-10-19) | [Q3 리포트 v1.0 §B](https://mossland.github.io/Disclosure-and-Materials/disclosures/2026-q3/#appB) — 2026-10-19 09:05:47 UTC (18:05:47 KST) 병합 ([PR #27](https://github.com/mossland/Disclosure-and-Materials/pull/27), 커밋 `6ba4a78`) | 발행 당일 이행. 확정 정책에 따른 작성·검토 절차와 정책 링크 반영. 정책 §9의 Q3 리포트 적용 상태 동시 갱신 |
| 0 | **Day 30 보고** (공시 1건 + Agora 포럼 답글) | [2026-08-14](2026/2026-08-14_moc-activation-season1-vote-results.md) §5 | **2026-09-06** | 공시 [2026-09-08 Day 30 보고](2026/2026-09-08_moc-activation-season1-day30.md) — 2026-09-09 03:54 UTC 병합 · 포럼 답글 [스레드](https://agora.moss.land/forum/6a4decc73697e1a9d307e33a) — 2026-09-09 12:54 KST 게시 | **기한 3일 초과.** 이 목록이 없어 기한이 기억에만 의존했다 — 본 문서를 만든 계기다. 약속은 공시와 답글 한 쌍이었고, 둘 다 확인된 뒤에 닫았다 |
| 9 | Q1·Q2 리포트 §B에 확정판 발행 갱신 안내 추가 (문구 1줄, 수치 무변경) | [2026-09-16](2026/2026-09-16_ai-content-labelling-policy.md) §5 | **2026-10-17** (정책 발행 2026-09-17 +30일) | [Q1 리포트 §B](https://mossland.github.io/Disclosure-and-Materials/disclosures/2026-q1/#appB) · [Q2 리포트 v1.3 §B·§D](https://mossland.github.io/Disclosure-and-Materials/disclosures/2026-q2/#appB) — 2026-09-17 10:03 UTC 병합 ([PR #17](https://github.com/mossland/Disclosure-and-Materials/pull/17), 커밋 `e535a10`) | 기한 30일 전 이행. Q1은 §B 갱신 문단(KO/EN) 추가, Q2는 v1.3 개정으로 기록(§D 이력). 수치·절차 무변경. 정책 §9 표 동시 갱신 |
| 7 | AI 표시 정책 첫 적용 사례 — 재단 발행물 1건에 §4 표시 적용 + 링크 공개 | [2026-09-16](2026/2026-09-16_ai-content-labelling-policy.md) §9 | **2026-09-30** (Q3 종료) | 공시 [2026-09-30 MIP-1 생명주기 월 1회 검토 결과](2026/2026-09-30_lifecycle-monthly-review.md) · [2026-09-30 관찰 가능한 에이전트 결정 사례 — 집계 정의 고정과 2026 Q3 집계](2026/2026-09-30_agent-decision-cases-definition-q3.md) — 두 문서 말미에 정책 §4 작성 방식 표시(AI 보조 · 사람 검토 · 정책 링크) 적용 — 2026-09-30 12:39 UTC 병합 ([PR #21](https://github.com/mossland/Disclosure-and-Materials/pull/21), 커밋 `cbe553b`) | 기한 당일 이행. 정책 §9 이행 현황 표 동시 갱신 |
| 1 | **Day 60 보고** (공시 1건 + 포럼 답글) | [2026-08-14](2026/2026-08-14_moc-activation-season1-vote-results.md) §5 | **2026-10-06** | 공시 [2026-10-07 Day 60 보고](2026/2026-10-07_moc-activation-season1-day60.md) — 2026-10-07 06:11 UTC 병합 ([PR #24](https://github.com/mossland/Disclosure-and-Materials/pull/24), 커밋 `14dd3b1`, 증빙 같은 커밋) · 포럼 답글 [스레드](https://agora.moss.land/forum/6a4decc73697e1a9d307e33a) — 2026-10-07 15:14 KST 게시 | **기한 1일 초과.** 지표는 실제 관측일 2026-10-07 값이며 10-06 값으로 소급하지 않았다. 약속은 공시 문서·증빙 커밋·포럼 답글 한 묶음이었고, 셋 다 확인된 뒤에 닫았다 |
| 2 | **Season 1 최종 보고** (시즌 전체 지표 + Season 2 판단 자료) | [2026-08-14](2026/2026-08-14_moc-activation-season1-vote-results.md) §5 | **2026-11-19** (종료 +14일) | [최종 보고](2026/2026-11-16_moc-activation-season1-final-report.md)와 [증빙](2026/2026-11-16_moc-activation-season1-final-report-evidence/)은 2026-11-24 13:53:23 KST에 병합됐습니다([PR #33](https://github.com/mossland/Disclosure-and-Materials/pull/33), 커밋 `77af205`). [Agora 공식 스레드](https://agora.moss.land/forum/6a4decc73697e1a9d307e33a)의 최종 보고 답글은 2026-11-24 13:56:21 KST에 게시됐습니다([게시 기록](https://agora.moss.land/api/agora-comments/6a4decc73697e1a9d307e33a), 댓글 ID `6b0518f5ff240812884ea099`). | **이행일 2026-11-24 · 기한 5일 초과.** 공시 병합과 답글 게시 중 늦은 쪽인 답글 게시일(한국 날짜)을 기준으로 판정했습니다. 발행 전 점검 당시 지연 사유는 확인되지 않았습니다. |
| 3 | **월간 시즌 요약 공시** | [2026-08-14](2026/2026-08-14_moc-activation-season1-vote-results.md) 원칙 4 | 익월 7일<br>8월분 2026-09-07<br>9월분 2026-10-07<br>10월분 2026-11-07<br>11월분 2026-12-07 | 8월분 [Day 30 보고](2026/2026-09-08_moc-activation-season1-day30.md) §3 — 2026-09-09 12:54:32 KST 병합 ([PR #12](https://github.com/mossland/Disclosure-and-Materials/pull/12))<br>9월분 [Day 60 보고](2026/2026-10-07_moc-activation-season1-day60.md) §3 — 2026-10-07 15:11:16 KST 병합 ([PR #24](https://github.com/mossland/Disclosure-and-Materials/pull/24))<br>10월분 [10월 월간 시즌 요약](2026/2026-11-06_moc-activation-season1-october-summary.md) — 2026-11-07 08:26:56 KST 병합 ([PR #31](https://github.com/mossland/Disclosure-and-Materials/pull/31))<br>11월분 [시즌 1 최종 보고](2026/2026-11-16_moc-activation-season1-final-report.md) §3·§4 — 2026-11-24 13:53:23 KST 병합 ([PR #33](https://github.com/mossland/Disclosure-and-Materials/pull/33)) | **8월분 2일 초과**, **9월분·10월분 기한 당일 이행**. 9월분 당월 카운터는 2026-09-30 23:50 UTC 관측값입니다. 10월분은 월 경계 전 마지막 보존 관측(2026-10-14 04:54 UTC)과 경계 뒤 관측(11월 2일·6일)을 기록했고, 경계 직전 관측은 없습니다(10월 요약 §3).<br>**11월분 이행일 2026-11-24 · 기한 13일 전.** 11월 1일부터 시즌 종료일인 11월 5일까지의 요약을 최종 보고로 갈음했습니다. 기본 브랜치 병합일(한국 날짜)을 기준으로 시즌 1의 8~11월 네 회차가 모두 이행됐습니다. |

## 운용

- 예고를 담은 공시를 발행할 때 **같은 PR에서** 이 목록에 행을 추가합니다.
- 이행하면 Open에서 Closed로 옮기고, 이행한 공시를 링크합니다. **행을 지우지 않습니다** —
  기한을 넘긴 사실도 기록으로 남습니다.
- 분기 리포트 작성 시 Open 표를 전수 점검하고, 그 결과를 리포트에 기재합니다.
- **반복 항목**(매월·매분기)은 회차마다 기한을 계산해 상태 칸에 적습니다. 상태 `예정`은
  **그 회차의 기한이 아직 오지 않았을 때만** 씁니다 — 기한이 지났으면 `초과`와 그 사유를
  적습니다. 이 규칙이 없어 3번 항목이 8월분 기한(2026-09-07)을 넘긴 뒤에도 `예정`으로
  남아 있었고, 같은 표에서 0번 항목의 기한 초과를 기록하던 시점에도 그대로였습니다.
- 다른 공시가 예고 항목을 **갈음**했다면 그 공시를 상태 칸에 링크하고, 갈음했다는 사실과
  기한 대비 발행 시점을 함께 적습니다. 갈음은 이행이지만 **기한을 지웠다는 뜻은 아닙니다.**

---

작성 방식: **AI 보조 · 사람 검토** (2026년 9월 17일 이후 추가·수정한 일부 항목; 2026-12-14 표시 누락 보완) · [AI 생성 콘텐츠 표시 정책 v1.0](2026/2026-09-16_ai-content-labelling-policy.md)
