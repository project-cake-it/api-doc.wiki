## POST 메소드 테스트
| 메소드 | 경로       | 짧은 설명          |
| ------ | ---------- | ------------------ |
| POST   | /test/POST | POST 메소드 테스트 |
* **RequsetBoby** 로 받은 데이터를 그대로 반환합니다.
* 사진은 사진 이름으로 반환합니다. (업로드 테스트)

### 요청 헤더

```json
Content-Type: multipart/form-data
```

### 요청 바디

```json
{
    "name" : "이름", //String
    "id" : 123,     //Long
    "photo" : 파일   //MultipartFile
}
```

### 응답 바디

#### 회원 정보 수정 성공

```json
{
    "status": 200,
    "message": "SUCCESS",
    "data": {
        "name": "ccoli",
        "id": 123,
        "photoName": "test.jpeg"
    }
}
```