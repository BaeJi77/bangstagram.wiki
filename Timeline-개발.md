- 개발 진행
    - [배 지훈](https://github.com/BaeJi77)

- 기능
    1. 사용자가 자신이 참가했던 방탈출과 관련해서 타임라인 작성
    2. 자신이 작성했던 타임라인 수정 및 삭제
    3. 자신이 작성한 타임라인 보기
    4. (확장) 친구가 작성한 타임라인 보기 (like facebook)

- API
    1. POST /timelines
        - Request

        ```jsx
        {
        	"author": "Hoon",
        	"title": "이런거는 해야쥐",
        	"body": "~~~~ 넘 쉬움. 벗 스릴 만점",
        	"userId": 1,
        	"roomId": 3
        }
        ```

        - Response

        ```jsx
        http status code: 201

        {
        	"id": 2
        	"author": "Hoon",
        	"title": "이런거는 해야쥐",
        	"body": "~~~~ 넘 쉬움. 벗 스릴 만점",
        	"userId": 1,
        	"roomId": 3,
        	"links": [
        		{
        			"rel": "self",
        			"method": "POST",
        			"href": "https://api.bangstagram.com/timelines"
        		},
        		{
        			"rel": "get"
        			"method": "GET"
        			"href": "https://api.bangstagram.com/timelines/2"
        		}
        	]
        }
        ```

    2. PUT /timelines/{timelineId}
    3. DELETE /timelines/{timelineId}
    4. GET /timelines/my-timeline
    5. (확장시) GET /timelines