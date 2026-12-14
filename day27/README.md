# 실습 데이터 안내

`fish.csv`는 교재 저자 01-3 노트북의 도미 35마리·빙어 14마리 값을 같은 순서로 옮긴 파일이다. length는 cm, weight는 g, target은 도미 1·빙어 0이다. sample_id는 원자료의 기록 번호다.

`beans.csv`는 UCI Dry Bean의 실제 사진 측정값을 준비한 13,508건이다. 원본 13,611건에서 측정값 16개와 품종이 모두 같은 중복 행 68건을 한 건씩만 남기고, 종합문제에 쓸 35건을 따로 떼었다. 결측값은 없고 수치는 바꾸지 않았다. 원본의 두 열 이름만 AspectRatio, Roundness로 정리했다.

`beans_incoming.csv`는 앞 파일과 겹치지 않는 35건이다. 수업에서 새 입고 자료 역할로 사용하며 Class 열은 제공하지 않는다. 실제 공장에 지금 입고된 기록이라는 뜻은 아니다.

콩 입력은 아래 측정값 16개이고, 정답은 Class다. sample_id는 기록을 다시 찾기 위한 번호이며 입력 특성이 아니다. 품종 이름은 BARBUNYA, BOMBAY, CALI, DERMASON, HOROZ, SEKER, SIRA다. 사이킷런 분류기는 이런 문자열 정답도 사용할 수 있다.

| 열 | 뜻 |
|---|---|
| `sample_id` | 원자료의 기록 번호. 측정값이 아니므로 모델 입력에서 제외한다. |
| `Area` | 콩 영역의 픽셀 수. 사진에서 콩이 차지한 면적이다. |
| `Perimeter` | 콩 테두리의 길이. |
| `MajorAxisLength` | 콩의 긴 축 길이. |
| `MinorAxisLength` | 긴 축에 수직인 짧은 축 길이. |
| `AspectRatio` | 긴 축 길이를 짧은 축 길이로 나눈 비율. |
| `Eccentricity` | 콩과 비슷한 타원이 얼마나 길쭉한지 나타내는 값. |
| `ConvexArea` | 콩을 감싸는 볼록한 영역의 픽셀 수. |
| `EquivDiameter` | 콩과 면적이 같은 원의 지름. |
| `Extent` | 바깥 사각형 면적 중 콩 영역이 차지하는 비율. |
| `Solidity` | 볼록한 영역 면적 중 콩 영역이 차지하는 비율. |
| `Roundness` | 둘레와 면적으로 계산한 둥근 정도. |
| `Compactness` | 같은 면적의 원 지름을 긴 축 길이로 나눈 값. |
| `ShapeFactor1` | 연구자가 정의한 형상 지표 1. 제공된 측정값을 사용한다. |
| `ShapeFactor2` | 연구자가 정의한 형상 지표 2. 제공된 측정값을 사용한다. |
| `ShapeFactor3` | 연구자가 정의한 형상 지표 3. 제공된 측정값을 사용한다. |
| `ShapeFactor4` | 연구자가 정의한 형상 지표 4. 제공된 측정값을 사용한다. |
| `Class` | 확인된 콩 품종. 맞혀야 할 정답이므로 모델 입력에서 제외한다. |

픽셀은 사진을 구성하는 작은 점이다. Area처럼 픽셀 수를 세는 값, 축의 길이, 0~1 부근의 비율이 함께 있으므로 열마다 숫자의 크기가 다르다. 16개 특성의 세부 계산 공식을 외우는 것이 이번 과제의 목표는 아니다.

출처: [UCI Dry Bean](https://archive.ics.uci.edu/dataset/602/dry+bean+dataset), Koklu & Ozkan (2020), DOI 10.24432/C50S4B, CC BY 4.0. 이미지에서 이미 추출된 수치 자료를 사용한다. 교재 데이터: [저자 노트북](https://github.com/rickiepark/hg-mldl2/blob/main/01-3.ipynb).
