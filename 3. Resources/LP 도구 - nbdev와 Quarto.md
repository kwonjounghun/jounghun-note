---
tags:
  - LP도구
  - nbdev
  - Quarto
  - 프로덕션사례
created: 2026-03-24
source: Claude 대화 (2026-03-17)
---

# LP 도구 - nbdev와 Quarto

## nbdev (fast.ai) - 가장 성공적인 프로덕션 사례

Jupyter Notebook 위에서 코드, 테스트, 문서를 한 곳에 작성하고 Python 패키지, CI, PyPI/conda 배포까지 자동 생성하는 시스템.

- fast.ai 팀이 딥러닝 라이브러리(fastai), fastcore 등 다양한 소프트웨어를 이걸로 제작
- **생산성 300% 이상 향상** 보고
- Chris Lattner가 "프로그래밍 환경의 거대한 진보"라고 평가

### 트레이드오프
- Jupyter notebook이 JSON 파일이라 **git 충돌 해결이 어려움**
- 대규모 팀 협업에 불리
- **코드 작성자 = 문서 독자(개발자)일 때만 잘 작동** → 기획자가 독자에 포함되면 한계

## Quarto - 멀티언어 차세대 LP 플랫폼

R Markdown의 10년 경험 기반으로 멀티언어, 멀티엔진으로 재설계.

- Python, R, Julia, Observable JS 지원
- HTML, PDF, Word, ePub, Revealjs 등 다양한 출력
- **과학 컴퓨팅 / 재현 가능 연구(reproducible research)** 분야에서 사실상 표준

## 연결

- [[문학적 프로그래밍 - Knuth의 원래 비전과 실패 원인]]
- [[LP 도구 - Entangled의 양방향 동기화]]
- [[기획-개발 정보 비대칭 - 문서 독자가 다를 때의 문제]]
