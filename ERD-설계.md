<!-- Mermaid Diagram Start -->

```mermaid
erDiagram
    User {
        int id PK
        string email
        string password
        string nickname
        BLOB profile_picture
        string motto
        int reported_count
        char(1) status
        string device_token
    }
    Report {
        int id PK
        char target_type 
        int target_id
        int target_user_id FK 
        int reporting_user_id FK
        smallint report_type
        string report_reason 

        

        %% target_type : P(post), C(comment), U(user), L(chaLLenge)
        %% target_user_id : ID of the user who got reported
        %% reporting_user_id : ID of the user who reported
        %% report_type: 0 - 9 
        %% report_reason : Reason for the report (when the report_type is 9(others) )
        %% Unique constraint: "target_user_id","target_type", "target_id", "report_type"
        

    }

    Post {
        int id PK
        string title
        string content
        datetime created_at
        int category_id FK
        int user_id FK
        bool isShow
        int likeTotal 

        %% Unique constraint: user_id, title, and content must be unique together
    }

    Like {
      int id PK
      int user_id FK
      char target_type 
      int target_id
     %% Unique constraint: target_type, target_id
    }

    Comment {
        int id PK
        string content
        int user_id FK
        int post_id FK
        int parent_comment_id FK
        bool isShow
        int likeTotal
    }

    BalanceVote {
        int id PK
        string title
        string description
        int user_id FK
        string image1 
        string image2
        int vote1_count
        int vote2_count
        bool isShow
        datetime created_at
    }


    Challenge {
        int id PK
        int period
        string name
        char status
        string description
        string reward_name
        string reward_image_url
    }

    ChallengeParticipation {
        int id PK
        int user_id FK
        int challenge_id FK
        string status
        datetime start_date
        datetime end_date
        int challenge_reported_count
    }

    Reward {
        int id PK
        int challenge_id FK
        int user_id FK
        int reward_count
        int credit
    }

    Message {
        int id PK
        string content
        int sender_user_id FK
        int receiver_user_id FK
        boolean is_read
    }

    Category {
        int id PK
        string category_name
    }


    ChallengeImage {
        int id PK
        string image_url
        int user_id FK
        int challenge_id FK
    }

    PostImage {
        int id PK
        string image_url
        int post_id FK
    }


    %% Relationships
    User ||--o| Post: "creates"
    User ||--o| BalanceVote: "creates"
    User ||--o| Comment: "writes"
    User ||--o| ChallengeParticipation: "participates"
    User ||--o| Reward: "receives"
    User ||--o| ChallengeImage: "uploads"

    Post ||--o| Comment: "has"
    Post ||--o| PostImage: "has"

    Post ||--o| Like: "gets"
    Comment ||--o| Like: "gets"

    Comment ||--o| Report: "is reported"

    Challenge ||--o| ChallengeParticipation: "includes"
    Challenge ||--o| ChallengeImage: "has"
    Challenge ||--|| Reward: "gives"

    Message |o--o| User: "messages"

    Report |o--|| Post: "is reported from"  
    Report |o--|| User: "is reported from"
    Report |o--|| Comment: "is reported from"          

    Category ||--o| Post: "categorizes"
 
