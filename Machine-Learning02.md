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

* 예시 코드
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
```



















***
### TIP
