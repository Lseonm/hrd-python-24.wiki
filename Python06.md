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













***
### TIP
* 파이썬에는 main함수가 따로 존재하지 않음
> 따로 알릴 수 있음
```
# main 함수를 알리는 기법
if __name__ == "__main__":
    main()
```