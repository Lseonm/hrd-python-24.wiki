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
군집 (클래스)

- 클러스트링
```

> 강화 학습


* 회귀
> 주어진 입력-출력 쌍을 학습한 후 새로운 입력값이 들어왔을 때, 합리적인 출력값을 예측

> 회귀는 입력(x)과 출력(y)이 주어질 때, 입력에서 출력으로의 매핑 함수를 학습하는 것

> 학습 과정에서 overfitting이 되면, 미래 예측이 어려움 (잘못된 학습)


* 분류 예시
```
     (특성) (특성)  (특성)   (정답)
번호 크기   색상     모양   과일이름
1    크다  빨강색             사과
2    작다  빨강색             체리
3    크다  녹색              바나나
4    작다  녹색               포도


--> 특성으로 예측해서 정답을 내는 예시

총 데이터(카디널리티) : 4개
특성 : 3개

정답 : 과일 이름
```









***
### TIP
