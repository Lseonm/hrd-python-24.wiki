## bigdata, data analysis

### 1. 넘파이 함수
예제 : [axis](https://github.com/Lseonm/hrd-python-24/blob/main/Numpy02/axis_Ex.py)

[sort, append](https://github.com/Lseonm/hrd-python-24/blob/main/Numpy02/numpy_Ex1.py)

[reshape](https://github.com/Lseonm/hrd-python-24/blob/main/Numpy02/reshape_Ex.py)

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








### 2. 행렬의 곱
* @(엣) 이나 matmul() 사용해야 함.
```
> np.matmul(a,b)

> a@b
```
```
행렬의 곱은 항상 2X(2) (2)X2 와 같이 ()안의 값이 같아야 함.
(가로2, 세로2 곱을 더함) -> 곱.합
ex)   a        b
    [1,2,     [5,6,
     3,4]     7,8]

--> 1X5 + 2X7 = 19
    1X6 + 2X8 = 22

    3X5 + 4X7 = 33
    3X6 + 4X8 = 50

>> [19, 22,
    33, 50]
```









### 3. 넘파이 함수2
예제 : [randn](https://github.com/Lseonm/hrd-python-24/blob/main/Numpy02/randn_Ex.py)

* reshape()
> 중요함. (많이 사용됨)
```
값의 개수는 변하지 않고 형태를 바꿔줌
ex) 4X4의 경우 reshape 으로 1X16, 16X1, 8X2, 2X8로 바꿀 수 있음

ex) np_value1 = np.array([1,2,3,4,5,6,7,8])

# 4X2로 형태 변환
np_value2 = np_value1.reshape(4,2)
--> 뒤에 -1을 넣어도 자동으로 바꿔줌. (reshape(4,-1)

print(np_value2)

```

* random 모듈
> 난수생성 1 (randn() 함수)
```
평균값이 175, 표준편차가 10인 데이터 10개 생성
ex) np_value1 = np.random.randn(10) *10 +175
print(np_value1)

>> [177.34123924 172.18040163 172.89839766 190.21220759 163.93804018
 185.02745895 173.47164625 192.48343506 165.07018468 161.41389244]

* 값이 클 경우 *
round() 함수 사용
```

* astype(자료형)
> 랜덤값을 자료형으로 형변환
```
ex) print(np_value1.astype(int))

>> [176 168 147 183 173 184 189 182 163 149]
```

> 난수 생성2 (nomal() 함수)
```
ex) np.random.seed(2024) # 시드 값 생성 (보통 컴퓨터 시간으로 설정)

np_value2 = np.random.normal(165, 10, (10,10))
print(np_value2)

>> 평균값이 165, 표준편차가 10인 10X10 행렬 생성
```

* 선형방정식
> linalg 모듈의 solve() 함수 사용
```
ex) a = np.array([[1,2], [1, -3]])
b = np.array([6, 1])

s = np.linalg.solve(a,b)
print(s)

>> [4. 1.]

* 역행렬 구하기 *
inv() 함수 사용 -> inv(a)

>> [[ 0.6  0.4]
    [ 0.2 -0.2]]
```








### 4. 데이터 시각화 (matplotlib)
예제 : [matplot](https://github.com/Lseonm/hrd-python-24/blob/main/Numpy02/matplot_Ex.py)

[matplot2](https://github.com/Lseonm/hrd-python-24/blob/main/Numpy02/matplot_Ex2.py)

* 파이썬에서 가장 널리 사용되는 도구
> 막대 그래프, 선 그래프, 산점도

* import
```
import matplotlib.pyplot as plt
```

* 사용법
> plot() --> 그래프 그리는 함수

> show() --> 보여주는 함수 (코랩이나, 주피터 환경에서는 없어도됨)
```
ex) y = [1,2,3,4,5]

plt.plot(y) --> X값은 자동으로 설정됨.

plt.show()
```

> xlabel(), ylabel()
```
X,Y에 대한 이름 설정
```


* 2x, (1/3)x2 + 5, -x2 - 5의 세 함수 그리기 예제
```
X = np.arange(-20,20)

y1 = 2 * X
y2 = (1/3) * (X ** 2) + 5
y3 = -(X**2) - 5

plt.plot(X,y1, 'g--') --> 초록색 점선
plt.plot(X,y2, 'b^') --> 파란색 뾰족한 삼각형 선
plt.plot(X,y3, 'r*') --> 빨간색 별 선

plt.axis([-30,30,-30,30]) --> X,Y축 비율을 자름

plt.show()


--> 그래프를 보면 직선이 두 개의 클래스를 분류한거임.
```


* linspace()
> 그래프를 좀 더 정밀하게 그려줌
```
ex) X = np.linspace(0, 2*np.pi, 1_000)
y1 = np.sin(X)
y2 = np.cos(X)
y3 = np.tan(X)

plt.title('Sin-Cos-Tan')
plt.plot(X,y1,'b',label = 'Sin') --> 선 이름 설정
plt.plot(X,y2,'r',label = 'Cos') --> 선 이름 설정
plt.plot(X,y3,'c',label = 'Tan') --> 선 이름 설정

plt.legend() --> 설정한 label대로 그래프 설명

plt.axis([0,2*np.pi, -2, 2])

plt.show()
```


* savefig("파일 이름")
> 그래프를 파일로 저장시켜줌
```
ex) plt.savefig("Sin-Cos-Tan.png")
```

* sublpots()
> 여러 종류 그래프 한 화면에 그리기
```
ex) (Fig, Ax) = plt.subplots(nrows=2, ncols=2)
plt.show()

--> 총 4개의 그래프가 나옴
```

* scatter()
> 분포도 등 나타낼 때 선점도
```
ex) (Fig, Ax) = plt.subplots(nrows=2, ncols=2)

x = np.random.randn(100)
y = np.random.randn(100)

Ax[0, 0].scatter(x,y) # 첫 번째 그래프에 그리기 (안쓰면 맨 뒤에 그려짐)

plt.show()
```

* bar()
> 막대그래프
```
ex) x = np.arange(10) # x축을 0 ~ 9
y = np.random.uniform(0, 10, 10)
Ax[0,1].bar(x, y) # 막대 그래프
```

* imshow()
> 이미지를 그림
```
ex) y = np.eye(100)
Ax[1,1].imshow(y)
```




### 5. 판다스 (pandas) 패키지
예제 : [pandas1](https://github.com/Lseonm/hrd-python-24/blob/main/Numpy02/Pandas_Ex.py)

[pandas2](https://github.com/Lseonm/hrd-python-24/blob/main/Numpy02/Pandas_Ex2.py)

* 기능 2가지
```
> 시리즈

> 데이터프레임
```

* import
```
import pandas as pd
```


* Series
```
같은 자료형의 데이터를 저장하는 인덱싱된 1차원 배열로

시리즈 데이터를 만드는 것은 Series 클래스를 사용함.
```

* isna() 함수
> 시리즈 데이터값 중 비어있는 곳 확인
```
ex) se = pd.Series([1, 2, None, 4])

print(se.isna()) 
# 빈 값이 들어있는지 확인 (값이 비어있으면 True 반환)

>> 0    False
   1    False
   2     True
   3    False
   dtype: bool


Series(index=['a','b','c','d') 매개변수에 index를 줘서 인덱스를 영어로도 구분 가능

```


* DataFrame()
```
데이터프레임 생성은 데이터들의 Column(세로)의 수에 맞게 설정해야함
```
```
ex) # 데이터 수집
month_se = pd.Series(['1월', '2월', '3월', '4월'])
income_se = pd.Series([9500, 6200, 6050, 7000])
expenses_se = pd.Series([5040, 2350, 2300, 4800])

# 데이터프레임 생성
df = pd.DataFrame({"월":month_se, "수입":income_se, "지출":expenses_se})
print(df)

>>     월    수입    지출
   0  1월  9500  5040
   1  2월  6200  2350
   2  3월  6050  2300
   3  4월  7000  4800
```

* iloc[인덱스]
> 데이터프레임에서 [인덱스] 위치의 값을 찾아줌 

* head()
```
앞에서부터 5개의 인덱스만 읽어옴
```


* to_list()
```
데이터프레임의 columns를 리스트 형태로 변환
```


* name
> columns 추가
```
ex) df['Total'] = df.columns.name
```

* sum()
> 총합
```
df["Total"] = df.sum(axis=1) 
--> 가로의 값(axis=1)을 모두 더한 값을 담을 column 추가
```

* mean()
> 평균 구하는 함수
```
df["Mean"] = df.mean(axis=1)
--> 가로의 값들(axis=1)의 평균을 담을 column 추가
```














***
### TIP
* Numpy는 머신러닝 유로 툴인 MATLAB과 유사함.

* 선형(Linear), 비선형(None Linear)
```
선형과 비선형중 선형으로 구현하는게 더 좋음 (비선형은 어려움)

가장 이상적인 선형 : LTI
```

* 10의 100제곱을 Goggle 이라고 함. (원래 구글의 이름은 고글이었음)
```
일화 : Goggle이었던 때 100억 정도의 투자금을 받았는데 수표 서명에 Google이라고 써서
이름이 Goggle로 바뀜
```