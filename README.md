# Jongbong Park — Scientific Translator

Molecular biology × AI. I build guideline-judgement agents and an in silico dry lab: systems that execute regulatory-guideline analysis in a judgeable form, and withhold judgement when the evidence is not enough.

이 콘텐츠는 생성형 AI의 보조로 제작되었습니다.

## What I build

- **Guideline-judgement agent** — a domain agent as an operable package: the operating code runs the analysis, a main AI operates it, computation stays where the data is. First pipeline: cardiac safety (CiPA) judgement — input QC, in silico simulation, grade withholding when a required input is missing.
- **Dry-lab kernel** — registered operation patterns (ODE integration, Hill fitting, qNet, alignment/rescue, scoring) on a shared base: registry and version gates, streaming I/O, precision policy, provenance ledger, egress enforcement.
- **AI-ready data form** — incoming documents converted once into a reusable standard input form, with entrance/exit gates and signed PASS tags that travel with the data.

## Operating principle

Raw data and computation stay local; only declared, aggregated transfers leave. "My data does not leave without my knowledge" — egress governance over location.

## Samples

- [CV](CV.md)
- [Architecture outline](samples/architecture-outline.md)
- [Evidence table — what each number proves](samples/evidence-table.md)
- [Gate flow sample](samples/gate-flow-sample.md)
- [AI-ready input form sample](samples/ai-ready-form-sample.csv)

Core implementation is not public. This repository shows structure, judgement boundaries, and measured results only.

---

# 박종봉 — 과학 번역가

분자생물학 × AI. 규제 가이드라인 분석을 판정 가능한 형태로 실행하고, 근거가 부족하면 판정을 보류하는 에이전트와 인실리코 드라이랩을 만듭니다.

- **가이드라인 판정 에이전트** — 운영 가능한 패키지 형태의 도메인 에이전트. 첫 파이프라인은 심장 안전성(CiPA) 판정: 입력 QC, 인실리코 시뮬레이션, 필수 입력이 없으면 등급 보류.
- **드라이랩 커널** — 등록된 연산 패턴(ODE 통합, Hill 적합, qNet, 정렬·rescue, 점수화)과 공통 기반(레지스트리·버전 게이트, 스트리밍 I/O, 정밀도 정책, provenance 원장, 반출 강제).
- **AI-ready 데이터 폼** — 들어오는 문서를 한 번 표준 입력 폼으로 변환하고, 입구·출구 게이트와 서명된 PASS 태그가 데이터와 함께 이동합니다.

원자료와 연산은 로컬에 머물고, 선언된 집계 전송만 나갑니다. 핵심 구현은 비공개이며, 이 저장소는 구조·판정 경계·실측 결과만 보여줍니다.
