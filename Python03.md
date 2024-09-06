## Day3

###  1. 리스트 복습
리스트 예제 : [Ex2](https://github.com/Lseonm/24_HRD_Python/blob/main/Day03/List_Ex2.py)
[Ex3](https://github.com/Lseonm/24_HRD_Python/blob/main/Day03/List_Ex3.py)
[Ex4](https://github.com/Lseonm/24_HRD_Python/blob/main/Day03/List_Ex4.py)
[Ex5](https://github.com/Lseonm/24_HRD_Python/blob/main/Day03/List_Ex5.py)


* 빈 리스트 생성 방법 2가지
```
> score = []

> score:list = list()

데이터 추가 : append()함수 사용
score.append()
```

* 리스트에 들어 있는 값은 실제 값이 아닌 위치 주소임 (포인터 개념)

* 반환 타입
```
ex) V = [[1,2,3], [4,5,6], [7,8,9]]

values1 = V[0] # scalar 타입 (리스트 타입으로 반환)

value1 = V[0][0] # get (read) 값을 가져옴 (정수형태로 값만 반환)

V[0] = 7 # set (write) => 대체 시킴
```

* 리스트 요소 삭제
> 객체명.remove(삭제할 요소)
```
ex) numbers = [1,2,3,4,5]

numbers.remove(3)

* 3이 여러 개 있어도 앞에서 발견된 3만 삭제됨 *
```

* 다차원 리스트 (C의 다차원 배열과 비슷)

다차원 리스트 예제 : [Ex1](https://github.com/Lseonm/24_HRD_Python/blob/main/Day03/Multi_List_Ex.py)
[Ex2](https://github.com/Lseonm/24_HRD_Python/blob/main/Day03/Multi_List_Ex2.py)



### 2. 튜플 (tuple)
예제 : [tuple 예제](https://github.com/Lseonm/24_HRD_Python/blob/main/Day03/Tuple_Ex.py)

* 소괄호 () 사용

* 리스트와 달리 요소들의 수정과 추가가 불가 (원본 수정 X -> 안전)

* 괄호 () 없는 튜플
```
파이썬에서는
ex) x, y, z = 10, 20, 30 이런식으로 값이 대입이 됨

(이런 경우를 내포적 이라고 함)
```

* 튜플에 하나의 값만 넣으려면 ,를 넣어줘야 함
```
ex) element1 = (1,)

--> (1) 이렇게 할 경우 int 형이 됨
```


### 3. 딕셔너리 (dict)
예제 : [dict 예제](https://github.com/Lseonm/24_HRD_Python/blob/main/Day03/dict_Ex.py)

* 키:값 구조
```
* 키는 절대 중복이 되면 안됨 *
* 키는 웬만하면 String형으로 써야 함 *
```
> ex) score = {'kor' : 90, 'eng' : 89}

* 중괄호 {키 : 값} 로 표시

* 딕셔너리는 searching이 빠름 (속도 빠름)

* 삭제
> del 사용
```
삭제할 키를 [] 안에 넣음
ex) del scores['science']
```

* 키값이 없는 값을 set (대체) 할 때는 자동으로 추가가 됨
```
scores = {'kor' : 90, 'eng' : 89 }

socres['music'] = 100

print(scores)
-> {'kor': 90, 'eng' : 89, 'music' : 100}
```









***
### TIP
* 프로그램에서 70~80%는 조건문,반복문임

* 변수명 작성 시 리스트나 배열 같이 어떠한 집합의 경우 복수형으로 작성
```
ex) numbers, members 등
```

* 원본을 수정하는 프로그램은 안좋은 프로그램임 (특정 프로그램 제외)
> 원본 수정 -> side effect

* Magic Code (매직 코드)
> 값이 변하면 코드를 바꿔줘야하는 코드 (좋지 않음)