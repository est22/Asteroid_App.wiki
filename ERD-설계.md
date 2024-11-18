<!-- Mermaid Diagram Start -->

```mermaid
erDiagram
    User {
        int id PK
        string email
        string password
        string nickname
        string profile_picture
        string motto
        datetime created_at
        int reported_count
    }
    Report {
        int id PK
        string report_target_type 
        int reported_target_id
        int user_id FK 
        datetime created_at 
        string report_reason 

        %% report_target_type : either 'post' or 'user'
        %% reported_target_id : ID from either User or Post table
        %% user_id : ID of the user who reported
        %% created_at : Reported date/time
        %% report_reason : Reason for the report
     %% Unique constraint: report_target_type, reported_target_id
        

    }

    Post {
        int id PK
        string title
        string content
        datetime created_at
        int category_id FK
        int user_id FK
        string image

        %% Unique constraint: user_id, title, and content must be unique together
    }

    Like {
      int id PK
      int user_id FK
      string target_type 
      int target_id
     %% Unique constraint: target_type, target_id
    }


    BalanceVote {
        int id PK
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
        int id PK
        string content
        datetime created_at
        int user_id FK
        int post_id FK
        int parent_comment_id FK
        int likes
    }

    Challenge {
        int id PK
        int period
        string name
        string description
        string reward_name
        string reward_image_url
        datetime created_at
    }

    ChallengeParticipation {
        int id PK
        int user_id FK
        int challenge_id FK
        string status
        datetime start_date
        datetime end_date
        boolean completed
        int challenge_reported_count
    }

    Reward {
        int id PK
        int challenge_id FK
        int user_id FK
        int reward_count
 
    }

    Message {
        int id PK
        string content
        datetime sent_at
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
 
