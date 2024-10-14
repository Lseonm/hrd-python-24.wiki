### 1. 이미지 학습
* 동물 vs 사람 이미지셋 준비
> 테스트용 이미지 준비


* opencv-python 라이브러리 설치
```
영상처리 및 이미지 프로세싱
```

* 작업 순서
```
> 데이터 전처리 - 학습 전에 이미지 크기를 조정해서 사이즈가 같게 만들어줘야 함
(openCV 활용)

import cv2  # openCV 라이브러리

face_images:list = []

for i in range(15) :     --> 파일의 수 만큼 반복
    file = './faces/' + "img{0:02d}.jpg".format(i+1)
    img = cv2.imread(file) # file 경로에서 이미지 읽어오기
    img = cv2.resize(img, (64, 64)) # 이미지 크기 조절
    cv2.cvtColor(img, cv2.COLOR_BGR2RGB) # 이미지 색상 변경 
# -> openCV는 읽어올 때 bgr 순서로 읽어오기 때문에 RGB순서로 바꿔줘야 함.

    face_images.append(img)
```























***
### TIP
