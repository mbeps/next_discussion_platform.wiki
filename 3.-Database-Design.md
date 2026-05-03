The app uses Google Cloud Firestore. This is a NoSQL document database. It does not use strict "tables". Instead, it uses **collections** (like folders) and **documents** (like files).

Data is often duplicated ("denormalised"). This makes reading data very fast for the user. For example, user details are copied into posts so we don't need to fetch the user profile every time we show a post.

# **1. Users Collection**

**Path:** `users/{uid}`

This collection stores the profile for each signed-in user. It is created automatically by a Cloud Function when a user signs up.

**Fields:**

  * `uid` (String): The unique ID from Firebase Authentication.
  * `email` (String): The user's email address.
  * `displayName` (String): The user's public name.
  * `providerData` (Array): Info about how they logged in (Google, Email, etc.).

**Sub-collections:**

  * **`communitySnippets`**

      * **Path:** `users/{uid}/communitySnippets/{communityId}`
      * **Purpose:** This allows the app to quickly show the "My Communities" menu. Instead of searching all communities to find where a user is a member, the app just reads this small list.
      * **Fields:**
          * `communityId` (String): Links to the main community document.
          * `isModerator` (Boolean): Tells the UI if it should show mod tools.
          * `imageURL` (String): The icon to show in the menu.

  * **`postVotes`**

      * **Path:** `users/{uid}/postVotes/{postId}`
      * **Purpose:** Tracks which posts the user has voted on. This prevents a user from voting twice on the same post. It also allows the UI to show an orange "up arrow" if they have already upvoted.
      * **Fields:**
          * `postId` (String): The ID of the post.
          * `voteValue` (Number): `1` for upvote, `-1` for downvote.

-----

# **2. Communities Collection**

**Path:** `communities/{communityId}`

This stores the public data for each forum (comunities).

**Fields:**

  * `id` (String): The unique name of the community (e.g., "reactjs").
  * `creatorId` (String): The UID of the user who made it.
  * `numberOfMembers` (Number): A count of joined users. This is updated explicitly when users join/leave.
  * `privacyType` (String): Controls who can see the content (`public`, `restricted`, `private`).
  * `createdAt` (Timestamp): When it was made.
  * `imageURL` (String): Link to the community icon in Firebase Storage.
  * `adminIds` (Array): A list of UIDs for moderators. This checks permissions for editing community settings.

-----

# **3. Posts Collection**

**Path:** `posts/{postId}`

This stores all posts created by users.

**Fields:**

  * `communityId` (String): Links this post to a specific community.
  * `creatorId` (String): The author's UID.
  * `creatorUsername` (String): The author's name. This is stored here so we can display it without fetching the User document.
  * `title` (String): The headline.
  * `body` (String): The main text content.
  * `numberOfComments` (Number): A simple counter. The app reads this number instead of counting all comment documents.
  * `voteStatus` (Number): The total score (Upvotes minus Downvotes).
  * `imageURL` (String): Optional link if the post is an image.

-----

# **4. Comments Collection**

**Path:** `comments/{commentId}`

This stores discussions on posts. Comments are stored at the top level, not inside posts. This makes it easier to query them.

**Fields:**

  * `postId` (String): Connects the comment to the parent post.
  * `text` (String): The comment content.
  * `creatorDisplayText` (String): The author's username.
  * **`parentId`** (String): The ID of the comment this is replying to. If it is a top-level comment, this is null/undefined.
  * **`depth`** (Number): Used for indentation in the UI.
      * `0`: Top-level comment (no margin).
      * `1`: Reply to a top-level comment (small left margin).
      * `2`: Reply to a reply (larger left margin).
      * This stops the UI from nesting too deeply and breaking the layout.

-----

# **Database Diagram**
## 1. Content & Ownership Diagram

This diagram focuses on **Foreign Keys** (stored as ID strings).

  * **Dashed Arrows (`-.->`)**: Represent a logical link (reference). For example, a `Post` document contains a `creatorId` field that "points" to a specific `User`.
  * **Solid Lines**: Represent hierarchy or strict categorization.

<!-- end list -->

```mermaid
classDiagram
    direction BT
    %% Core Entities
    class User {
        id: uid
    }

    class Community {
        id: communityId
        creatorId: string
    }

    class Post {
        id: postId
        communityId: string
        creatorId: string
    }

    class Comment {
        id: commentId
        postId: string
        creatorId: string
    }

    %% Relationships (References)
    
    %% Users create things (Ownership)
    Community "1" ..> "1" User : created by (creatorId)
    Post "*" ..> "1" User : created by (creatorId)
    Comment "*" ..> "1" User : created by (creatorId)

    %% Content Hierarchy (Organisation)
    Post "*" ..> "1" Community : belongs to (communityId)
    Comment "*" ..> "1" Post : belongs to (postId)
    
    %% Threading
    Comment "1" ..> "0..1" Comment : replies to (parentId)
```

-----

## 2. User Interactions (Joins & Votes)

This diagram highlights the **denormalisation** pattern. In NoSQL, instead of a central "joins" table, we store small "snippets" of data directly inside the user's folder (sub-collection) to make loading their profile faster.

  * **Sub-collections:** These are folders *inside* a User document.
  * **Snippets/Votes:** These are small documents that act as a bridge to the main data.

<!-- end list -->

```mermaid
graph LR
    subgraph User_Document ["User Document (users/{uid})"]
        User((User Profile))
        
        subgraph SubCollections ["Sub-Collections"]
            Snippet["Community Snippet<br>(isMember?)"]
            Vote["Post Vote<br>(+1 / -1)"]
        end
        
        User --- Snippet
        User --- Vote
    end

    subgraph Main_Collections ["Main Data Collections"]
        CommunityDoc["Community Document"]
        PostDoc["Post Document"]
    end

    %% The 'Link' (Dashed Arrows)
    Snippet -.->|"links to<br>(communityId)"| CommunityDoc
    Vote -.->|"links to<br>(postId)"| PostDoc
```

## Key Technical Details

  * **Dashed References:** Since Firestore is not a relational database, these links are just strings (e.g., `creatorId: "user_123"`). The application code (client-side) is responsible for using these IDs to fetch the related data when needed.
  * **Community Snippets:** When a user clicks "Join", the app creates a `CommunitySnippet` inside the user's document. This allows the app to check `if (user.snippet.communityId === currentCommunity.id)` to instantly know if the user is a member, without querying a massive "members" list.