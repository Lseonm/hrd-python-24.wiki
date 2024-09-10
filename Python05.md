## Day5

### 1. global 키워드
* 지역 변수에서 사용한 변수의 원본 값을 수정하려면 global 키워드로 변수를 선언해야함
```
ex) value_1: int = 10
value_2: int = 20

def swapping() -> None:
    global value_1
    global value_2
    print(f"바뀌기 전 : {value_1, value_2}")

    temp = value_1
    value_1 = value_2
    value_2 = temp
    print(f"바뀐 후 : {value_1, value_2}")

swapping()

print(f"수정된 원본 값 : {value_1, value_2}")
```



### 2. 파일 쓰기
* open() 함수 사용
> open(file = '파일 이름', mode ='w', encoding="UTP-8") 
```
파일 모드 종류
> r (read) : 읽기 모드 (파일 읽을 때)

> w (write) : 쓰기 모드 (파일 내용 작성)
(파일이 존재하지 않으면 새로운 파일을 열고, 파일이 존재하면 기존 내용을 덮어씀)

> a (append) : 추가 모드 (기존 파일에 새로운 내용 추가)
```

```
ex) file = open(file="sample.txt", encoding="UTF-8", mode='w'))

file.write('안녕하세요. 반갑습니다~~~')  --> 위치 포인터가 한 글자마다 위치를 가르킴

file.close() --> 메모리 누수 방지

print('sample.txt 파일 쓰기 완료!')
```

* 인코딩 방식(UTF-8)으로 써야 함
```
open() 함수 매개변수에 encoding="UTF-8"
```

> UTP-8 사용 이유
```
아스키(영문) -> 한글 표현 어려움 -> 유니코드 이용(2byte) 
-> 이모지(이모티콘) 등 사용 어려워 유니코드가 4byte까지 나옴 
-> 글자 커짐 = 데이터 커짐 -> UTF-8 사용
```

* 인코딩 방식 설정
```
설정 -> 파일 인코딩에서 모두 UTP-8로 설정 -> 디폴트값 UTF-8로 변경됨
```





### 3. 파일 읽기
* open(file = '파일 이름', mode ='r', encoding="UTP-8") 

* read, readline, readlines
```
> read : 파일 전체의 내용을 하나의 문자열로 읽어옴

> readline : 한 줄만 읽어옴

> readlines : 파일 전체를 한 라인씩 읽어 리스트를 만들어줌 (개행문(\n)도 같이 출력됨)
```

* 반복문과 readlines()를 활용
```
readlines()만 할 경우 개행문자까지 보임

-> for문을 돌려서 사용

ex) file = open("scoresEx.txt", 'r', encoding="UTF-8")
lines = file.readlines()
print(lines) --> 개행문까지 보임(개행은 안됨)

for line in lines:
    print(line, end="")

file.close()
```



### 4. 클래스
* 인스턴스 변수
```
> public, private, default 같은 접근 제한자가 붙을 수 있음

> .this 키워드 사용 가능

> 순서가 상관 없음
```











***
### TIP
* 지역 변수를 뜻하는 키워드 auto
> 다른 언어에서는 지역 변수를 뜻하는 auto 키워드가 있지만 보통 생략함
```
ex) auto int valut = 20;
```

* csv, tsv 파일
```
csv : comma seperate value (,로 구분된 문자열)
```
```
tsv : tab seperate value
```