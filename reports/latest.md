# 한국 주식시장 방향성 리포트

- 생성 시각: `2026-12-11T22:57:49+09:00`
- 단기 판정: **중립/상승 경계** / 신뢰도: 중간
- 중기 판정: **상승 우세** / 신뢰도: 중간~높음
- 총점: **1.26** = 상승 4.0 + 하락 -2.74

## 핵심 시장 지표

| 항목 | 값 | 비고 |
|---|---:|---|
| KOSPI | N/A |  |
| KOSDAQ | N/A |  |
| USD/KRW | 1,325.68 | 1M -0.79% |
| SOX | 1W -12.07% | 1M -12.04% |
| VIX | 26.06 | 위험선호/공포 지표 |
| WTI | 77.70 | 1M -10.20% |

## KOSPI/KOSDAQ 분리 모델

| 시장 | 단기 판정 | 중기 판정 | 총점 | 상승점수 | 하락점수 |
|---|---|---|---:|---:|---:|
| KOSPI | 중립/상승 경계 | 상승 우세 | 1.26 | 4.0 | -2.74 |
| KOSDAQ | 중립/상승 경계 | 상승 우세 | 1.26 | 4.0 | -2.74 |

## 예측 모델표

| 분류 | 신호 | 관측값 | 방향 | 점수 | 가중 | 해석 |
|---|---|---|---|---:|---|---|
| 가격/추세 | KOSPI 중기 모멘텀 | 1M -5.21%, 3M -28.18%, 6M -34.49% | 하락 | -0.5 | 높음 | 지수 자체의 중기 추세가 강하면 급락보다 눌림 후 재상승 확률이 커진다. |
| 수급 | KOSPI 외국인 순매수 | 5D 0억, 10D 0억 | 상승 | 1.0 | 매우 높음 | 한국 시장은 외국인 매매가 단기 방향을 지배하는 경우가 많다. |
| 수급 | KOSPI 개인 순매수 방어 | 개인 5D 0억, 기관 5D 0억 | 중립 | 0.0 | 중간 | 외국인 매도를 개인이 받아내는 구조는 단기 과열/분산 매물 신호가 될 수 있다. |
| 환율 | USD/KRW | 1,325.68, 1M -0.79% | 하락 | 0.5 | 높음 | 원화 약세는 외국인 환차손 우려와 할인율 부담을 높인다. |
| 글로벌/반도체 | Philadelphia SOX 단기 흐름 | 1W -12.07%, 1M -12.04% | 하락 | -1.0 | 높음 | 한국 반도체 대형주는 미국 반도체 지수와 단기 연동성이 높다. |
| 펀더멘털 | 반도체/HBM·수출 뉴스 | 수출·반도체·HBM 긍정 키워드 확인 | 상승 | 1.5 | 높음 | 한국 지수의 이익 개선은 반도체 수출 사이클에 크게 의존한다. |
| 금리 | 미국 10년물 | 4.891%, 1M -2.14% | 하락 | 0.0 | 중간~높음 | 미 장기금리 상승은 성장주와 고PER 반도체 밸류에이션을 압박한다. |
| 리스크 | VIX | 26.06 | 상승 | -1.0 | 중간 | VIX 20 이하에서는 위기성 급락보다 일반 조정일 가능성이 커진다. |
| 원자재 | WTI 유가 | 77.70달러, 1M -10.20% | 하락 | 0.0 | 중간 | 고유가는 한국의 비용·무역수지·물가 부담을 키운다. |
| 업종 | 반도체/자동차 장중 흐름 | 반도체 +0.00%, 자동차 +0.00% | 상승 | 0.5 | 높음 | KOSPI 지수 기여도가 큰 업종이 밀리면 지수 조정 압력이 커진다. |
| 국내금리 | 한국은행 기준금리 | 2.50% | 상승 | 0.5 | 중간 | 국내 기준금리 안정은 밸류에이션 하방을 일부 완충한다. |
| 피드백 | 전일 09시 예측 vs 마감 장세 | 전일 09시 예측 불일치: 예측=mild_bullish, 실제=bearish(-3.74%) | 하락 | -0.24 | 동적 | 전일 오전 예측과 마감 장세의 적중/불일치 결과를 다음 장세 예측 점수에 반영한다. |

## 백테스트 요약

| 시장 | 표본 | 승률 | 평균 선행수익률 | 제안 가중치 | 우수 신호 |
|---|---:|---:|---:|---:|---|
| KOSPI | 220 | 53.64% | 0.49% | 0.07 | 모멘텀 롱 |
| KOSDAQ | 220 | 50.45% | -0.39% | 0.01 | 모멘텀 숏 |

## 피드백 반영

- 적용 여부: 적용
- 점수 보정: **-0.24**
- 누적 표본: 105
- 누적 적중률: 42.86%
- 최근 피드백: 전일 09시 예측 불일치: 예측=mild_bullish, 실제=bearish(-3.74%)

## 결론

- **단기(1~5거래일)**: 외국인 매도, 원화 약세, SOX 단기 조정, 유가/금리 부담 때문에 조정 우위입니다.
- **중기(1~3개월)**: 반도체/HBM 및 수출 사이클이 살아 있어 조건부 상승 여지는 유지됩니다.
- 확인할 트리거: 외국인 KOSPI 순매수 전환, USD/KRW 1,500원 하향 안정, SOX 반등, 삼성전자/SK하이닉스 재상승.

## 주요 뉴스 헤드라인

