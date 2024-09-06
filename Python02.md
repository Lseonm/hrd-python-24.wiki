## Day2

###  1. 조건문 복습
예제 : 
[if 복습](https://github.com/Lseonm/24_HRD_Python/blob/main/Day02/If_Review.py)

[간단한 계산기](https://github.com/Lseonm/24_HRD_Python/blob/main/Day02/Caculator_Ex.py)

* 조건문
> if문 (switch 없음)

* 반복문
> for, while (do~while 없음)

* with문

* 증감 연산 ex) ++i, i++ 등 안됨



### 2. 연산자
* 논리 연산자
```
파이썬은 키워드로 쓸 수가 있어서 키워드로 써주는 것이 좋음
> and (논리 : && / 비트 : &)
> or (논리 : || / 비트 : |)
> not (논리 : ! / 비트 : ~ (반전))
```


* 파이썬의 else if 
```
파이썬에선 else if가 없고 elif로 사용함
```


### 3. 반복문 for
예제 : 
[for문](https://github.com/Lseonm/24_HRD_Python/blob/main/Day02/forEx.py)
* 형태 => for ~ in :
```
ex) for x in range(5):
    print(f"{x} : 안녕하세요!")
0 : 안녕하세요!
1 : 안녕하세요!
2 : 안녕하세요!
3 : 안녕하세요!
4 : 안녕하세요!


for _ in range(3):  # 이렇게도 가능
    print("안녕하세요!")
안녕하세요!
안녕하세요!
안녕하세요!


for x in "안녕하세요": # 이렇게도 가능
    print(f"{x} : 안녕하세요.")
안 : 안녕하세요.
녕 : 안녕하세요.
하 : 안녕하세요.
세 : 안녕하세요.
요 : 안녕하세요.


for x in ['안', "녕하", '세', 0]:
    print(f"{x} : 안녕하세요")
안 : 안녕하세요
녕하 : 안녕하세요
세 : 안녕하세요
0 : 안녕하세요
```

* for 문에서 개행 없이 연속적으로 출력하기
> end =' ' 사용
```
ex) for i in range(10):
        print(i, end=' ')
```

* range 함수
> 범위 지정 (-도 가능)
```
> 1부터 10까지 2칸씩 띄어서 출력
ex) for i in range(1, 10, 2):
    print(i, end=' ')
1 3 5 7 9

> 20부터 0까지 -2칸씩 띄어서 출력
for i in range(20, 0, -2):
20 18 16 14 12 10 8 6 4 2
    print(i, end = ' ')
```



### 4. 반복문 while
예제 : [while문](https://github.com/Lseonm/24_HRD_Python/blob/main/Day02/While_Ex.py)

* 형태
```
변수 값 초기화

while 조건문:
     문장1 
     문장2 
     ...
```

* break문
> 루프 빠져 나오기



### 5. 리스트 (List)
예제 : [List 예제](https://github.com/Lseonm/24_HRD_Python/blob/main/Day02/List_Ex.py)

* 파이썬에는 배열이 없음 (넘파이(numpy)로 사용 가능)

* 리스트 형태 대괄호로 구현 [ , , ,]
```
리스트명 = [데이터, 데이터, ...]
```
* 형식이 없음 (아무 데이터 타입 가능)

* 리스트 읽어오기
```
ex) color = ['red', 'green', "blue", "black", "white"]

print(color[1])
green

print(color[4])
white

print(color[1:4])
['green', 'blue', 'black']
```







***
### TIP
* No Python interpreter 오류
```
프로젝트 Interpreter -> 시스템 Interpreter -> OK
```

* lazy 속성
> ex) lazyint a = 0; ==> 바로 메모리에 올라가는 것이 아니고 a가 호출 될 때 메모리에 올라감

* 개행 없이 한 줄로 표시하기
> end =' ' 사용

* 코드 작성 문장이 길 때
> 개행하기 전 라인 마지막에 \를 붙여줌.