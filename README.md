# project
2026-2 기계학습실습 기말 프로젝트

# 온라인 쇼핑 고객의 구매 여부 예측

## 1. 프로젝트 소개
온라인 쇼핑몰 방문자의 행동 데이터를 활용하여
구매 여부를 예측하는 머신러닝 프로젝트이다.

여러 분류 모델의 성능을 비교하고, 클래스 불균형
처리 및 하이퍼파라미터 조정을 통해 모델의
성능을 개선하였다.

## 2. 파일 구성
- online_shopping (1).ipynb: 전체 코드 및 분석 결과
- online_shoppers_intention.csv: 원본 데이터셋
- README.md: 프로젝트 소개 및 실행 방법

## 3. 데이터셋
- Online Shoppers Purchasing Intention Dataset
- 데이터 개수: 12,330개
- 입력 변수: 17개
- 타깃 변수: Revenue (구매 여부)
- 문제 유형: 이진 분류

## 4. 실행 환경 및 라이브러리
- Google Colab
- Python 3
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- CatBoost

## 5. 실행 방법
1. 아래 Google Colab 링크를 클릭한다.
2. Google 계정에 로그인한다.
3. 런타임을 연결한다.
4. CatBoost가 설치되어 있지 않은 경우
   !pip install catboost 를 실행한다.
5. 상단 메뉴의 런타임 → 모두 실행을 선택한다.
6. 실행 결과 및 시각화 자료를 확인한다.

데이터는 GitHub의 CSV 파일을 URL로 직접
불러오므로 별도의 다운로드, 파일 업로드 및
폴더 경로 설정이 필요하지 않다.

[Google Colab에서 실행하기](https://colab.research.google.com/github/3k11/project/blob/main/online_shopping%20%281%29.ipynb)

## 6. 주요 분석 내용
- 탐색적 데이터 분석(EDA)
- 데이터 전처리 및 클래스 불균형 분석
- 머신러닝 모델 5종 성능 비교
- 클래스 가중치 및 하이퍼파라미터 조정
- PageValues 포함 및 제외 실험
- 특성 중요도 분석
- 최종 테스트 성능 평가 및 혼동행렬 분석

## 7. 최종 실험 결과

| 모델 | Accuracy | Precision | Recall | F1-score |
|---|---:|---:|---:|---:|
| Basic CatBoost | 0.903487 | 0.733766 | 0.591623 | 0.655072 |
| Optimized CatBoost | 0.889294 | 0.627635 | 0.701571 | 0.662546 |
| Without PageValues | 0.828873 | 0.424812 | 0.295812 | 0.348765 |

클래스 가중치 및 하이퍼파라미터 조정을 통해
구매 고객에 대한 Recall을 59.16%에서
70.16%로 향상시켰다.
