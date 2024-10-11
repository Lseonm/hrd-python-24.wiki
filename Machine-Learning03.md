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



* One Hot Encoding (학습 빠르고 잘됨)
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




* MinMaxScaler
> 가장 작은 값을 0 으로 가장 큰 값을 1로 해서 값 재설정
```
ex) from sklearn.preprocessing import MinMaxScaler

data = [[-1,2], [-0.5, 6], [0,10], [1,18]]

scaler = MinMaxScaler()
scaler.fit(data)

print(scaler.transform(data))

>> [[0.   0.  ]
 [0.25 0.25]
 [0.5  0.5 ]
 [1.   1.  ]]
```




### 3. CNN
* 컨벌루션 신경망

* 이미지 학습에 거의 사용됨

* 네트워크(필터링)를 통한 딥러닝


* stride
> 읽어올 보폭을 설정 -> 보폭 설정이 낮으면 계산량이 많아짐 -> 보통 2로 설정


* padding
> 이미지의 가장자리 처리

> 방법 2가지
```
Valid : 커널을 입력 이미지 안에서만 움직임 -> 이미지가 줄음

Same : 입력 이미지의 주변을 특정값으로 채우는 것 (0이나 다른 값) -> 이미지가 안줄음
```



* Pooling (Sub Sampling)
> 입력데이터의 크기를 줄임 (맥스풀링 : 크기를 나눠서 그 중 가장 큰 값으로 채움)
















***
### TIP
