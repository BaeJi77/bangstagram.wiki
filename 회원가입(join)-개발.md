- 개발 진행
     - [김 효진](https://github.com/hyozkim)
     
- 기능
    0. 회원가입에 필요한 정보 입력(이름,이메일,패스워드) 
    1. 이메일 중복 확인
    2. 회원가입
    3. 로그인
    
- API
    1. POST /api/user/exists
        - Request
       ```
       {    
            "email":"test@gmail.com"
       }
       ```
       - Response
       ```
       {
            boolean
       }
       ```
    
    2. POST /api/user/join
        - Request 
        ```
        {    
            "name":"이순신",
            "loginEmail":"test@gmail.com"
            "loginPassword":"test1234"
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
                "loginCount": 0,
                "lastLoginAt": null,
                "createAt": "2020-04-29T17:51:37.3157738"
            },
            "apiToken": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzUxMiJ9.eyJyb2xlcyI6WyJVU0VSX1JPTEUiXSwiaXNzIjoiYmFuZ3N0YWdyYW1fc2VydmVyIiwibmFtZSI6Iuq5gO2aqOynhCIsImlhdCI6MTU4ODE1MDI5NywidXNlcktleSI6MSwiZW1haWwiOiJzYTgzMzU5MUBnbWFpbC5jb20ifQ.bUsLLeK9ihqQw82_28RbgI_Zt0TH4eurPMaRQWRE3VBtr2cbCHNc7-Jpl9IUwMzWgCZjAOMGtfhtHPoGQZmiLw"
        }
        ```
     
     3. POST /api/user/login
        - Request
        
        - Response  