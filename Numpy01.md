## bigdata, data analysis

### 1. 빅데이터 기초
* 빅데이터 3V
```
> 양(Volume)

> 속도(Velocity)

> 종류(Variety)
```


### 2. 넘파이
예제 : [Ex1](https://github.com/Lseonm/hrd-python-24/blob/main/Numpy/Numpy_Ex.py)
[Ex2](https://github.com/Lseonm/hrd-python-24/blob/main/Numpy/Numpy_Ex2.py)

[Numpy 함수 예제](https://github.com/Lseonm/hrd-python-24/blob/main/Numpy/Arange_Ex.py)

* 머신러닝 툴
```
미분을 잘 빠르게 도와주는 도구
```

* import
```
import numpy as np

> 긴 이름은 as로 별칭으로 사용
```

* 넘파이, 리스트 차이
```
import numpy as np

list_a = [1,2,3,4,5]

np_array1 = np.array(list_a)

print(list_a)
print(np_array1) # 배열로 출력됨 ( ,가 없음)

>> [1, 2, 3, 4, 5]
   [1 2 3 4 5]
```

* shape
```
# print(list_a.shape) # 리스트에는 shape이 없음
print(np_array1.shape) # 텐서(,)가 1이고 5개가 있다는 의미 -> Vector
--> w1*1 + w2*2 + w3*3 + w4*4 + w5*5
```

* 차원
> 1차원
```
2 3 4  --> shape : (3,)

텐서 = 1
```

> 2차원 (행렬)
```
2 3 4
6 7 8   --> shape : (2(행), 3(열))

텐서 = 2
```

> 3차원
```
shape : (4, 3, 2)
(4,3) 2차원 배열이 2개 존재

텐서 = 3
```

* 속성들
```
ex) a = np.array([2,3,4])

print(a.shape) -> 객체 형상
print(a.ndim) -> 차원
print(a.dtype) -> 요소의 자료형 (np.array 선언 시 dtpye 옵션 설정 가능)
print(a.itemsize) -> 요소의 크기
print(a.size) -> 요소의 수
```


* 2차원 리스트
```
ex) b = np.array[[1,2,3],[4,5,6]]

print(b)
>> [[1, 2, 3]
    [4, 5, 6]]  
--> 특성 3개(행의 하나하나의 값), 데이터 2개(행의 수)

print(b.shape)
>> (2, 3)
```

* 다차원 배열의 사칙연산
> 사칙연산을 하려면 원래는 배열의 수가 맞아야함
```
a = np.array([10,20,30])
b = np.array([1,2,3])

a+b 
>> array([11,22,33])

a-b
>> array([9,18,27])
```

* 행열은 교환법칙이 성립안됨
```
AB = BA 같은 교환법칙이 성립안되지만

AI = IA 는 성립 가능함
```

* 다차원 배열 생성 함수
> 초기값을 모두 0으로
```
zeros((n,m))
```
> 초기값을 모두 1로
```
ones((n,m))
```
> 초기값을 모두 임의의 수(x)로 지정
```
full((n,m), x)
```

> 대각성 성분이 1이고 나머지 성분은 0인 단위행렬 생성 
```
같은 크기의 행렬이여야 함 ex) 1X1, 2X2, 3X3 ..
eye(n)

-> n X n 크기의 단위행렬 생성

ex) 대각선의 값이 10인 4X4 행렬 생성

ex = 10 * np.eye(4)
print(ex)
```

> arrange 함수
```
ex) np_arr = np.arange(0, 10)
print(np_arr)

>> [0 1 2 3 4 5 6 7 8 9]
```
> reshape 속성 (배열 수를 잘 알아야함)
```
np_arr1 = np_arr.reshape(5,2)
print(np_arr1)

>> [[0 1]
 [2 3]
 [4 5]
 [6 7]
 [8 9]]
```

> linspace() 함수
```
linspace(start, stop, num)

# 0~10.까지 수를 1000개로 균등하게 뽑아옴
np_arr2 = np.linspace(0, 10, 1000)
print(np_arr2)

>> [ 0.          0.01001001  0.02002002  0.03003003  0.04004004  0.05005005
  0.06006006  0.07007007  0.08008008  0.09009009  0.1001001   0.11011011
  0.12012012  0.13013013  0.14014014  0.15015015  0.16016016  0.17017017
  0.18018018  0.19019019  0.2002002   0.21021021  0.22022022  0.23023023
  0.24024024  0.25025025  0.26026026  0.27027027  0.28028028  0.29029029
  0.3003003   0.31031031  0.32032032  0.33033033  0.34034034  0.35035035
  0.36036036  0.37037037  0.38038038  0.39039039  0.4004004   0.41041041

   ... 10.    ]
```








### 3. 브로드캐스팅
예제 : [브로드캐스팅 예제](https://github.com/Lseonm/hrd-python-24/blob/main/Numpy/Broadcast_Ex.py)

> 스칼라를 차원에 맞게 벡터로 확장시켜줌

> 차원이 다른 배열의 사칙연산
```
ex) np_array2 = np.array([10,20,30])
result = np_array2 * 3
print(result)

>> [30 60 90]

ex) result2 = np_array2 + 10
print(result2)

>> [20 30 40]

np_array2는 1차원이고, 3은 0차원인데 연산이 가능함
```
```
b = np.array([[10,20,30], [40,50,60]])
c = np.array([2,3,4])

b+c
>> array([[12, 23, 34],
         [42, 53, 64]])

b*c
>> array([[20, 60, 120],
          [80, 150, 240]])
```


















***
### TIP
* data는 복수형임
```
data 복수

datum 단수
```