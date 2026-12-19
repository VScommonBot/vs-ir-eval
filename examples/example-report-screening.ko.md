# VS IR Evaluation Screening Memo — 예시 보고서 (가상 데이터)

> **이 문서는 산출물 형태를 보여주는 예시입니다.** 회사명, 수치, 인물은 전부 가상이며 실제 기업·개인과 무관합니다. 숫자는 이 저장소의 `examples/*.json` 가상 입력으로 `scripts/ir_calc.py`를 실행한 재계산 결과입니다. 실제 보고서에서는 입력 자료와 외부 검증 출처를 명시하세요.

- **모드**: screening (사전 검토 메모)
- **출력 언어**: 한국어
- **입력 자료**: 가상 사업계획 요약 1건, 가상 지표 입력(`examples/score.json`, `examples/metrics.json`, `examples/market.json`, `examples/captable.json`)
- **외부 검증**: 미수행(검색 도구 없음). 시장·경쟁 항목은 확인 체크리스트로 대체했습니다.

## 1. Executive Summary

- **한 줄 평가**: 소상공인 재고관리 SaaS로 유상 고객 초기 검증은 있으나, 획득비용 대비 유지 경제성과 시장 규모 산정의 일관성이 약합니다.
- **공개 등급**: 미흡 (Weak)
- **검토 의견**: 보완 후 재검토 (Improve first)
- **핵심 근거**: 설립 후 3년 미만 가중치 기준 가중 점수 57.5점(보조값). 팀·전략 축은 상대적으로 낫지만 확장/회수 축(4/10)이 낮고, 주장 LTV/CAC 5.0배가 재계산 2.59배와 어긋납니다.
- **가장 큰 미검증 가정**: 월 해지율 3%가 코호트 기준으로 유지된다는 가정. 이 가정이 흔들리면 LTV와 회수기간이 함께 무너집니다.

## 2. Evidence Trace

| Lens | Score | Evidence | Gap |
|---|---:|---|---|
| Team | 7/10 | 가상 입력 기준 도메인 경력 보유로 가정 | 고객 현장 근무·관찰 기록 없음 |
| Market | 6/10 | 하향식 TAM 5,000억 원 주장 | 상향식 TAM 1,200억 원과 4.17배 차이 |
| Moat | 5/10 | 메시지 기반 발주 워크플로 차별화 주장 | 전환비용·데이터 축적 증거 없음 |
| Scale/Exit | 4/10 | SOM 하향식 50억 원 주장 | 상향식 SOM 12억 원, 확장 경로 미제시 |
| Strategy/TIPS | 6/10 | 국내 법인·초기 단계로 프로그램 검토 대상 가정 | 선정 요건 대조 자료 없음 |

가중 점수 57.5점은 근거 정렬용 보조값이며 투자 결정이 아닙니다.

## 3. Key Upsides

- 월 ARPU 10만 원, 매출총이익률 70%로 단위경제의 출발점은 나쁘지 않습니다.
- 런웨이 주장 12개월이 재계산과 일치해 현금 계획의 산수는 맞습니다.
- 팀 축 점수가 가장 높아, 고객 증거만 보강되면 재검토 여지가 있습니다.

## 4. Key Risks

- LTV/CAC 주장 5.0배 vs 재계산 2.59배 불일치. CAC 90만 원, 회수기간 12.86개월로 획득 효율이 낮습니다.
- 번 멀티플 2.5배로 성장 대비 자금 효율이 낮고, 런웨이 12개월은 다음 조달 준비 기간으로 짧습니다.
- 시장 규모 두 방식(하향식/상향식)이 TAM·SAM·SOM 모두 4.17배 차이 나 정의가 맞지 않습니다.

## 5. Follow-Up Checks

- 코호트별 해지율 원자료와 CAC 산정 범위(인건비 포함 여부) 확인.
- 상향식 고객 수 10만 곳의 출처와 유료 전환 가능 비율 근거 확인.
- 가상 프리A 조건(프리머니 50억 원, 투자 10억 원) 기준 라운드 후 창업자 지분 65.77%(A 51.15% + B 14.62%)와 옵션풀 추가 5%의 필요성 확인. 우선권 조건은 입력이 없어 1배·비참가로 가정했으므로 계약 원문 대조 필요.

## 6. Do Gap / Deployment Reality

| Item | Evidence | Gap | Follow-up |
|---|---|---|---|
| Heard | 창업자 주장 중심의 고객 인터뷰 요약(가상) | 인터뷰 원문·녹취 없음 | 인터뷰 노트 5건 이상 요청 |
| Seen | 사용 로그 제시 없음 | 실제 발주 행동 관찰 기록 없음 | 매장 현장 PoC 로그 요청 |
| Done | 팀의 매장 근무 경험 미제시 | 고객 업무 직접 수행 증거 없음 | 창업자 현장 근무 기록 확인 |
| Deployment burden | 메시지 채널 연동 주장 | 기존 POS·재고 시스템 연동 부담 미설명 | 연동 범위와 승인 절차 확인 |

Source lens: David Kim, *Nobody Understands by Watching*, OPENSEE, 2026.

## 7. Market / Competitor / Fact Check

| Item | Founder claim | Externally verified fact | Status | Source |
|---|---|---|---|---|
| TAM | 5,000억 원 | 미확인 | 미수행(검색 도구 없음) | — |
| SOM | 50억 원 | 상향식 재계산 12억 원과 불일치 | 내부 재계산만 수행 | `examples/market.json` |
| LTV/CAC | 5.0배 | 재계산 2.59배 | 불일치 | `examples/metrics.json` |
| 런웨이 | 12개월 | 재계산 12.0개월 | 일치 | `examples/metrics.json` |

## 8. VCS Search Guidance

- **Investor search**: https://www.vcs.go.kr/web/portal/investor/list
- **Fund search**: https://www.vcs.go.kr/web/portal/rsh/list
- **Caveat**: Candidates are outreach examples, not recommendations or confirmed investment fit.

## 9. YC Requests for Startups Fit

| Match | Relevant RFS theme/year | Evidence from startup | Gap | Source |
|---|---|---|---|---|
| Not checked | — | — | 외부 페이지 확인 미수행 | Y Combinator, Requests for Startups, https://www.ycombinator.com/rfs, checked — |

> This is a pre-review aid, not investment advice or an investment decision.
