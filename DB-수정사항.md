---
현재 수정 필요한 테이블 (11.16.토)
---
* `Categories`: tab_name 필드 삭제(category_name과 중복)
* `Challenges`: period 정보 담는 필드 추가 필요
* `ChallengeMembers`: (1) end_date 필드가 Challenges DB의 period 필드 참조해야함 (2) reported_count 정보나, status 정보도 있기 때문에 좀더 직관적인 ChallengeParticipation 으로 테이블명 재수정 필요
* `Rewards`: ChallengeMembers DB의 status 값이 "완료" 일때만 데이터를 담아야하는건데 현재 DB 관계와 구조에서 이를 백엔드로 구현하면 지금 설계가 문제가 없는지 점검해야함
* `Likes`: 게시글 좋아요는 Posts DB에 like "필드"를 추가하고, 댓글 좋아요는 front에서 구현하면 될거라고 생각해서 Like 테이블을 날려도 될거라 생각했는데 그러면 유저가 앱을 껐다 켰을 때 댓글의 Like 데이터는 어디에 어떻게 저장해야하는가..? 그럼 Like 테이블이 필요한것이 아닌가? 라는 의문점


***

* `이전 변경사항(DB 공통)`: 초기에 각 테이블에 해당하는 PK id는 테이블명_id (e.g. Posts DB의 id 컬럼은 post_id) 로 설정했으나 규모나 테이블수가 많지 않아, 각 테이블의 PK id는 "id"로 일괄 적용


---
수정한 테이블 (11.18.월)
---
* `Rewards`: 유저가 동일한 챌린지를 재참여한 경우를 고려하여, reward_count 필드 추가
* `Likes`: 테이블 복구
* `ChallengeParticipation`: completed 필드의 필요성 -> status 필드와 중복이라 삭제
* `Reports `, `Likes` : (1) target_type 필드가 있는 테이블의 경우 데이터타입을 string이 아닌 char로 ('P' 이런식으로) (2) target_type, target_id를 unique로 묶기
* `Posts`, `Comments`, `BalanceVotes`: 삭제 기능을 위해 `isShow`(bool) 필드 추가 (default value: true)
* `Challenges`: `status` 필드 추가(향후 챌린지 종료나 새로운 챌린지 등 이벤트성 챌린지 고려)
* `Posts`, `Comments`: `likeTotal` 필드 추가
* `Reports`: report_type 필드 추가, 아래와 같은 형식으로 변경
<img width="343" alt="image" src="https://github.com/user-attachments/assets/043bfa93-4325-4ba3-bdb4-aa38c3886608">

---
추가 수정 (11.18.월)
---
* `Reports`: 에서 TINYINT 타입 안먹어서 SMALLINT 타입으로 변경