## ML

### 1. 머신러닝 복습

* XOR의 큰 특징
```
비선형을 선형으로 바꾸기 위해서
```


* 모델 방식
```
> Functional (함수적) : 실무 사용

> Sequential (레이어(층)을 쌓음)

> Class 상속 -> 내부적으로 weight 적층  : 실무 사용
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


























***
### TIP
