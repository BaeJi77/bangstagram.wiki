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
        body:
        {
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
        - Request

        ```jsx
        PathVariable: 3
        Body: 
        {
        	"title": "new title"
        	"body": "new body"
        }
        ```

        - Response

        ```jsx
        {
        	"id": 3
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
        			"href": "https://api.bangstagram.com/timelines/3"
        		}
        	]
        }
        ```

    3. GET /timelines/{userId}
        - Request

        ```jsx
        PathVariable: 1
        https://api.bangstagram.com/timelines/1
        ```

        - Response

        ```jsx
        {
        	"userInfo": {
        		...
        	},
        	"timelineList" : [
        		{
        			"id": 1,
        			"title": "넘 쉬움",
        			"body": "솔직히 나 혼자 해도 가능"
        			"createdAt": "LoaclDateTime",
        			"userId": 1,
        			"roomId": 3
        		},
        		...
        	]
        }
        ```

    4. DELETE /timelines/{timelineId}
    5. (확장시) GET /timelines

- 기능 확장
  1.  댓글
  2.  좋아요
  3.  해쉬태그
  4.  공유