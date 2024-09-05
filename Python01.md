## Day1

###  1. 파이썬 기초
* Python 뜻
> 비단뱀

* Python 특징
> C언어로 만들어짐 - 인터프리터 언어

> 프로그램이 메모리(CPU)에 올라간 후 실행됨 -> 속도가 느림.(단점)

> 타 언어들과 결합이 쉬움

* 자바와 파이썬
> 자바와 파이썬의 가장 큰 차이점
```
> 자바는 클래스가 1순위 
(클래스가 메모리에 올라가서 가져옴)

> 파이썬은 클래스가 있어도되고 없어도됨
함수가 1순위 -> Functional Projgramming (함수지향 프로그램)


> 메소드/함수 차이 : 클래스에 종속하고 있으면 메소드, 아니면 함수

```
> 변수명 규칙
```
자바는 Camel case
파이썬은 _사용 (Snake case)
```
> 주석
```
> 파이썬의 주석 
한줄 : #
여러 줄 주석(''', """) : ``` ~~ ``` or """ ~~ """
```

* 문자열
> 파이썬의 문자열 구분은 ''나 "" 똑같음 (둘 다 문자열)

> 메모리는 데이터(전역), 힙, 스택, 코드(HDD) 영역이 있음

> 메모리 누수 X : 자바와 파이썬 모두 가비지 컬렉터가 존재

* O.O.P
> Object Oriented Programming -> 객체 지향 프로그램

* 파이썬은 객체 지향 언어이면서 아님 -> 함수 지향
> 오버로드, 오버라이드 안됨

*  파이썬은 객체 지향 + 함수 지향 프로그램
> Dynamic Programming

* 파이썬은 중괄호, 세미콜론이 없음
> 들여쓰기를 잘 해야함.






### 2. 파이썬 프로그래밍 기초
예제 : [Hello World](https://github.com/Lseonm/24_HRD_Python/blob/main/Day01/HelloWorld.py)
[Ex01](https://github.com/Lseonm/24_HRD_Python/blob/main/Day01/Ex01.py)
[Ex02](https://github.com/Lseonm/24_HRD_Python/blob/main/day01/Ex02.py)
[Ex03](https://github.com/Lseonm/24_HRD_Python/blob/main/day01/Ex03.py)
* 파일 .venuv (Virtual)
> .은 리눅스에서 숨김이란 뜻임

* parameter, argument 차이
> print() : ( ) -> argument (arg)

> def print(자료형 이름) : ( ) -> parameter

* 변수 자료형 없어도 됨 -> 실행이 되고 자료형이 결정됨 (컴파일 할 때는 모름)
> ex) a = 1
```
처음에 자료형을 정할 수도 있음
ex) a : int = 1  ==> poscal notation (파스칼 노테이션)
```

* 키워드 (예약어) 확인
> import keyword -> print(keyword.kwlist)
```
async : 비동기 처리 (자바의 Thread 생각)
```

* 문자열에서 변수 가져다 쓰기
> f를 arg 안에 넣고 {}중괄호를 이용해서 변수를 사용할 수 있음
```
ex) age  = 40
print(f"나는 홍길동 이고 나이는 {age}")

* age는 40이라는 값을 가지는 것이 아니고 40의 주소를 참조하고 있는 것임
```


* 파일 실행
> 터미널에서 실행시킬 디렉터리로 이동 후 python 파일이름.py
```
ex) (.venv) PS D:\HRD_24\Python\PyWorkspace\pythonProject\Example> python Ex01.py
```

* Boxing
> 클래스화 된 거 (Wrapper)


* 변수 타입 확인
> type()
```
ex) a = 123
type(123)  ==> int
```


* 이항 연산자
```
> 몫의 소수점 절삭 연산자 : //

> 제곱 연산자 : **
```

* 문자열 추출
> 변수[ ]
```
ex) word = 'apple'

word[0] ==> 'a'

슬라이스 연산자 (:) => for 구문이 들어가 있음 ex) [0:3] => for(int i = 0; i < 3; i++)
word[ :3] (= [0:3) ==> 'app'

처음부터 끝까지
word[] ==> 'apple' 
```

* 문자열 연산자 오버로드
> '*'
```
ex) word = "Apple"

print(word * 5)  ==> AppleAppleAppleAppleApple
```

* 프로모션
```
ex) a = 10
b = 20.2
print(float(a)+b)
자동으로 프로모션되지만 이렇게 하는게 더 좋은 코딩 습관
```

* 문자열 길이 구하기
> len() 함수 (내장함수)
```
ex) message = "안녕하세요!"
str_len = len(message)
print(str_len)

6
```


* 입력 함수
> input() 함수
```
ex) name = input("너의 이름은? ")
print(f"이름 :{name}")
```

> 입력 함수는 아스키값으로 모두 문자열로 처리됨 -> int로 바꿔야 함
```
ex) number1 = input("첫 번째 값 입력 : ")
number2 = input("두 번째 값 입력 : ")

print(int(number1) + int(number2))
```


* print() 함수 사용법 4가지
```
> print() 함수 사용

> argument에 sep을 이용 (separate)
ex) hp1 = '010'
hp2 = '1234'
hp3 = '5678'
print(hp1,hp2,hp3,sep='-')

> 문자열 연결 연산자 +를 사용

> 문자열 포맷 함수 %를 사용 (%d, %s 등)
ex) a = 77
b = '자전거'
c = 3.3737737
d = 90
print('%d, %s, %.2f, %d%%, %6s, %5d' % (a, b, c, d ,b ,a))

77, 자전거, 3.37, 90%,    자전거,    77
```

* 연산자 종류
> ? (elvis 연산자)

> := (walrus 연산자)



### 3. 조건문
예제 : [Ex04](https://github.com/Lseonm/24_HRD_Python/blob/main/day01/Ex04.py)
[if 예제](https://github.com/Lseonm/24_HRD_Python/blob/main/day01/If_Ex.py)

* 파이썬엔 중괄호가 없음 (콜론 과 들여쓰기 사용)
```
사용법 if( ) : ==> 괄호는 써도되지만 안쓰는걸 권장함

ex) if x > 0 :
        print("양수")
    else : 
        print("음수")
```










***
### TIP
* 프로그래밍 할 때 주석 처리를 잘해야 함 (날짜, 내용 등)
```
버전 관리 (Version Management)
```
