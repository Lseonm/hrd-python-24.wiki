## Day7

### 1. random 모듈
예제 : [Ex1](https://github.com/Lseonm/hrd-python-24/blob/main/Day07/Random_Ex.py)
[수치 확인](https://github.com/Lseonm/hrd-python-24/blob/main/Day07/Random_Ex2.py)

* import random
> 난수 기능 제공

* randint()
> 랜덤 정수 값만 출력
```
random.randint(숫자1, 숫자2) : 숫자1 ~ 숫자2 사이의 정수 난수
```

* input() 함수
> 무한 루프 출력 프롬포트에서 Enter를 눌러야 다음 값을 출력해줌
```
ex) while True:
        print(randint(1,6))
        input()
```


### 2. 날짜 모듈
예제 : [Ex1](https://github.com/Lseonm/hrd-python-24/blob/main/Day07/datetime_Ex.py)

* datetime의 now() 메소드
```
ex) today = datetime.now()
print('%s년' % today.year) 
print('%s월' % today.month) 
print('%s일' % today.day) 
print('%s시' % today.hour) 
print('%s분' % today.minute) 
print('%s초' % today.second)
```

* 날짜 출력 형식 변경
> strftime() 사용
```
format_date = now_date.strftime("%m/%d/%Y %H-%M-%S")
--> 날짜를 월/일/년도 형식으로 변경
--> 시간을 시-분-초 형식으로 변경

print(today_str) 
--> 출력
```


### 3. 웹 크롤링
예제 : [Hollys 웹 페이지 크롤링](https://github.com/Lseonm/hrd-python-24/blob/main/Day07/WebCrawling.py)

[Hollys.csv 엑셀 파일](https://github.com/Lseonm/hrd-python-24/blob/main/Day07/Hollys_table_EXCEL.csv)
[Hollys.csv파일](https://github.com/Lseonm/hrd-python-24/blob/main/Day07/Hollys_table.csv)

* 크롤링 가능한 사이트 확인 방법
```
https://www.hollys.co.kr/robots.txt 접속
> 크롤링 가능
User-agent : * 

> 크롤링 불가
Disallow : /membership 
Disallow : /myHollys 
```

* 크롤링 과정
```
원하는 페이지 -> 데이터 크롤링 -> 엑셀화 (Visualization화(꾸미기))
```

* BeautifulSoup 패키지
```
웹 페이지의 HTML 소스코드를 쉽게 알아보기 위해 사용
```

* pandas 패키지
```
csv 파일로 변환시켜줌
```

* matplotlib 패키지

예제 : [Ex1](https://github.com/Lseonm/hrd-python-24/blob/main/Day07/Matplot_Ex.py)

```
엑셀을 잘 활용하지 못 할 경우 꾸미는데 유용함
```















***
### TIP
* 실무 기대치 확인 하는 법
> 숫자가 커지면 전체를 똑같은 수로 나눠서 직관적으로 보기 쉽게 끔 구현
```
ex) print('*' * (num_1 // 50))
print('*' * (num_2 // 50))
print('*' * (num_3 // 50))
print('*' * (num_4 // 50))
print('*' * (num_5 // 50))
print('*' * (num_6 // 50))

// : 나머지 없는 몫
```

* Numpy
```
수치 해석에 사용
```

* 웹 페이지 동작 과정
```
웹서버에 쿼리 요청 -> DB 요청 -> DB데이터를 웹서버로 보냄 -> 구현
```

* 웹 페이지 HTML 소스코드 받아오기
```
페이지에서 Ctrl + U
```