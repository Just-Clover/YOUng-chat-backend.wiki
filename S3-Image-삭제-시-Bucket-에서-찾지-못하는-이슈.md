## 1. 문제 상황
> S3 Bucket에서 이미지를 찾지 못해 삭제할 수 없는 오류 발생
- 사용자 프로필 이미지 업로드를 위해 `S3 Bucket` 사용
- 사용자가 프로필 이미지를 다른 것으로 교체하거나 삭제할 경우, `S3 Bucket`에서도 삭제하는 로직
- `Bucket URL`, `Image file` 이름까지 정확함에도 불구하고 `S3 Bucket`에서 찾지 못해 삭제되지 않는 이슈 발생

## 2. 발생 원인 분석
> 객체 URL에 포함된 객체 이름과 실제 객체 이름이 달라 S3 Bucket에 존재함에도 찾지 못하는 이슈 확인

- 기존 로직은 Image를 [**난수, 원본 파일명, 확장자**]로 `S3 Bucket`에 업로드하는 방식으로 동작
- 이 때, 파일명에 한글이나 특수 문자가 포함되어 있을 경우 객체 URL에 파일명이 난수로 생성되어 입력됨
- `객체 URL`의 `객체 이름`과 `실제 객체 이름`이 달라 `S3 Bucket`에 존재함에도 불구하고 찾지 못하는 것으로 원인 규명

`원본 파일명`

![원본 파일명](https://github.com/Just-Clover/YOUng-chat-backend/assets/73452223/85e0908e-a279-4c3d-9931-cedbae3168fc)

`S3에 저장된 객체 URL`

![S3에 저장된 객체 URL](https://github.com/Just-Clover/YOUng-chat-backend/assets/73452223/4e0d1a52-b5e7-432a-840c-5ba358658051)

## 3. 문제 해결
> S3 Bucket에 Image 저장 시 원본 파일명을 제외한 [**난수, 확장자**]로만 구성하여 예상치 못한 변수 제거

`변경 후 S3에 업로드 된 객체 이름`

![변경 후 S3에 업로드 된 객체 이름](https://github.com/Just-Clover/YOUng-chat-backend/assets/73452223/924eb12f-2da2-49f9-bf33-f74bafc0965f)

`변경 후 S3에 저장된 객체 URL`

![변경 후 S3에 저장된 객체 URL](https://github.com/Just-Clover/YOUng-chat-backend/assets/73452223/96bfcdbe-5b07-4311-a2f2-2a5b0b8b668b)


- 한글, 특수문자 포함 시의 난수 생성 이슈 없이, 난수와 확장자명으로만 저장하여 이슈 해결