## 현재 시간(테스트용 api)
| 메소드 | 경로  | 설명           |
| ------ | ----- | -------------- |
| GET    | /time | 현재 시간 조회 |
### 요청 헤더
```json
Content-Type: application/json
```
### 응답 바디
#### 현재 시간 조회 성공
```json
{
  "status": 200,
  "message": "SUCCESS",
  "data": {
    "time": "2021-02-21T16:00:06.929493"
  }
}
```