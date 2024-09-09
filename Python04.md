## Day4

### 1. 함수
* 함수를 나타내는 키워드 (def)
```
현대언어(파이썬 등)는 클래스가 아니고 함수가 1순위임 (First Degree(citizen) 
```

* 순수함수 (Pure Function)
> 좋은 함수
```
> 정해진 값이 나오는 함수
ex) 3을 넣으면 3이 나와야 함.

> 원본값을 수정하면 안됨


> 종류 : 람다 함수 (lambda)
```

* 일반 함수
> 4가지 타입
```
입력 : 파라미터
반환 : return


> 소비형 함수 (consumer) --> void (입력은 있지만 반환타입이 없는 함수(None))

  형태 => def func(param_name: int) -> None : 
     (-> None, 매개변수의 타입은 써도되고 안써도되지만 쓰는 걸 권장)

  호출 => func(param_name=10)  --> (파라미터 이름(param_name=)은 써도되고 안써도됨)

소비형 함수는 반환타입이 없어서 변수에 대입이 안됨




> 생산형 함수 (supplier) --> 입력은 없고 반환이 있는 함수 

  형태 => def func() -> int: 
     (반환 타입(->int)은 써도되고 안써도되지만 쓰는걸 권장)

생산형 함수는 반환타입이 있어서 변수에 대입이 가능함




> 함수형 (functional) --> 입력(파라미터)도 있고 반환타입도 있는 함수

  형태 => def func(param_name: int) -> int:
     (파라미터의 타입, -> int 는 써도되고 안써도되지만 쓰는 걸 권장)

ex) def functional_func(param: int) -> int:
    result = param + 1000
    return result

result = functional_func(param=100)
print(result)


반환은 여러 개도 가능함 -> (Swapping에 편리함)
ex) def swapping_values(value1: int, value2: int) -> tuple:
    return(value2, value1)

result = swapping_values(1234, 4321)
print(result)





> 보여주기만 하는 함수 (show, display) --> 입력도 없고, 반환도 없는 함수
  show, display로 함수명을 만듬

ex) def show_func():
    print("잔액 : 2000원")
    print("계좌 : 2090-10-222")
    print("계좌 입금 불가능")
    print("계좌 출금 불가능")

호출 : show_func()




> 함수의 종류 : ex) print(), input(), range(), list(), append(), remove() 등
```












***
### TIP
