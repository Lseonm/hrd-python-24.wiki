## ML

### 1. 머신러닝 복습

* XOR의 큰 특징
```
비선형을 선형으로 바꾸기 위해서
```


* 학습한 모델 저장 및 불러오기
```
ex) model.save("XORGATE.keras")

load_model = keras.models.load_model(filpath='XORGATE.keras')
load_model.summary()
X = np.array([[0,0], [0,1], [1,0], [1,1]])
print(load_model.predict(X))
```



* One Hot Encoding
```
정답을 1.0 으로 하여 target 설정
```




### 2. 모델 복습
* keras -> tensorflow 에서 사용
> keras 사용 방법
```
> Sequential -> Dense 사용

> 함수형 api사용

> Model 클래스 상속 (파이토치에서 사용)
```

* 손실함수 (loss) 사용
```
> MSE (MeanSquaredError) : 값이 숫자 일 때 사용

> BinaryCrossentropy : 레이블이 2개 일 때 사용 ex) 강아지, 강아지 아님

> Categoricalentropy : 레이블이 3개 이상일 때 사용 (정답 레이블은 원 핫 인코딩으로 제공되어야 함)

> SparseCategoricalCrossentropy : 0이 거의 없을 때 사용 (정답 레이블은 정수로 제공되어야 함)
```


* 옵티마이저
```
> SGD : 확률적 경사 하강법 -> 느림

> Adam : loss값이 더디면 가속이 붙음 (많이 사용)
```

* 활성화 (Activation) 함수
```
> relu (많이 씀)

> softmax

> sigmoid
```





























***
### TIP
