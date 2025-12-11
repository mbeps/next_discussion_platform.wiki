# **1. Authentication Architecture**

The application implements a **Serverless Authentication** model using **Firebase Authentication**. It decouples the identity management from the application logic while maintaining synchronization with the database via Cloud Functions.

## **1.1. Client-Side Implementation**
* **SDK & Hooks:** The frontend utilizes the Firebase Web SDK (`firebase/auth`) wrapped by `react-firebase-hooks`. This library provides reactive hooks (`useSignInWithEmailAndPassword`, `useSignInWithGoogle`, etc.) that automatically handle the authentication state lifecycle, loading states, and error handling.
* **Global State Management:** The visibility and view state (Login vs. Signup vs. ResetPassword) of the authentication modal are managed using **Jotai** atoms (`authModalAtom`). This allows the authentication flow to be triggered from anywhere in the application (e.g., Navbar, unexpected 401 errors) without prop drilling.
* **Identity Providers:**
    * **Email/Password:** Custom forms for Login and Signup with client-side validation.
    * **OAuth:** Integration with **Google** and **GitHub** providers.
    * **Persistence:** The `initializeApp` configuration ensures the auth state persists across sessions/reloads.

## **1.2. Backend Synchronization (The "Shadow User" Pattern)**
A critical architectural pattern used here is the creation of a "Shadow User" document in Firestore. Since Firebase Authentication is a separate service from Firestore, the app needs a way to store application-specific user data (like community memberships).

* **Trigger:** A Firebase Cloud Function (`createUserDocument`) is subscribed to the `functions.auth.user().onCreate` event.
* **Action:** When a new user registers (via any provider), this function automatically creates a corresponding document in the `users` collection in Firestore. This ensures that every authenticated identity has a queryable database record.
* **Cleanup:** Conversely, a `deleteUserDocument` function listens to the `onDelete` event to clean up the Firestore record when an account is removed, preventing orphaned data.

---

# **2. Database Architecture (Firestore)**

The database utilizes **Google Cloud Firestore**, a NoSQL document database. The schema is designed with **denormalization** to optimize for read-heavy operations (e.g., rendering a user's feed or sidebar) rather than write-heavy operations.

## **2.1. Top-Level Collections**

### **`users` Collection**
Stores application-specific user profiles.
* **Document ID:** `uid` (Matches Firebase Auth UID)
* **Fields:**
    * `email`: String
    * `displayName`: String (or null)
    * `providerData`: Array (Auth provider metadata)
* **Sub-collections:**
    * `communitySnippets`: **[Key Optimization]** Contains lightweight summaries of communities the user has joined. This allows the frontend to render the "My Communities" menu without querying the heavy `communities` collection or joining data.
    * `postVotes`: Tracks the user's voting history to ensure they cannot vote on the same post twice and to highlight their previous votes in the UI.

### **`communities` Collection**
Stores metadata for the discussion forums (communities).
* **Document ID:** `communityId` (Unique string, e.g., "reactjs")
* **Fields:**
    * `creatorId`: String (UID of the user who created it)
    * `numberOfMembers`: Number (Counter for popularity)
    * `privacyType`: Enum (`"public" | "restricted" | "private"`)
    * `createdAt`: Timestamp
    * `imageURL`: String (Optional URL to Firebase Storage)
    * `adminIds`: Array of Strings (UIDs of moderators)

### **`posts` Collection**
Stores the main content items.
* **Document ID:** Auto-generated
* **Fields:**
    * `communityId`: String (Foreign Key to `communities`)
    * `creatorId`: String (Foreign Key to `users`)
    * `title`: String
    * `body`: String (HTML/Markdown content)
    * `voteStatus`: Number (Net score of upvotes minus downvotes)
    * `numberOfComments`: Number (Denormalized counter to avoid counting comment docs on every read)
    * `imageURL`: String (Optional)
    * `createTime`: Timestamp

### **`comments` Collection**
Stores discussions on posts.
* **Document ID:** Auto-generated
* **Fields:**
    * `postId`: String (Foreign Key to `posts`)
    * `communityId`: String
    * `parentId`: String (Optional, for nested replies)
    * `text`: String
    * `depth`: Number (Used to control indentation/nesting level in the UI)

## **2.2. Entity Relationships & Schema Diagram**

Unlike SQL, relationships here are handled via direct ID references and data duplication (snippets).

**1. User ↔ Community (Many-to-Many)**
* Managed via the `users/{uid}/communitySnippets` sub-collection.
* Snippet Schema: `{ communityId, isModerator, imageURL }`.

**2. User ↔ Post (Voting)**
* Managed via the `users/{uid}/postVotes` sub-collection.
* Vote Schema: `{ postId, voteValue }` (+1 or -1).

**3. Post ↔ Comment (One-to-Many)**
* Comments contain `postId` to link back to the parent post.
* Comments are stored in a root-level collection rather than a sub-collection of posts, allowing for easier "Get all comments by user" queries.

**4. Saved Posts (User Bookmarks)**
* References to posts saved by users are stored in `savedPosts` sub-collections. The backend includes a trigger `deleteSavedPost` that uses a collection group query to delete these bookmarks if the original post is deleted, ensuring referential integrity.

---

# **3. Diagram**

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