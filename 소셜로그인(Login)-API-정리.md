- Example url, 결과 정리입니다.

NAVER
--- 
- 네이버 로그인 인증 요청 url
```
GET/POST 
https://nid.naver.com/oauth2.0/authorize?response_type=code&state=cd272c7f-50d6-4483-b1a3-9a937536a9d8&redirect_uri=http%3A%2F%2Flocalhost%3A9090%2Fauth%2Fnaver&client_id=XtF1W2Q5emLFga3N4wv0&oauth_os=&inapp_view=&locale=ko_KR&oauth_token=DfLaVWsB1QUNVeQJMq
```

- 네이버 로그인 인증 리다이렉트 url
```
GET http://localhost:9090/oauth/naver?code=i1JdPz2H5abJBQB18e&state=616e13a8-c394-443f-aac9-9170d4d32dbc
```

- 네이버 로그인 토큰 요청 url
```
GET/POST https://nid.naver.com/oauth2.0/token?grant_type=authorization_code&client_id=XtF1W2Q5emLFga3N4wv0&client_secret=GDb74_7kCw
```

- 네이버 프로필 요청 url
```
GET https://openapi.naver.com/v1/nid/me
HTTP Header: Bearer {access_token}
```

- 네이버 로그인API 조회 결과
```json
{"access_token":"AAAAN2c3eL9iP4sBwJM9wbzr1l0P9DKfZVivn5oy92NY60yD-h-QDNGjOuCcWrALLvYHuVQp8OPJSyHOzTOwlTKAaMI","refresh_token":"HsipHcM6kCR2Y1aVCycrWz5QLRjh1NkLncqMTUiiItIzQC8ZF2kbZPObpRvhEipEGMBd0OLxkgtQP1ufFipYTxkS3joL3Dm6aF8hh610EgBeO8japqbThsrkeIXTJ3z3aHoF","token_type":"bearer","expires_in":"3600"}
```

- 네이버 프로필API 조회 결과
```
{"resultcode":"00","message":"success","response":{"id":"40264164","age":"20-29","email":"sa01747@naver.com","name":"김효진","birthday":"02-08"}}
```

KAKAO
---
- 카카오 로그인 인증 요청 url
```
GET https://kauth.kakao.com/oauth/authorize?client_id={app_key}&redirect_uri={redirect_uri}&response_type=code
```
- 카카오 로그인 인증 리다이렉트 url
```
GET http://localhost:9090/oauth/kakao?code=i1JdPz2H5abJBQB18e
```

- 카카오 로그인 토큰 요청 url
```
GET/POST https://kauth.kakao.com/oauth/token?grant_type=authorization_code&client_id=97baa0b614b0cff3ba0c550e515bfffb&code=otu6aNiaihC5XidTFgFz-vchBtCv16rSrFILWH2ajsPilXuozT9pAY-5_agEUI_z-QoOsQopcSEAAAFx3rw0ng&redirect_uri=http://localhost:9090/oauth/kakao
```

- 카카오 프로필 요청 url
```
POST https://kapi.kakao.com/v2/user/me
HTTP Header: Bearer {access_token}
```

- 카카오 로그인API 조회 결과
```
{"access_token":"FDFYMYCDomDFdW2JWWIjG7YbZ-UYokMMPTJ1YQo9dZsAAAFx4zQWGA","token_type":"bearer","refresh_token":"WpqebKJmQi-0XwLtPAiyVRQ5Xt45QSrktZfN_Ao9dZsAAAFx4zQWFw","expires_in":21599,"scope":"account_email profile","refresh_token_expires_in":5183999}
```

- 카카오 프로필API 조회 결과
```
{"id":1350220810,"connected_at":"2020-05-04T08:12:19Z","properties":{"nickname":"hyojin","profile_image":"http://k.kakaocdn.net/dn/KZHt1/btqzVqdjA46/42E5YKtaKo0d48KOaz2e80/img_640x640.jpg","thumbnail_image":"http://k.kakaocdn.net/dn/KZHt1/btqzVqdjA46/42E5YKtaKo0d48KOaz2e80/img_110x110.jpg"},"kakao_account":{"profile_needs_agreement":false,"profile":{"nickname":"hyojin","thumbnail_image_url":"http://k.kakaocdn.net/dn/KZHt1/btqzVqdjA46/42E5YKtaKo0d48KOaz2e80/img_110x110.jpg","profile_image_url":"http://k.kakaocdn.net/dn/KZHt1/btqzVqdjA46/42E5YKtaKo0d48KOaz2e80/img_640x640.jpg"},"has_email":true,"email_needs_agreement":false,"is_email_valid":true,"is_email_verified":true,"email":"sa833591@gmail.com"}}
```