NAVER
--- 
### 1. 네이버 로그인 인증 요청

✔ **요청**

| HTTP 메서드 | 요청 URL | 응답형식 | HTTP 결과 |
|:----------:|:----------:|:----------:|:----------:|
| GET/POST | https://nid.naver.com/oauth2.0/authorize | URL 리다이렉트 | [HTTP 302 Redirect](https://nsinc.tistory.com/168) |

✔ **요청 파라메터**

| 요청 변수명 | 타입 | 필수 여부 | 기본값 |
|:----------:|:----------:|:----------:|:----------:|
| response_type | String | Y | code |
| client_id | String | Y | - |
| state | String | Y | - |
| redirect_uri | String | Y | {REST API url 정보} |
| scope | String | N | - |

```
GET/POST 
https://nid.naver.com/oauth2.0/authorize?response_type=code&state=cd272c7f-50d6-4483-b1a3-9a937536a9d8&redirect_uri=http%3A%2F%2Flocalhost%3A9090%2Fauth%2Fnaver&client_id=XtF1W2Q5emLFga3N4wv0&oauth_os=&inapp_view=&locale=ko_KR&oauth_token=DfLaVWsB1QUNVeQJMq
```

### 2. 네이버 로그인 인증 리다이렉트

소셜 로그인 API를 사용하기 위해 직접 작성한 부분

✔ **요청**

| HTTP 메서드 | 요청 URL | 응답형식 | HTTP 결과 |
|:----------:|:----------:|:----------:|:----------:|
| GET | http://localhost:9090/oauth/naver | json | success: 200 |

✔ **요청 파라메터**

| 요청 변수명 | 타입 | 필수 여부 | 기본값 |
|:----------:|:----------:|:----------:|:----------:|
| code| String | Y | {code 값} |
| state | String | Y | {state 값} |

```
GET http://localhost:9090/oauth/naver?code=i1JdPz2H5abJBQB18e&state=616e13a8-c394-443f-aac9-9170d4d32dbc
```

**성공시 User, JwtToken을 반환**

| 변수명 | 타입 | 필수 여부 |
|:----------:|:----------:|:----------:|
| user | User | Y | 
| jwtToken | String | Y |

```json
{
    "user" : {
        "id":"~~~",
        "name":"~~~~",
        "email":"~~~~@gmail.com",
        "loginCount":1,
        "lastLoginAt":[2020,5,28,16,8,16,244915400],
        "createAt":[2020,5,28,16,8,9,696997000]
    },
    "jwtToken":"~~~암호화된 JWT 토큰~~~"
}
```

### 3. 네이버 로그인 토큰 요청
✔ **요청**

| HTTP 메서드 | 요청 URL | 응답형식 | HTTP 결과 |
|:----------:|:----------:|:----------:|:----------:|
| GET/POST | https://nid.naver.com/oauth2.0/token | json | Success: 200 |

❗  **Content-Type** application/x-www-form-urlencoded;charset=utf-8

✔ **요청 파라메터**

| 요청 변수명 | 타입 | 필수 여부 | 기본값 |
|:----------:|:----------:|:----------:|:----------:|
| grant_type | String | Y | authorization_code(**발급**) |
| client_id | String | Y | - |
| client_secret | String | Y | - |
| code | String | Y | {로그인 인증 code값} |
| state | String | Y | {로그인 인증 state값} |

> **grant_type** 인증 과정에 대한 구분값
>
	발급 - authorization_code
	갱신 - refresh_token
	삭제 - delete

✔ **결과**
```json
{
  "access_token":"{access_token값}",
  "refresh_token":"{refresh_token값}",
  "token_type":"bearer ",
  "expires_in":"3600"
}
```

### 4. 네이버 프로필 요청
✔ **요청**

| HTTP 메서드 | 요청 URL | 응답형식 | HTTP 결과 |
|:----------:|:----------:|:----------:|:----------:|
| GET/POST | https://openapi.naver.com/v1/nid/me | json | Success: 200 |

❗ **Content-Type** application/x-www-form-urlencoded;charset=utf-8


✔ **요청 헤더**

| 요청 헤더명 | 타입 | 필수 여부 | 기본값 |
|:----------:|:----------:|:----------:|:----------:|
| Authorization | String | Y | {token_type} {access_token}  |


    token_type - Bearer
    access_token - 접근 토큰 요청 결과로 받은 값


✔ **결과**
```json
{
  "resultcode":"00",
  "message":"success",
  "response":{
    "id":"{id값}",
    "age":"{연령층}",
    "email":"{email아이디}",
    "name":"{이름}",
    "birthday":"{생일- 월,일}"
  }
}
```


KAKAO
---
네이버와 비슷한 비지니스 로직 처리함.

### 1. 카카오 로그인 인증 요청
```
GET https://kauth.kakao.com/oauth/authorize?client_id={app_key}&redirect_uri={redirect_uri}&response_type=code
```

### 2. 카카오 로그인 인증 리다이렉트
```
GET http://localhost:9090/oauth/kakao?code=i1JdPz2H5abJBQB18e
```

### 3. 카카오 API 접근 토큰 요청
```
GET/POST https://kauth.kakao.com/oauth/token?grant_type=authorization_code&client_id=97baa0b614b0cff3ba0c550e515bfffb&code=otu6aNiaihC5XidTFgFz-vchBtCv16rSrFILWH2ajsPilXuozT9pAY-5_agEUI_z-QoOsQopcSEAAAFx3rw0ng&redirect_uri=http://localhost:9090/oauth/kakao
```

결과
```json
{
    "access_token":"FDFYMYCDomDFdW2JWWIjG7YbZ-UYokMMPTJ1YQo9dZsAAAFx4zQWGA",
    "token_type":"bearer","refresh_token":"WpqebKJmQi-0XwLtPAiyVRQ5Xt45QSrktZfN_Ao9dZsAAAFx4zQWFw",
    "expires_in":21599,
    "scope":"account_email profile",
    "refresh_token_expires_in":5183999
}
```

### 4. 카카오 프로필 요청
```
POST https://kapi.kakao.com/v2/user/me
HTTP Header: Bearer {access_token}
```

결과
```json
{
    "id":1350220810,
    "connected_at":"2020-05-04T08:12:19Z",
    "properties": {
        "nickname":"hyojin",
        "profile_image":"http://k.kakaocdn.net/dn/KZHt1/btqzVqdjA46/42E5YKtaKo0d48KOaz2e80/img_640x640.jpg",
        "thumbnail_image":"http://k.kakaocdn.net/dn/KZHt1/btqzVqdjA46/42E5YKtaKo0d48KOaz2e80/img_110x110.jpg"
    },
    "kakao_account" : {
        "profile_needs_agreement":false,
        "profile":{
            "nickname":"hyojin",
            "thumbnail_image_url":"http://k.kakaocdn.net/dn/KZHt1/btqzVqdjA46/42E5YKtaKo0d48KOaz2e80/img_110x110.jpg",
            "profile_image_url":"http://k.kakaocdn.net/dn/KZHt1/btqzVqdjA46/42E5YKtaKo0d48KOaz2e80/img_640x640.jpg"
         },
        "has_email":true,
        "email_needs_agreement":false,
        "is_email_valid":true,
        "is_email_verified":true,
        "email":"sa833591@gmail.com"
    }
}
```