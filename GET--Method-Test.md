## GET 메소드 테스트
| 메소드 | 경로               | 짧은 설명         |
| ------ | ------------------ | ----------------- |
| GET    | /test/get/{params} | GET 메소드 테스트 |
* **PathVariable** 로 받은 모든 문자열을 그대로 반환합니다.

### 요청 헤더

```json
Content-Type: application/json
```

### 응답 바디

#### 성공

```json
{
  "status": 200,
  "message": "SUCCESS",
  "data": {
    "params": "ㅇㄴㅁㄴㅇㅁㄴㅇ"
  }
}
```
### 예시

* /test/get/hello

*   ```json
    {
      "status": 200,
      "message": "SUCCESS",
      "data": {
        "params": "hello"
      }
    }
    ```


* /test/get/123456789

*   ```json
    {
      "status": 200,
      "message": "SUCCESS",
      "data": {
        "params": "123456789"
      }
    }
    ```

* /test/get/안녕하세요

*   ```json
    {
      "status": 200,
      "message": "SUCCESS",
      "data": {
        "params": "안녕하세요"
      }
    }
    ```
