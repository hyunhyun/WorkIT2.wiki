## API 설계
***


#### 로그인 기능

url | Method |description|
----|---- |---- |
/auth/login|POST| 로그인 확인
/auth/login|GET|로그인 페이지로 이동
/auth/logout|POST| 회원가입
/auth/checkID|GET|아이디 중복확인

##### 회원 관리 기능
url | Method |description|
----|---- |---- |
/member|GET|회원 검색 자동완성 시 해당 검색내용을 포함하는 회원아이디 리스트를 반환
/member/{memberID}|DELETE|해당 memberID 회원탈퇴

#### Board 페이지
url | Method |description|
----|---- |---- |
/board|GET|회원이 속한 팀들이 보여지는 Board 페이지로 이동
/board|POST|애애 어디서 쓰이는걸까 모르겟네

#### Team 관리
url | Method |description|
----|---- |---- |
/team|POST|team 추가
/team|PUT|team 이름 수정
/team/{teamID}|DELETE|team 삭제

#### TeamMember 관리
url | Method |description|
----|---- |---- |
/team/member|POST|teamMember 추가
/team/member/auto|GET|teamMember 자동완성 검색


#### MainPage
url | Method |description|
----|---- |---- |
/main|GET|main 페이지로 이동

#### Topic 관리
url | Method |description|
----|---- |---- |
/topic|POST|team에 해당하는 topic 추가
/topic|PUT|topic 이름 수정
/topic|DELETE|topic 삭제


#### Memo 관리
url | Method |description|
----|---- |---- |
/memo|POST|memo 추가
/memo/{memoID}|GET|Memo 조회
/memo/{memoID}|PUTT|Memo 수정
/memo/{memoID}|DELETE|Memo 삭제
/memo/list/{topicID}|GET|topic에 해당하는 memo들 조회
/memo/myList/{memberID}|GET|회원이 책임자로 있는 memo들 조회
/memo|GET|해당 team에 해당하는 memo 검색 및 자동완성

#### Comment 관리
url | Method |description|
----|---- |---- |
/comment/{memoID}|POST|comment 추가
/comment/{commentID}|PUT|comment 수정
/comment/list/{memoID}|GET|해당 Memo 댓글들 가져오기
/comment/{commentID}|DELETE|comment 삭제

#### File 관리
url | Method |description|
----|---- |---- |
/fileUpload|POST|파일 업로드
/file/{fileID}|DELETE|파일 삭제
