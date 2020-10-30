  * 마일스톤
    * 리스트
      * request uri: `GET /api/milestones`
      * response:
      ```js
      [
        { 
          num, 
          title, 
          dueDate, 
          description, 
          openedIssues,
          closedIssues
        },
        ...
      ]
      ```
    * 추가
      * request uri: `POST /api/milestones`
      * request data: `{ title, dueDate, description }`
      * response: `{ success }`
    * 삭제
      * request uri: `DELETE /api/milestones/:num`
      * response: `{ success }`
    * 수정
      * request uri: `PUT /api/milestones/:num`
      * request data: `{ title, dueDate, description }`
      * response: `{ success }`


