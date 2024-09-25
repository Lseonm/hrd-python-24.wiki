## bigdata, data analysis

### 1. 넘파이 함수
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




















***
### TIP
* Numpy는 머신러닝 유로 툴인 MATLAB과 유사함.

* 10의 100제곱을 Goggle 이라고 함. (원래 구글의 이름은 고글이었음)
```
일화 : Goggle이었던 때 100억 정도의 투자금을 받았는데 수표 서명에 Google이라고 써서
이름이 Goggle로 바뀜
```