- [[오늘 증시 전망] 코스피 5,350선 회복했지만 뉴욕증시 급락…11일 외국인 수급·반도체주 시험대 - 업코리아](https://news.google.com/rss/articles/CBMibkFVX3lxTE95R2tNb0xZWnIyN1hDSzNtMVRIN0twVDN6MkkxNWdKN1BQSXptMWxKc1F2dUxsbWNMaTFmZVpmSFl3UGhEMklxdG5xQ2w1a0ZyQUQ3U1BoSFlGX2l5RFNWaFNETzJHTTVkVlFiR3pn?oc=5) — 업코리아
- [[오늘 증시 전망] 미국 기준금리 4.00~4.25%로 인상…코스피 5,260선, 외국인 매도 진정될까 - 업코리아](https://news.google.com/rss/articles/CBMibkFVX3lxTE9rVzFmMVZoQXZCdDV2UnJFdUpNMXUyY09NYmFtMU5vZHBQTjZVaW8zNU9ncEVnRmJ0LVJYcHU4XzdfcFR4QzEzeVJOczVvSU1qRVh1ZmFLNWNKZmd4RVk2WjlBeWZzWHBSVmRYa1BR?oc=5) — 업코리아
- [[주간시황] AI 투심 냉각에 나스닥 7.7% 급락…코스피도 반도체 약세에 '휘청' : 네이버 블로그 - Naver Blog](https://news.google.com/rss/articles/CBMijwFBVV95cUxPdGJIb2pYZWV0bnFRRXBLTEFrNlo1WE51b2xsMlJRTWt3a3lWTThWSWhuaXVoUlVZNTN3UXl2M3U0eUJTU1JYYXhKRVdPbEh6RS1vaTB6RlBubGltY3ZuanRZajNHMnQwUGdrUklBOTVZTDIyenpnWmIyamNYT1dseGoybVZuUXB1bThDR2RKYw?oc=5) — Naver Blog
- [한국차·반도체 정조준 관세 경고와 12월 증시 향방 진단 > 코스피 3000선 위기설과 외국인 이탈의 냉정한 실체 해부 - 데일리머니](https://news.google.com/rss/articles/CBMickFVX3lxTE1yVXdmVjJmTEMwWklkNFlxLVZ4LTAzZzBSdUhJQm1IdDFxMU1VbVRpSVI2NlFVQW54ZEJVMTVhUjlJMHBnTllVZ3J3bXVFeHZFaV9EQXE1RDJJQ2N3V21JamdkUmVsVTRMNHNHM0JacVhrUQ?oc=5) — 데일리머니
- [7000피 아슬아슬한데 "1만2000 간다"…외국인 돌아온 코스피, 복병은 - 머니투데이](https://news.google.com/rss/articles/CBMiaEFVX3lxTFBtYk1BaU5NLUlPdWlyUTFldGdmX2NJbm9IVjBnaG1oTllIVXNIMUstX1JFRDZBOG0yVFFROWZNb3Q4TmI4V3ZUT2JQdjE2dWNQY1ZFMUxzQkduNGVDVUZORzZ2Q184WGZI0gFuQVVfeXFMUHpoR3RYWHJtNG04SWtxS25pajJGZFBFTktlRWZBb0dTdzNibV8ybXFrSndDbjBiWi0zN01zY3R6RVVablQ5eU1KT3RXamxadHR4bnNSb0J3b2dYUjhBQy1KT3JIOHo4SEl1YlhNYXc?oc=5) — 머니투데이
- [외국인 19일간 '66조 코스피' 매도···1530원 고환율에 수급 불안 가중 - 뉴스핌](https://news.google.com/rss/articles/CBMiXEFVX3lxTE1CZC1NVWFUeGVtdUlMRmxWQTJ3R1NzZlNsN0dWNmxVMU9jdmNNdjBnTTlkMTJsakdWYTFtSU9VSFQ0djFWRnFXMGJReFVENTdXSWZwTlhMb1NrQm9z?oc=5) — 뉴스핌
- [코스피 7000 재돌파할까…다음주 증시 향방 가를 3대 변수는? - 한국경제](https://news.google.com/rss/articles/CBMiWkFVX3lxTFBvOE82RnJDdXIzbmxEb3BoWGdhbzMwbXJjUlNDVk5ZVmRZcGV3RWlXMzdvVExYaTZvSnpQckNlN1p6UVBVQmxQTnp1TTJCNl84VUNyMGJUVjMtUQ?oc=5) — 한국경제
- [코스피, '검은 월요일' 오나?…주말 美 반도체 급락에 고환율 덮쳤다 - 한국일보](https://news.google.com/rss/articles/CBMibkFVX3lxTE5tWkc4cmNUODU3anotR0FVYk83NUVNdE1wbU9NYW5XTVVGZV9Ib2pqSkk1aHVuNUtHQzNjLWVsSUlJRlRvS0E2aW1nZDhMcHVHWFpiSERJR05zREtvZXJHeWwtQjFjTUl2b0pCZ2tn0gFzQVVfeXFMTVQtakFqeXdIY01HQlJvcGxHbmdudFpQVE1yZVAxRFFKVkIwQmttODhpVU85cUJCdWZOaDVXNWNwV3dyUWV2YVEzYVZKSEpuOXVhRmN2QTJ6Ny12WEQya296RTFpV1hWaXFEM0s2b0tzaGtlcw?oc=5) — 한국일보

## 방법론

각 신호를 -2.0~+2.0 범위로 점수화했습니다. 점수는 예측 모델의 투명성을 위한 휴리스틱이며, 백테스트 결과로 가중치를 보정할 수 있습니다.
