## ML

### 1. 머신러닝 사전 학습

* 사용할 머신러닝 Tool
```
scikit-learn 배우고 -> 
(외부 라이브러리) Tensor flow (Google 제공)
```

* seaborn 라이브러리
```
import seaborn as sns
```

* load_dataset("데이터 이름")
> 데이터 셋 (집합) 불러오기
```
titanic = sns.load_dataset("titanic")

seaborn 라이브러리에서 titanic 데이터 셋을 titanic 변수에 저장
```


* fillna()
> column에서 값이 비어있는 곳에 값을 채우는 함수
```
ex) titanic["age"] = round(titanic['age'].fillna(titanic['age'].median()))

--> age의 빈 곳을 age행의 중간값으로 삽입, age를 반올림 함수를 사용해 int형으로 변환
```

* value_count()
> column의 값 별로 카운트 해줌
```
ex) titanic['embarked'].value_counts()

--> embarked의 값 별로 카운트

>> embarked
S    644
C    168
Q     77



titanic['embarked'] = titanic['embarked'].fillna('S')

--> embarked의 비어있는 값을 'S'로 대체함
```








### 2. 데이터 분석
* 데이터 종류
```
> Tabular : ex) 엑셀 형태

> Image : -Still Image, -Video

> Sequential (시계열) : -Time-Series, -Sound
tensor가 보통 3임.
```

* 데이터 분석 순서
```
Data Processing (설명까지) -> Exploratory Data Analysis -> Feature Engineering -> Machine Learning
```


* 인공지능, 머신 러닝, 딥러닝
```
(포괄적) 인공 지능 -> 머신 러닝 -> 딥러닝 순으로 심화
```




### 3. 머신러닝
* 순서
```
학습 데이터 모으기 (크롤링) -> 학습 데이터 정제 -> 모델 학습하기 -> 평가 -> 예측
```



* 종류
> 지도 학습 (많이 사용)
```
정답 표를 보고 예측해 나아가는 방식 (ex) 딥러닝)

- 회귀

- 판단트리

- 랜덤 포리스트

-분류
```

> 비지도 학습
```
- 클러스트링
```


> 강화 학습











***
### TIP
