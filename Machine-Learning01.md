## ML

### 1. 머신러닝 사전 학습

* 사용할 머신러닝 Tool
```
scikit-learn 배우고 -> 
(외부 라이브러리) Tensor flow (Google 제공)
```

* seaborn 라이브러리

예제 : [seaborn](https://github.com/Lseonm/hrd-python-24/blob/main/ML01/Ex1.py)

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
예제 : [sklearn Ex1](https://github.com/Lseonm/hrd-python-24/blob/main/ML01/sklearn_Ex.py)
[sklearn Ex2](https://github.com/Lseonm/hrd-python-24/blob/main/ML01/sklearn_Ex2.py)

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
     (특징) (특징)  (특징)   (정답)
번호 크기   색상     모양   과일이름
1    크다  빨강색             사과
2    작다  빨강색             체리
3    크다  녹색              바나나
4    작다  녹색               포도


--> 특성으로 예측해서 정답을 내는 예시

--> 값은 수치로 하는게 좋음 ex) 크기 : 크다(X) 20.4(O)

총 데이터(카디널리티) : 4개
특징 : 3개

정답 : 과일 이름
```


* 머신러닝에는 훈련 데이터와 테스트 데이터가 있어야 함
```
> 훈련 데이터로 학습 시킨 후, 테스트 데이터를 넣어서 비교 함 (테스트 데이터는 훈련 X)
(더 좋은 머신 러닝을 검증하기 위해)

> 일반적인 훈련 데이터와 테스트 데이터의 비율은 80:20 혹은 70:30
```



* 학습
> 맨 처음에는 W와 b를 임의의 값을 초기화하고 입력값으로 출력을 예측함



* 선형 회귀 (수치,숫자)
> 예시
```
부모의 키와 자녀의 키의 관계 조사
면적에 따른 주택의 가격
연령에 따른 실업률 예측
공부 시간과 학점 과의 관계 등
```


* 예측 예시
> scikit-learn 라이브러리 사용
```
# 객체 생성
regression = linear_model.LinearRegression() # 생성자 호출 (클래스 생성)

# Tensor 가 2인 형태로 바꿔 줘야 함. (Tensor = 2, ndim = 2)
X = [[174], [152], [138], [128], [186]]
y = [71, 55, 46, 38, 88] # 테스트 데이터는 그대로 둬도됨

regression.fit(X, y) # fit : 맞추다
y_hat = regression.predict(X) # y 예측하기

print(y_hat)

>> [74.69188821 56.64723926 45.16428085 36.96216769 84.53442399]



# 키를 통한 몸무게 예측
my_weight = regression.predict([[177]])
print(f"my weight : {my_weight}")

>> my weight : [77.15252215]
```


* 기울기 구하기
> coef_
```
print(f"기울기 : {regression.coef_}")
```

* 바이어스 구하기
> intercept_
```
print(f"바이어스 : {regression.intercept_}")
```



* 손실함수 (loss function)
> 직선과 데이터 사이의 간격을 제곱하여 합한 값
```
최솟값 : 미분 => 0
```


* 선형 회귀에서 경사하강법
```
기울기에 -가 붙음
```


* 학습 데이터
```
학습 데이터는 2차원 배열로 해야 함
```
```
데이터의 형태를 항상 확인해줘야 함
(shape)
```

* 당뇨 - bmi 예제

예제 : [당뇨 예제](https://github.com/Lseonm/hrd-python-24/blob/main/ML01/blood_sugar_Ex.py)

```
# bmi 의 모든 데이터 가져옴
bmi = diabetes_X[:, 2] # 2번째 인덱스의 모든 데이터
```


* fit()
> 학습 시켜주는 함수
```
from sklearn import linear_model

regression = linear_model.LinearRegression()
regression.fit(X_train, y_train)
```



* 분류 시켜주는 툴
> sklearn.model_selection import train_test_split
```
ex) from sklearn.model_selection import train_test_split # 분류 시켜주는 툴
(X_train, X_test, y_train, y_test) = train_test_split(diabetes_X_new, diabetes_y,
                                                      train_size=0.8, test_size=0.2, random_state=0) 
# 8:2, 7:3 비율, random_state는 시드
```














***
### TIP
