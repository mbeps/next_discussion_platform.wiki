```mermaid
graph TD
    subgraph Client_Side ["Client Side (Next.js)"]
        User(("User"))
        UI["UI Components<br>(Chakra UI)"]
        State["Global State<br>(Jotai Atoms)"]
        Hooks["React Hooks<br>(react-firebase-hooks)"]
        SDK["Firebase Client SDK"]

        User --> UI
        UI <--> State
        UI --> Hooks
        Hooks --> SDK
    end

    subgraph Firebase_Services ["Firebase Backend (Serverless)"]
        Auth["Firebase Authentication<br>(Google, GitHub, Email)"]
        Storage["Firebase Storage<br>(Images)"]
        Functions["Cloud Functions<br>(Triggers)"]
        
        subgraph Database ["Cloud Firestore (NoSQL)"]
            UsersCol[("Users Collection")]
            CommCol[("Communities Collection")]
            PostsCol[("Posts Collection")]
            CommentsCol[("Comments Collection")]
            
            UsersCol -.->|"Sub-collection"| Snippets["Community Snippets"]
            UsersCol -.->|"Sub-collection"| Votes["Post Votes"]
        end
    end

    %% Client Interactions
    SDK -->|"Sign In / Sign Up"| Auth
    SDK -->|"Read / Write Data"| Database
    SDK -->|"Upload Images"| Storage

    %% Backend Automation (Triggers)
    Auth --"onCreate (User Created)"--> Functions
    Auth --"onDelete (User Deleted)"--> Functions
    
    Functions --"Create User Doc"--> UsersCol
    Functions --"Delete User Doc"--> UsersCol
    
    %% Specific Data Interactions
    SDK --"Fetch Feed"--> PostsCol
    SDK --"Join Community"--> Snippets
```