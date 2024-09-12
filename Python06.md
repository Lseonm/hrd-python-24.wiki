## Day6

### 1. 클래스
예제 : [Ex1](https://github.com/Lseonm/hrd-python-24/blob/main/Day06/Class_Ex.py)
[Ex2](https://github.com/Lseonm/hrd-python-24/blob/main/Day06/Class_Ex2.py)
[Ex3](https://github.com/Lseonm/hrd-python-24/blob/main/Day06/Class_Ex3.py)
[Ex4](https://github.com/Lseonm/hrd-python-24/blob/main/Day06/Class_Ex4.py)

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




### 2. 생성자
예제 : [Ex1](https://github.com/Lseonm/hrd-python-24/blob/main/Day06/Contructor_Ex.py)
[Ex2](https://github.com/Lseonm/hrd-python-24/blob/main/Day06/Contructor_Ex2.py)

* 객체를 생성할 때 호출되는 함수

* 생성자 키워드 __init__(self)
```
ex)    def __init__(self, name, student_id, department):
        self.name = name
        self.student_id = student_id
        self.department = department
```
```
__new__ 키워드로 생성자를 만들 수 있지만 안 씀 (전부 초기화됨)
```


### 3. 모듈
예제 : [Ex1](https://github.com/Lseonm/hrd-python-24/blob/main/Day06/Module_Ex.py)
[get module](https://github.com/Lseonm/hrd-python-24/blob/main/Day06/getModule.Ex.py)

[import](https://github.com/Lseonm/hrd-python-24/blob/main/Day06/Import_Ex.py)

* 모듈은 XX.py로 된 파이썬 파일임

* 모듈을 불러오려면 import 파일명으로 하면됨
```
ex) import Module_Ex
import random
```

* 특정 부분만 사용하기
> from 패키지명.파일명 import 메소드명
```
ex) from Day06.Module_Ex import hello 

-> Day06 패키지의 Moudule_Ex 파일 중 hello 메소드만 가져옴
```










***
### TIP
* 파이썬에는 main함수가 따로 존재하지 않음

예제 : [main Ex](https://github.com/Lseonm/hrd-python-24/blob/main/Day06/Main_Ex.py)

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

* 생성자를 감추는 경우 (생성자 private)
```
싱글톤 패턴에 사용됨 (객체를 딱 하나만 생성할 수 있도록 하기 위해 생성자를 감춤)
```
