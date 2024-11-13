<!-- Mermaid Diagram Start -->

```mermaid
erDiagram
    User {
        int user_id PK
        string email
        string password
        string nickname
        string profile_picture
        string motto
        datetime created_at
        int reported_count
    }
    Report {
        int report_id PK
        string report_target_type 
        int reported_target_id FK 
        int user_id FK 
        datetime created_at 
        string report_reason 

        %% report_target_type : either 'post' or 'user'
        %% reported_target_id : ID from either User or Post table
        %% user_id : ID of the user who reported
        %% created_at : Reported date/time
        %% report_reason : Reason for the report
        

    }

    Post {
        int post_id PK
        string title
        string content
        datetime created_at
        int category_id FK
        int user_id FK
        string image

        %% Unique constraint: user_id, title, and content must be unique together
    }

    Like {
        int like_id PK
        int user_id FK
        int post_id FK
        int comment_id FK
        %% PRIMARY KEY (user_id, post_id)
        %% 복합 유니크 제약
        %% UNIQUE(user_id, post_id) : 한 유저가 동일한 게시물에 두 번 좋아요를 할 수 없도록
        %% UNIQUE(user_id, comment_id) : 한 유저가 동일한 댓글에 두 번 좋아요를 할 수 없도록

    }
    VSBalanceVote {
        int vote_id PK
        string title
        string description
        datetime created_at
        int user_id FK
        string image1 
        string image2
        int vote1_count
        int vote2_count
    }

    Comment {
        int comment_id PK
        string content
        datetime created_at
        int user_id FK
        int post_id FK
        int parent_comment_id FK
        int likes
    }

    Challenge {
        int challenge_id PK
        string name
        string description
        string reward_name
        string reward_image_url
        datetime created_at
    }

    ChallengeParticipation {
        int participation_id PK
        int user_id FK
        int challenge_id FK
        string status
        datetime start_date
        datetime end_date
        boolean completed
        int challenge_reported_count
    }

    Reward {
        int reward_id PK
        int challenge_id FK
        int user_id FK
    }

    Message {
        int message_id PK
        string content
        datetime sent_at
        int sender_user_id FK
        int receiver_user_id FK
        boolean is_read
    }

    Category {
        int category_id PK
        string category_name
        string tab_name  
    }


    ChallengeImage {
        int image_id PK
        string image_url
        int user_id FK
        int challenge_id FK
    }

    PostImage {
        int image_id PK
        string image_url
        int post_id FK
    }


    %% Relationships
    User ||--o| Post: "creates"
    User ||--o| VSBalanceVote: "creates"
    User ||--o| Comment: "writes"
    User ||--o| ChallengeParticipation: "participates"
    User ||--o| Reward: "receives"
    User ||--o| ChallengeImage: "uploads"

    Post ||--o| Comment: "has"
    Post ||--o| Like: "receives"
    Post ||--o| PostImage: "has"

    Comment ||--o| Like: "receives"
    Comment ||--o| Report: "is reported"

    Challenge ||--o| ChallengeParticipation: "includes"
    Challenge ||--o| ChallengeImage: "has"
    Challenge ||--|| Reward: "gives"

    Message |o--o| User: "messages"

    Report |o--|| Post: "is reported from"  
    Report |o--|| User: "is reported from"          

    Category ||--o| Post: "categorizes"
 
