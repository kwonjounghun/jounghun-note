---
tags:
  - LLM
  - ILP
  - 논문
  - 코드생성
created: 2026-03-24
source: "Interoperable Literate Programming (arXiv, 2024.12)"
---

# LLM 시대의 LP 르네상스 - ILP

## 핵심 개념

ILP(Interoperable Literate Programming)는 Knuth의 LP 원칙을 활용해 **LLM 기반 코드 생성을 대규모 프로젝트에서 개선**하는 방법론.

## 구조

- 코드와 문서가 공존하는 **최소한의 코어 스키마** 정의
- 타입화된 코드 섹션, 디버깅 보조, LLM 힌트 같은 **선택적 레이어**를 점진적으로 추가
- Scheme을 기술 언어(description language)로 사용
- Python 프로젝트의 API 간 논리적 흐름을 **DAG로 표현**

## 검증 결과

RepoBench 벤치마크에서 ILP 문서를 제공했을 때 **코드 생성 품질이 유의미하게 향상**.

→ "garbage in, garbage out"은 맞지만, **잘 구조화된 LP 문서를 넣으면 결과도 괜찮다**.

## 실무 패턴과의 연결

LLM의 일시적 상태(ephemeral state)를 고려하면, LP 스타일로 배경/맥락/추론 과정을 문서화하면 모델이 과거 자신의 관점에 더 쉽게 진입할 수 있음.

→ CLAUDE.md나 SKILL.md로 컨텍스트를 전달하는 방식과 동일한 패턴.

## 연결

- [[LLM 시대의 LP 르네상스 - NL Outlines]]
- [[문학적 프로그래밍 - Knuth의 원래 비전과 실패 원인]]
- [[LLM을 해석 레이어로 활용하기]]
