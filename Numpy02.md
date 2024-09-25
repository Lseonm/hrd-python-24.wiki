## bigdata, data analysis

### 1. 넘파이 함수

* 행렬 내의 값 가져오는 방식 2가지
```
ex) np_value = np.array([[1,2,3], [4,5,6], [7,8,9], [0,1,2]])

print(np_value[0][0]) # 방식1
>> 1

print(np_value[3,0]) # 방식2 (선호)
>> 0

```

* insert()
```
insert(배열, 인덱스, 넣을 값, axis=0) 
--> axis= 는 세로로 인덱스를 구분해 값을 넣음 (원래 값은 뒤로 밀려남 (삭제X))
(0은 인덱스를 세로로 구분, 1은 인덱스를 가로로 구분)

ex) b = np.array([[1,1], [2,2], [3,3]])
print(b)

>> [[1 1]
    [2 2]
    [3 3]]

print(np.insert(b, 1, 4, axis=0))

>> [[1 1]
    [4 4]
    [2 2]
    [3 3]]

ex) print(np.insert(b, 1, 4, axis=1))

>> [[1 4 1]
   [2 4 2]
   [3 4 3]]
```

* mean()

> 배열 내의 평균값 구하기

* max(), min()
> 배열 내 최댓값, 최솟값 구하기

* flip()
```
지정된 축방향으로 원소들 뒤집음

ex) c = np.array([[1,2,3],[4,5,6]])
np.flip(c, axis=1)

>> [[3,2,1],
    [6,5,4]]
```

* flatten()
```
값을 평탄하게 바꿔줌

ex) print(np_value.flatten())

>> [1 2 3 4 5 6 7 8 9 0 1 2]
```

* T()
> 행과 열의 순서 서로 교환 (전치 : transpose)
```
b = np.array([[1,1],[2,2],[3,3]])
b.T

>> [[1,2,3],
    [1,2,3]]
```

* sort()
> 정렬
```
ex) np_value1 = np.array([5,3,2,0,1,9])
np_value1.sort() --> 원본값 수정됨

print(np_value1)
>> [0 1 2 3 5 9]

* 역순 출력 *
print(np_value1[::-1])
>> [9 5 3 2 1 0]
```

* append()
> 값 추가
```
append(a,b) --> 차원은 앞의 a의 값에 맞춰짐

ex) a = np.array([1,2,3])
b = np.array([[4,5,6],[7,8,9]])

np.append(a,b)

>> [1,2,3,4,5,6,7,8,9] --> 앞의 a의 값인 1차원에 맞춰짐

* 2차원에 맞추는 법 *
a에 리스트([])를 하나 더 씌우고, axis로 맞춰줌
np.append([a],b, axis=0)

>> [[1 2 3]
    [4 5 6]
    [7 8 9]]
```












***
### TIP
* Numpy는 머신러닝 유로 툴인 MATLAB과 유사함.

* 10의 100제곱을 Goggle 이라고 함. (원래 구글의 이름은 고글이었음)
```
일화 : Goggle이었던 때 100억 정도의 투자금을 받았는데 수표 서명에 Google이라고 써서
이름이 Goggle로 바뀜
```