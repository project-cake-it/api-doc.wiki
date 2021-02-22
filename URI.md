# URI

## 사용자

| 메소드 | 경로            | 설명             |
| ------ | --------------- | ---------------- |
| POST   | /login          | 로그인(카카오, 애플, 페이스북, 네이버)           |
| GET    | /users/{userId} | 사용자 정보 조회 |

## 케이크

| 메소드 | 경로            | 설명      |
| ------ | --------------- | --------- |
| GET    | /shops          | 가게 조회 |
| GET    | /shops/{shopId} | 가게 조회 |
|        |                 |           |

## 디자인

| 메소드 | 경로                | 설명        |
| ------ | ------------------- | ----------- |
| GET    | /designs            | 디자인 조회 |
| GET    | /designs/{designId} | 디자인 조회 |
|        |                     |             |

## 찜

| 메소드 | 경로                      | 설명           |
| ------ | ------------------------- | -------------- |
| GET    | /zzims/shops              | 가게 찜 조회   |
| POST   | /zzims/shops/{shopId}     | 가게 찜 하기   |
| DELETE | /zzims/shops/{shopId}     | 가게 찜 해제   |
| GET    | /zzims/designs            | 디자인 찜 조회 |
| POST   | /zzims/designs/{designId} | 디자인 찜 하기 |
| DELETE | /zzims/designs/{designId} | 디자인 찜 해제 |

## 리뷰

| 메소드 | 경로                        | 설명                      |
| ------ | --------------------------- | ------------------------- |
| GET    | /reviews/{reviewId}         | 리뷰 조회                 |
| POST   | /reviews                    | 리뷰 작성                 |
| DELETE | /reviews/{reviewId}         | 리뷰 삭제                 |
| GET    | /designs/{designId}/reviews | 디자인 리뷰 조회          |
| GET    | /shops/{shopId}/reviews     | 가게 리뷰 조회            |
| GET    | /users/{userId}/reviews     | 사용자가 작성한 리뷰 조회 |

## 기타

| 메소드 | 경로        | 설명               |
| ------ | ----------- | ------------------ |
| GET    | /promotions | 프로모션 목록 조회 |
| GET    | /themes     | 테마 목록 조회     |
| GET    | /nicknames  | 랜덤 닉네임 조회   |

## 공지사항

| 메소드 | 경로                | 설명               |
| ------ | ------------------- | ------------------ |
| GET    | /notices            | 공지사항 목록 조회 |
| GET    | /notices/{noticeId} | 공지사항 조회      |
