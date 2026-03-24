---
tags:
  - 설계패턴
  - 이슈분석
  - AI스킬
created: 2026-03-24
source: Claude 대화 (2026-03-19)
---

# 이슈 평가자 설계 - evaluable_items 패턴

## 핵심

분해자(decomposer)가 "이게 평가 대상이다"를 명시해서 넘겨주면, 평가자(evaluator)는 **유형을 몰라도 범용으로 동작**할 수 있다.

## 패턴

```
decomposer 출력 → { issue_tree, evaluable_items }
evaluator 입력  → { evaluable_items, eval_criteria }
```

- **버그**: evaluable_items = actionable_issue 단위 (예: "CI/CD 캐시 퍼지 정책 개선")
- **기획**: evaluable_items = axis 단위 (예: "데이터 범위 확정")

## 왜 이 방식인가

분해하면서 "이게 평가 대상이야"를 가장 잘 아는 건 **분해한 당사자**. evaluator한테 그 판단까지 시키면 책임이 분산되고, evaluator에 유형별 분기가 필요해진다.

이 패턴으로 evaluator는 순수하게 **evaluable_items + criteria → 점수** 함수가 된다.

## 연결

- [[이슈도와 해의 질 - 가치 판단 공식]]
- [[전략 주입 방식 - 파라미터 주입 vs 내부 분기]]
- [[유형별 출력 스키마 분리 - 통합보다 퀄리티]]
