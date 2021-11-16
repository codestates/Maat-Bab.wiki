[API Document](https://devchild-1.gitbook.io/maat-bab/)

### User
|메소드|엔드포인트|설명|body|쿼리|
|----|--------|---|---|---|
|POST|/signup|임시 회원가입|
|POST|/mail|인증 메일 전송|
|PATCH|/certification|인증 회원으로 수정|
|POST|/signin|자체 로그인|
|POST|/signout|로그아웃|
|POST|/kakao|소셜 로그인(카카오)|
|POST|/google|소셜 로그인(구글)|
|GET|/auth|토큰 유효성 확인|
<br />

### Card
|메소드|엔드포인트|설명|body|쿼리|
|----|--------|---|---|---|
|GET|/card|약속 조회하기|
|POST|/card|약속 만들기|
|GET|/card/:user_id|나의 약속 조회하기|
|POST|/card/:user_id|약속 참여하기|
|DELETE|/card/:user_id|약속 나가기|
<br />

### Taste
|메소드|엔드포인트|설명|body|쿼리|
|----|--------|---|---|---|
|GET|/taste|음식 취향 목록 조회|
<br />

### Email
|메소드|엔드포인트|설명|body|쿼리|
|----|--------|---|---|---|
|GET|/same-email|이메일 중복 확인|
<br />

