# 문제로 시작하는 대수 (Problem-First College Algebra for Sonography)

오스틴에서 초음파사(Diagnostic Medical Sonographer)를 준비하는 사람을 위한 대수(College Algebra) 교재입니다.
각 단원은 공식이나 풀이법이 아니라 **문제(초음파 검사실이나 지원 준비에서 만날 만한 상황)** 로 시작합니다.

> 드라이버 사용법부터 외우게 하지 말고 "엔진을 분해해 보라"는 문제를 먼저 주면,
> 문제를 풀기 위해 필요한 도구를 스스로 찾아 배우게 된다.

## 단원 구성 흐름
1. 문제 (상황 + 미션)
2. 이 문제를 풀려면 무엇이 필요할지 먼저 적어 보기 → 필요한 도구 확인
3. 질문 → 힌트 → 개념 펼치기 (단계별)
4. 처음 문제로 돌아가 풀이와 비교
5. 확인 문제 (객관식, 즉시 해설) · 용어표 · (확인 필요) 메모

## 범위
ACC Sonography(Traditional) 선수 과목 **MATH 1314 College Algebra** (Core Curriculum의 다른 수학 과목도 인정)의
과목 설명과 학습 목표를 17개 단원으로 구성했습니다.

| # | 단원 | 문제 |
|---|---|---|
| 1 | 수, 지수, 단위 환산 | 5 ft 7 in, 176 lb를 cm, kg로 |
| 2 | 함수란 무엇인가 | 시간을 넣으면 깊이가 나오는 기계 |
| 3 | 그래프와 평균 변화율 | 대동맥 지름이 해마다 얼마나 커지나 |
| 4 | 일차함수와 직선 모델 | 젤 워머는 °F, 매뉴얼은 °C |
| 5 | 일차방정식·부등식과 절댓값 | 선수 과목 GPA 2.7을 넘기려면 |
| 6 | 이차함수와 꼭짓점 | 혈관 한가운데의 최고 속도 |
| 7 | 이차방정식과 복소수 | 1.0 m/s인 곳은 왜 없나 |
| 8 | 이차부등식과 그래프 변환 | 기준선 내리기, 파형 뒤집기 |
| 9 | 다항함수와 실근 찾기 | 부피 15.69 mL인 낭종 모형의 크기 |
| 10 | 유리함수와 점근선 | 깊이를 늘리자 끊기는 화면 |
| 11 | 근호, 유리지수, 변동 | BSA 1.8 m²이면 체중은 |
| 12 | 함수의 합성과 역함수 | 깊이 → 시간, °F → K |
| 13 | 지수함수와 감쇠 | 1.2 cm마다 세기가 절반 |
| 14 | 로그와 데시벨 | −60 dB은 몇 분의 1인가 |
| 15 | 지수·로그 방정식과 모델 | 이 프로브로 몇 cm까지 보이나 |
| 16 | 연립일차방정식 | 지방층과 근육층의 두께 |
| 17 | 행렬과 3변수 연립방정식 | 오늘 검사 일정 거꾸로 맞추기 |

## 사용
빌드가 필요 없는 정적 사이트입니다. `index.html`을 열거나 GitHub Pages(main, root)로 호스팅하면 됩니다.
진도와 메모는 브라우저 localStorage에 저장됩니다.

본문의 계산값은 `python3 tools/check.py`로 다시 계산해 볼 수 있습니다 (numpy 필요).

## 출처
- ACC Sonography Traditional Program: https://sites.austincc.edu/health/sono/apply/traditional/
- ACC MATH 1314 syllabus (Fall 2024, one section): https://lighthouse.apps.austincc.edu/faculty/syllabus?id=526268
- ACC MATH 1314 syllabus (Spring 2026, one section): https://lighthouse.apps.austincc.edu/faculty/syllabus?id=548969
- 자매 교재: https://github.com/jeonck/sono-anatomy1-problem-first , https://github.com/jeonck/sono-anatomy2-problem-first , https://github.com/jeonck/sono-physics-problem-first , https://github.com/jeonck/sono-medterm-problem-first

개인 학습용 교재이며 초음파 장비 사용법이나 의학적 지침이 아닙니다. 문제 속 환자·검사 자료는 계산 연습용 값입니다.
값이 교재·기관마다 다르거나 원문으로 확인하지 못한 내용에는 **(확인 필요)** 를 붙였습니다.
