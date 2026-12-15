# Day27 8교시 · 콩 입고 1,000건 종합문제

UCI Dry Bean의 실제 이미지 측정 자료를 사용하는 교육용 분할입니다. 실제 공장의 신규 입고 기록은 아닙니다.

- beans.csv: 정답 Class가 있는 12,543건. 이 자료 안에서 훈련/테스트를 나눕니다.
- beans_incoming.csv: 앞 파일과 기록 번호 및 측정값이 겹치지 않는 1,000건. Class는 제공하지 않습니다.
- 두 파일의 측정값은 기존 자료 그대로이며, sample_id는 원본의 행 번호입니다. 입력은 sample_id와 Class를 제외한 16개 측정값입니다.
- 원본 13,611건에서 측정값16개와 Class가 모두 같은 중복68건을 제거한 13,543건을 다시 나눴습니다. 품종 비율을 고려해 입고1,000건을 먼저 분리했습니다(random_state=20261215).
- 1~7교시의 기존 day27/beans.csv(13,508건)와 35건 입고 파일은 바꾸지 않았습니다. 8교시는 이 폴더의 두 파일로 새로 학습하며 앞 교시 모델을 재사용하지 않습니다.

품종7종: BARBUNYA, BOMBAY, CALI, DERMASON, HOROZ, SEKER, SIRA.
열 설명은 기존 ../README.md와 같습니다.

출처: https://archive.ics.uci.edu/dataset/602/dry+bean+dataset (Koklu & Ozkan, 2020), DOI 10.24432/C50S4B, CC BY 4.0. 수치 변경 없이 수업용 분할과 Class 비공개 처리를 했습니다.
