## review referencing Book

### 1. 자료형과 문자열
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