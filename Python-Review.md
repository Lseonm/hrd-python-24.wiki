## review referencing Book

### 1. 자료형과 문자열
예제 : [Ex1](https://github.com/Lseonm/hrd-python-24/blob/main/Review/Ex1.py)

* len() 함수
> 문자열의 길이 확인

* 증감연산은 지원 안함
```
ex) i++ (X)  -> i+1 (이렇게 사용)
```

* format() 함수
> 숫자를 문자열로 변환
```
f"{}" 함수를 더 많이 사용함
```

* upper(), lower()
> 문자열을 대.소문자로 변환


* 공백 제거 함수
```
> strip() : 문자열 양 옆 공백 제거

> lstrip() : 문자열 왼쪽 공백 제거

> rstrip() : 문자열 오른쪽 공백 제거
(개행 문자(\n) 사용 시 사용)
```


### 2. 조건문
* if문 (elif, else)
```
홀수,짝수 판별 방식
*in* (파이썬스러운 코딩 방식)

ex) number = input("정수 입력 : ")
last_character = number[-1]

if last_character in "02458":
    print("짝수")
if last_character in "13579":
    print("홀수")



보통은 i % 2 ==0 으로 판별하지만 파이썬은 이렇게도 구현가능
```


* 예제
```
파이썬은 if 4.2 <= score < 4.5:  가능함

자바는 if (4.2<=score) && (score < 4.5) { }
```



* pass 키워드
> 전체 골격을 잡을 때 빈 칸으로 두면 오류가 남 -> pass 키워드 사용
```
ex) num = int(input("정수 입력 : "))
if num > 0:
    pass
else:
    print("음수")
```


* raise 키워드
```
자바에서의 throw랑 같은 의미임

> 오류 발생 시 오류 내용을 알려줌

ex) num = int(input("정수 입력 : "))
if num > 0:
    raise NameError
else:
    print("음수")
```


### 3-1. 리스트
* 리스트 추가
> append() 함수
```
append(objcet)

사용 시 리스트 마지막에 요소가 추가됨
```

> insert() 함수
```
insert(index, object)

사용 시 대체 되는 것이 아니고 한 칸씩 밀려남

ex) values = [1, 2, 3, 4, 5]
values.insert(0, 0)
print(values)

[0, 1, 2, 3, 4, 5]
```


### 3-2. 딕셔너리
* 딕셔너리 (dict)
> 키:값 으로 저장




### 4. 반복문

* range()함수
```
0~99 까지의 값이 들은 리스트 방식

> numbers = list(range(100))


(list comprehension)
> numbers = [_ for _ in range(100)]
(이 방식이 제일 빠름)


> number = []

for i in range(100):
    number.append(i)
```


* while문
> while을 활용한 리스트에서 값 빼기
```
# 네트워크에서 시스템으로 값이 들어옴 (0은 오류값)
list_values = [1,0,1,0,1,0,1,1,1,1]
error = 0

while error in list_values:
    list_values.remove(error)

print(list_values)

[1, 1, 1, 1, 1, 1, 1]
```


### 5. 기본 함수
* reversed() 함수
> iterator가 포함됨 (연속적이지 않고 순차적이라 방황하는거임 (_next_))
```
list_a = [1,2,3,4,5,6,7]
reversed_list_a = reversed(list_a)

print(reversed_list_a)

<list_reverseiterator object at 0x0000022508882710> <- 주소값이 나옴


* 역순 출력 *
for elemnet in reversed_list_a:
    print(elemnet, end="  ")

7  6  5  4  3  2  1 

> 내장 함수 revers() 사용 시 원본 값이 변경됨
list_a.reverse()
print(list_a)

[7, 6, 5, 4, 3, 2, 1]
```




### 6-1. 함수
예제 : [함수 예제](https://github.com/Lseonm/hrd-python-24/blob/main/Review/def_Ex.py)

* 4가지
```
소비형, 생산형, 함수형, show형(보여주기)
```

* 함수 생성
```
def 키워드 사용
```

* def 사용 이점
```
함수 포인터 (고차함수) 
함수를 변수로 사용할 수 있음 (변수로 함수 위치 이동)
```

* 콜백함수
```
ex) def function1() :
    print("function1")

def function2(func):
    return func()

function2(function1) # 아래랑 같은 의미

func = function1 # 위랑 같은 의미
function2(func)

>> function1
   function1
```

* 함수 전달 방식
```
ex) add(3,4)

> fast call : 3을 먼저 실행 (빠름)

> std-call : 매개변수의 4를 먼저 실행 (가변 매개변수 사용가능)
```


### 6-2. 가변 매개변수
예제 : [가변 파라미터 예제](https://github.com/Lseonm/hrd-python-24/blob/main/Review/Parameter_Ex.py)

* 디폴트 파라미터
> 파라미터 값을 미리 선언
```
def function(param1= 10, param2=20):
    return param1 + param2
```
* 가변 매개변수
```
* 키워드 : 매개변수의 끝에 와야함 (처음에 오면 안됨)
(단, 디폴트 파라미터를 사용하면 순서 상관없음)

def print_n_times(n, *args):
    for i in range(n):
        for arg in args:
            print(arg)
        print()

print_n_times(3, 1,2,3,4,5,6,7,8,9,10)

>> 1~10까지 하나씩 3번 반복
```

















***
### TIP
* OOP의 특징
```
문자열이라는 자료형이 추가됨
```

* 고급언어, 저급언어
```
> 저급 언어 - 어셈블리어, C언어

> 고급 언어 - JAVA, C# 등

C언어는 고급 언어였지만
JAVA, C#, 등 이 나오면서
C언어는 저급 언어로 분류되고
JAVA, C# 이 고급 언어로 분류됨
```