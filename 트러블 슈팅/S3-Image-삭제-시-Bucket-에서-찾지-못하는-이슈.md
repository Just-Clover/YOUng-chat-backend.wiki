> **문제 상황**
>
- 사용자 프로필 업로드를 위해 S3 Bucket 사용
- 사용자가 프로필 사진을 다른 것으로 교체하거나 삭제할 경우, S3 Bucket에서도 삭제하는 로직
- Bucket URL, Image file 이름까지 정확함에도 불구하고 S3 Bucket에서 찾지 못해 삭제되지 않는 이슈 발생

> **발생 원인 분석**
>
- 기존 로직은 S3 Image를 **[난수, 원본 파일명, 확장자]**로 Bucket에 업로드하는 방식으로 동작
- 이 때, 파일명에 한글이나 특수 문자가 포함되어 있을 경우 난수로 생성되어 입력됨
- 객체 URL과 객체 이름이 달라 Bucket에 존재함에도 불구하고 찾지 못하는 것으로 원인 규명

![원본 파일명](https://prod-files-secure.s3.us-west-2.amazonaws.com/23056f21-1428-433b-a0a5-5e3ca7391282/7a0a038f-dd56-4a3c-9227-a7f7fc075b97/Untitled.png)

원본 파일명

![S3에 저장된 객체 URL](https://prod-files-secure.s3.us-west-2.amazonaws.com/23056f21-1428-433b-a0a5-5e3ca7391282/86976da9-02a5-4aa9-aa31-e70d107ec24a/Untitled.png)

S3에 저장된 객체 URL

> **문제 해결**
>
- S3 Bucket에 Image 저장 시 원본 파일명을 제외한 **[난수, 확장자]**로만 구성하여 변수 제거

![변경 후 S3에 업로드 된 객체 이름](https://prod-files-secure.s3.us-west-2.amazonaws.com/23056f21-1428-433b-a0a5-5e3ca7391282/575eeb90-e274-418c-a3ef-98affc6294d8/Untitled.png)

변경 후 S3에 업로드 된 객체 이름

![변경 후 S3에 저장된 객체 URL](https://prod-files-secure.s3.us-west-2.amazonaws.com/23056f21-1428-433b-a0a5-5e3ca7391282/6426de6f-fadd-4960-bd21-9a67e88c2470/Untitled.png)

변경 후 S3에 저장된 객체 URL

- 예상치 못한 난수 생성 없이, 지정한 난수와 확장자명으로만 저장하여 이슈 해결