## Day7

### 1. random 모듈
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