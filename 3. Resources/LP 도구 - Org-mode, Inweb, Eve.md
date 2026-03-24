---
tags:
  - LP도구
  - Emacs
  - Inweb
  - Eve
created: 2026-03-24
source: Claude 대화 (2026-03-17)
---

# LP 도구 - Org-mode, Inweb, Eve

## Emacs Org-mode - "부분 채택" 전략

- 한 개발자가 8,000줄 이상의 Emacs 설정을 Org 파일로 관리 (EmacsConf 2024)
- 회사 업무에서는 **개인 도구 / 초기 조사(investigation) 단계에서만** LP 사용
- 스프린트 종료 시 tangle해서 git commit
- **핵심 교훈: "부분 채택(partial adoption)" 전략이 현실적**

## Inweb - 30만 줄 규모의 실증 사례

- 2004년부터 Inform 프로그래밍 언어 프로젝트에서 30만 줄 코드베이스 관리
- 2025년에 새로운 개념과 CLI로 대규모 재구축
- LP가 대규모 프로젝트에서 **실제로 동작할 수 있다는 드문 실증 사례**

## Eve - 언어 수준에서 LP를 해결하려 한 시도 (실패)

- 코드 블록 순서가 완전히 자유로운(orderless) 언어를 설계
- 매크로 시스템 없이도 자연스럽게 literate programming이 가능
- 프로젝트 자체는 중단됐지만 **"기존 언어 위에 LP를 얹으려는 시도가 왜 마찰이 큰지"**를 가장 명확히 분석
- **핵심 교훈: 별도의 명세 계층을 두면 결국 코드와 동형(isomorphic)이 되거나 모호해짐**

## 연결

- [[문학적 프로그래밍 - Knuth의 원래 비전과 실패 원인]]
- [["충분히 상세한 명세는 코드다" 논제]]
