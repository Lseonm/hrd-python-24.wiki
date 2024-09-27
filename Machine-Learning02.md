## ML

### 1. 머신러닝 복습
* X랑 y를 변수로 사용할 때
```
X는 대문자로
y는 소문자로
```


* 값이 큰 경우
> from sklearn.preprocessing import MinMaxScaler
```
MinMaxScaler 클래스를 사용해 값을 최댓값과 최솟값 사이에서 비율 형태로 나눠줌

--> 2차원에서 사용해야 함.

ex) scaler = MinMaxScaler() # MinMaxScaler 클래스 객체 생성
X = scaler.fit_transform(X_new)
y = scaler.fit_transform(y_new)
```

* 차원 변환
> 차원 늘리기 (np.newaxis)
```
X_new = X[:, np.newaxis] # -> 차원을 늘림 (tensor 2)

y_new = y[:, np.newaxis] # -> 차원을 늘림 (tensor 2)
```

> 차원 줄이기 (flatten())
```
# 다시 차원을 내림
X = X.flatten()
y = y.flatten()
```

* 예시 코드 (경사 하강법)
```
import numpy as np
import matplotlib.pyplot as plt

from sklearn.preprocessing import MinMaxScaler # 최댓값과 최솟값 사이에서 비율 형태로 나눠서 값 존재


# 값이 큼 => MinMaxScalar 사용 -> tensor가 2여야 함.
X = [174, 152, 138, 128, 186]
y = [71, 55, 46, 38, 88]

# X_new = X[:, np.newaxis] # -> 차원을 늘림 -> Numpy 형태로 변환해야함

# Numpy 형태로 변환해야 함
X = np.array(X)
y = np.array(y)

X_new = X[:, np.newaxis] # -> 차원을 늘림 (tensor 2)
y_new = y[:, np.newaxis] # -> 차원을 늘림 (tensor 2)

print(X_new)
print(y_new)


scaler = MinMaxScaler() # MinMaxScaler 클래스 객체 생성
X = scaler.fit_transform(X_new)
y = scaler.fit_transform(y_new)

print(X)
print(y)

# 다시 차원을 내림
X = X.flatten()
y = y.flatten()

print(X)
print(y)

# 초기화 0.0, 1.0
W = 1.0 # 기울기
b = 0.8 # 절편

lr = 0.01 # 학습률

epochs = 1000 # 반복 수
n = len(X) # 입력 데이터 개수

for _ in range(epochs):
    y_hat = W * X + b # 예측값
    error = y_hat - y # 오류 찾기 (y는 정답)

    dW = (2/n) * sum(X * error)
    db = (2/n) * sum(error)
    W = W - lr * dW # 기울기 수정
    b = b - lr *db # 절편 수정

    print(f"W : {W}, b : {b}")

    from sklearn.linear_model import LinearRegression

    regression = LinearRegression()
    regression.fit(X_new,y)
    print(f"W : {regression.coef_}, b : {regression.intercept_}")
```


* k-Nearest Neighbor (kNN) 알고리즘
> 모든 머신러닝 알고리즘 중 가장 간단하고 이해하기 쉬운 분류 알고리즘
```
개수(k) : 홀수로 하는게 좋음 (짝수 X)
--> K를 3으로 설정하면 원을 그려서 3개를 먼저 만나면 결과가 나옴.
(2개 분류중 3개가 모일 경우 더 많은쪽으로 예측됨)
```


* 정답
> 정답을 표현하는 영어
```
> label

> answer

> target
```


* 처음, 마지막 5개만 보기
> head()
```
처음 5개만 보여줌
```

> tail()
```
뒤에 5개만 보여줌
```


* 과잉 적합, 과소 적합
```
> Overfitting (과잉 적합) : 학습하는 데이터에서는 성능이 뛰어나지만 새로운 데이터에
대해서는 성능이 잘 나오지 않는 모델 생성
--> 그래프에서 굴곡이 엄청 심함.


> Underfitting (과소 적합) : 학습 데이터에서도 성능이 좋지 않은 경우 -> 더 나은 모델을 찾아야 함.
--> 그래프에서 굴곡이 없음. (직선 형태)
```



### 2. 신경망
* ANN, DNN 차이
```
> ANN : 1층  --> 퍼셉트론 (신경망)

> DNN : 2,3층 (2층 이상)
--> 역전파
```

* 퍼셉트론 한계점
```
XOR 연산이 안됨
```


* 다층 퍼셉트론
```
퍼셉트론에 층을 하나 더 넣어서
딥러닝을 구현시킴
```


* MLP
> Multi Layer Perceptron)
```
층 구성
> 뉴런

> Activation (활성화) 함수가 하나마다 있어야 함
```

> 입력과 출력의 개수는 잘 지켜줘야 함

 

> 일반적으로 많이 사용되는 활성화 함수
```
> Sigmoid

> TanH

> ReLU
```





### 3. tensorflow
```
import tensorflow as tf
```















***
### TIP
