- 개발 진행
     - [김 효진](https://github.com/hyozkim)
     
- 기능
    1. 기본 로그인
    2. 네이버 로그인(OAuth)
    
- API
    1. POST /user/login
        - Request
       ```
       {    
            "principal":"test@gmail.com"
            "credentials":"test1234"
       }
       ```
       - Response
        ```
        {
            "user": {
                "seq": 1,
                "name": "이순신",
                "email": "test@gmail.com",
                "password": "$2a$10$O17YHjwEHNF4Co8oSft2Rug2l5p.Bq.JOqTS.A5o84VvKGg7k/8qO",
                "loginCount": 1,
                "lastLoginAt": null,
                "createAt": "2020-04-29T17:51:37.3157738"
            },
            "apiToken": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzUxMiJ9.eyJyb2xlcyI6WyJVU0VSX1JPTEUiXSwiaXNzIjoiYmFuZ3N0YWdyYW1fc2VydmVyIiwibmFtZSI6Iuq5gO2aqOynhCIsImlhdCI6MTU4ODE1MDI5NywidXNlcktleSI6MSwiZW1haWwiOiJzYTgzMzU5MUBnbWFpbC5jb20ifQ.bUsLLeK9ihqQw82_28RbgI_Zt0TH4eurPMaRQWRE3VBtr2cbCHNc7-Jpl9IUwMzWgCZjAOMGtfhtHPoGQZmiLw"
        }
        ```

    1. GET /auth/naver
        - Request(네이버 로그인 URL리다이렉트)
        ```
        {    
            "code":"PiaHR3OQWli1SWEPln"
            "state":"0faf7142-6d16-4ffb-a69e-48e6c956afff"
        }
        ```
        - Response
        ```
        {
            "user": {
                "seq": 3,
                "name": "홍길동",
                "email": "test@naver.com",
                "password": "$2a$10$O17YHjwEHNF4Co8oSft2Rug2l5p.Bq.JOqTS.A5o84VvKGg7k/8qO",
                "loginCount": 1,
                "lastLoginAt": null,
                "createAt": "2020-05-03T17:51:37.3157738"
            },
            "apiToken": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzUxMiJ9.eyJyb2xlcyI6WyJVU0VSX1JPTEUiXSwiaXNzIjoiYmFuZ3N0YWdyYW1fc2VydmVyIiwibmFtZSI6Iuq5gO2aqOynhCIsImlhdCI6MTU4ODE1MDI5NywidXNlcktleSI6MSwiZW1haWwiOiJzYTgzMzU5MUBnbWFpbC5jb20ifQ.bUsLLeK9ihqQw82_28RbgI_Zt0TH4eurPMaRQWRE3VBtr2cbCHNc7-Jpl9IUwMzWgCZjAOMGtfhtHPoGQZmiLw"
        }
        ```