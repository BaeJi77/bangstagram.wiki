JWT 토큰을 사용하여 자원 접근
--- 
Spring Security `WebSecurityConfigure.java`에 접근할 URL `permitAll` 하지 않고 사용하는 방법

### Mock 테스트 코드 작성할 때

`@WithMockUser(roles = "USER")` 사용


### POSTMAN 에서 호출할 때

1. jwt 토큰을 발급 받기
 - 회원가입
회원가입 하여 사용자 생성

![회원가입](https://drive.google.com/file/d/1ZlQrowy_TDiH0k8R5zjdABc_siJgUeLa/view?usp=sharing)

 - 로그인
로그인 하여 JwtToken 값 받기

![로그인](https://drive.google.com/file/d/1zQ5PcjbGfbHLntKSHrR1zEGxv5w5QbTi/view?usp=sharing)

2. 자원 요청시 헤더에 담기

✔ **헤더**

| Header Key | Header Body |
|:----------:|:----------:|
| api_key | Bearer `발급된 jwtToken` |

![jwtToken으로 자원요청](https://drive.google.com/file/d/1IeREGpUVJSPa549PK7flzGSpMhfx2U59/view?usp=sharing)


추가적인 내용 알게되면 추가할 예정!!
