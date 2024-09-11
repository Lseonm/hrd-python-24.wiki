## Day6

### 1. 클래스
* 변수와 함수를 모아 놓은 것
```
ex) class Animal(object):         # (object는 안써도됨)
    name = "고양이"               # property == instance 변수


    def sound(self):          # (self)를 0번째 매개변수라고 함 -> this (자기 자신의 소속(클래스)을 나타내는 포인터)
        print("Meow")

        
cat = Animal()            # 클래스를 객체화 시킴 (Animal()은 자동으로 생성되는 기본 생성자) ->
                              free store (heap 메모리 공간) 으로 올라감

cat.sound()               # 메소드는 free store 공간을 거쳐 호출됨.
```

* 보통 클래스를 만들 때는 extends object를 해줘야 함
```
컴파일 시 자동으로 해줘서 안써도 됨
```


* 인스턴스화
```
클래스 = 소스코드 --> 메모리에 올려야 함(구체화) : 인스턴스화 
```


* 함수와 메소드
```
> 함수는 클래스에 종속적이지 않아야 함 (self) 쓰면 안됨

> 메소드는 (self)키워드가 있어야지만 메소드임
```









***
### TIP
* 파이썬에는 main함수가 따로 존재하지 않음
> 따로 알릴 수 있음
```
# main 함수를 알리는 기법
if __name__ == "__main__":
    main()
```

* 파이썬에서 은닉화 하는법
```
변수 앞에 __ 를 쓰면 private 속성이 됨 --> 파이썬 권장 사항은 아님 (파이썬은 오픈)
```