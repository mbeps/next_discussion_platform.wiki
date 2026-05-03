# Platform Overview

## Architectural Role of Firebase

This project uses Firebase as its backend-as-a-service layer, providing authentication, a document database, file storage, and server-side event processing. The application itself is a Next.js app deployed on Vercel; Firebase is never used for hosting or static asset delivery.

The platform consumes Firebase through two distinct SDKs with different trust levels and execution environments:

**Client SDK** — used exclusively in the browser. It operates under the identity of the currently authenticated user and is subject to Firebase Security Rules. A singleton guard ensures the SDK is initialised only once, which is necessary to prevent duplicate app instances under Next.js's module system. All SDK configuration is injected at build time via `NEXT_PUBLIC_` environment variables.

**Admin SDK** — used exclusively inside Cloud Functions, running on Google's server-side infrastructure. It carries full administrative privileges, bypasses Security Rules entirely, and is never exposed to the browser or any client environment. This privilege level is appropriate for operations such as cascading deletes and user document provisioning, which must not be restricted by per-user rules.

## Client State Architecture

Authentication identity is surfaced in the browser via the `react-firebase-hooks` `useAuthState` hook, consumed directly in components to react to Auth state changes. Firebase identity signals are **not** managed through Jotai atoms.

The five Jotai atoms manage UI state and application-level data:

| Atom | Concern |
|---|---|
| `authModalAtom` | Controls the active view (sign-in, sign-up, reset) within the authentication modal |
| `communitiesAtom` | Holds the list of communities the signed-in user has joined |
| `directoryMenuAtom` | Controls the open/closed state and item list of the navigation directory menu |
| `postsAtom` | Holds the post feed currently rendered and the user's vote records |
| `savedPostsAtom` | Holds the current user's saved post records |

##  System Architecture

```mermaid
graph LR
    A["Browser / Next.js on Vercel"] -->|"Client SDK"| B["Firebase Auth"]
    B -->|"issues JWT"| A
    A -->|"Client SDK + JWT"| C["Cloud Firestore"]
    A -->|"Client SDK + JWT"| D["Firebase Storage"]
    B -->|"auth.onCreate trigger"| E["Cloud Functions (1st-gen)"]
    C -->|"document.onDelete trigger"| E
    E -->|"Admin SDK write-back"| C
```

# Firebase Services

## Services Overview

| Service | Role | SDK Access |
|---|---|---|
| Firebase Auth | Identity provider — issues JWTs for all authenticated requests | Client SDK (browser); triggers Admin SDK (functions) |
| Cloud Firestore | Primary document database — all structured application data | Client SDK (browser); Admin SDK (functions) |
| Firebase Storage | Binary object store — community icons and user avatars | Client SDK (browser) |
| Cloud Functions (1st-gen) | Server-side event processors — user lifecycle and post deletion | Admin SDK only |

## Authentication and Data Flow

Firebase Auth issues a signed JWT to the browser upon successful authentication. This credential is then attached automatically by the client SDK to every subsequent request made to Firestore and Storage. Neither Firestore nor Storage trusts the browser unconditionally — each service independently evaluates the JWT against its own Security Rules before granting access.

Auth does **not** act as a proxy or gateway through which Firestore and Storage requests are routed. The browser communicates directly with each service over separate connections.

Cloud Functions are triggered by server-side events from Auth (user creation) and Firestore (document deletion). They do not participate in the synchronous request path between the browser and Firestore or Storage.

```mermaid
sequenceDiagram
    participant B as Browser
    participant A as Firebase Auth
    participant F as Cloud Firestore
    participant S as Firebase Storage
    participant CF as Cloud Functions

    B->>A: Sign in (email/password or OAuth)
    A-->>B: Issues signed JWT
    B->>F: Read/write request + JWT credential
    F->>F: Evaluates Security Rules against JWT
    F-->>B: Response
    B->>S: Upload/download request + JWT credential
    S->>S: Evaluates Storage Rules against JWT
    S-->>B: Response
    A-->>CF: auth.onCreate trigger (new user)
    F-->>CF: document.onDelete trigger (post deleted)
    CF->>F: Admin SDK write-back
```

# Data Model

## Entity Relationship

```mermaid
erDiagram
    USERS {
        string uid
        string email
        string displayName
        string photoURL
        string phoneNumber
        array providerData
        object metadata
        string providerId
        boolean emailVerified
        boolean disabled
    }
    COMMUNITIES {
        string id
        string creatorId
        string communityName
        string privacyType
        number numberOfMembers
        string imageURL
        timestamp createdAt
    }
    POSTS {
        string id
        string communityId
        string communityImageURL
        string creatorId
        string creatorDisplayName
        string title
        string body
        number numberOfComments
        number voteStatus
        string imageURL
        timestamp createdAt
    }
    COMMENTS {
        string id
        string postId
        string communityId
        string creatorId
        string creatorDisplayName
        string text
        timestamp createdAt
    }
    COMMUNITY_SNIPPETS {
        string communityId
        string communityName
        string communityImageURL
        boolean isModerator
    }
    POST_VOTES {
        string id
        string postId
        string communityId
        number voteValue
    }
    SAVED_POSTS {
        string id
        string postId
        string communityId
        string postTitle
        string communityImageURL
    }
    USERS ||--o{ COMMUNITY_SNIPPETS : "joins communities"
    USERS ||--o{ POST_VOTES : "votes on posts"
    USERS ||--o{ SAVED_POSTS : "saves posts"
    COMMUNITIES ||--o{ POSTS : "contains"
    POSTS ||--o{ COMMENTS : "has"
    COMMUNITIES ||--o{ COMMUNITY_SNIPPETS : "referenced by"
```

## Root Collections

| Collection | Document ID | Description |
|---|---|---|
| `users` | Firebase Auth UID | Created by the `createUserDocument` Cloud Function on first sign-in; stores the full Firebase Auth UserRecord |
| `communities` | Auto-generated | One document per community; holds all community metadata |
| `posts` | Auto-generated | One document per post; holds content and denormalised community data |
| `comments` | Auto-generated | One document per comment; holds text and denormalised creator data |

## Subcollections

### users/{uid}/communitySnippets

Denormalised membership records cached under each user document. Each snippet mirrors the data needed to render the directory menu without a full community lookup.

| Field | Type | Description |
|---|---|---|
| `communityId` | string | Primary join key; used for collection-group queries |
| `communityName` | string | Display name of the community |
| `communityImageURL` | string (optional) | Community icon URL |
| `isModerator` | boolean | Whether the user has moderator privileges in this community |

### users/{uid}/postVotes

Records the current user's vote on each post they have interacted with.

| Field | Type | Description |
|---|---|---|
| `id` | string | Vote document ID |
| `postId` | string | The post this vote applies to |
| `communityId` | string | The community the post belongs to |
| `voteValue` | number | `1` for upvote, `-1` for downvote |

### users/{uid}/savedPosts

Records the posts a user has explicitly bookmarked.

| Field | Type | Description |
|---|---|---|
| `id` | string | Saved post document ID |
| `postId` | string | The post that was saved |
| `communityId` | string | The community the post belongs to |
| `postTitle` | string | Denormalised post title for display without a post lookup |
| `communityImageURL` | string (optional) | Denormalised community icon for display |

## Data Relationships

```mermaid
flowchart TD
    U["users/{uid}"] --> CS["communitySnippets subcollection"]
    U --> PV["postVotes subcollection"]
    U --> SP["savedPosts subcollection"]
    COM["communities/{communityId}"] --> P["posts collection"]
    P --> C["comments collection"]
    CS -->|"mirrors"| COM
    PV -->|"references"| P
    SP -->|"references"| P
```

## Denormalisation Strategy

Firestore does not support server-side joins. To avoid multi-document reads on every page render, frequently co-displayed fields are copied into the documents that need them:

| Source | Denormalised into | Fields copied |
|---|---|---|
| `communities` | `posts` | `communityId`, `communityImageURL` |
| `communities` | `communitySnippets` | `communityName`, `communityImageURL` |
| `users` | `posts` | `creatorDisplayName` |
| `users` | `comments` | `creatorDisplayName` |
| `posts` | `savedPosts` | `postTitle`, `communityImageURL` |

The trade-off is that a change to a community's icon or name requires a fan-out update to all affected denormalised copies.

## Composite Indexes

The following composite indexes are required for the query patterns used in this application:

| # | Scope | Collection / Group | Fields | Order | Purpose |
|---|---|---|---|---|---|
| 1 | Collection | `posts` | `communityId`, `createdAt` | ASC / DESC | Community post feed ordered by recency |
| 2 | Collection | `posts` | `communityId`, `voteStatus` | ASC / DESC | Community post feed ordered by vote score |
| 3 | Collection | `comments` | `postId`, `createdAt` | ASC / DESC | Comments for a post ordered by recency |
| 4 | Collection group | `savedPosts` | `postId` | ASC | Required for the Cloud Function that queries all `savedPosts` records across all users when a post is deleted |

# Firebase Storage

## Bucket Structure

```
gs://{project-id}.appspot.com
├── communities/
│   └── {communityId}/
│       └── communityIcon   (image/jpeg or image/png)
└── users/
    └── {uid}/
        └── profilePicture  (image/jpeg or image/png)
```

No versioning or lifecycle policies are configured. Deleted files are permanently removed.

## Upload Pipeline

All image uploads pass through a canvas re-encoding step in the browser before the file is sent to Storage. This normalises the pixel data and enforces a consistent output format.

> **Note:** Canvas re-encoding silently converts GIF images to a static single-frame JPEG. Animated GIFs are not preserved — the animation is permanently destroyed before upload, with no warning presented to the user.

```mermaid
sequenceDiagram
    participant U as User
    participant B as Browser
    participant S as Firebase Storage
    participant F as Cloud Firestore

    U->>B: Selects image file
    B->>B: Draws onto HTML canvas
    B->>B: Encodes canvas as JPEG/PNG blob
    Note over B: GIF animations are silently<br/>converted to static JPEG
    B->>S: Uploads blob (authenticated)
    S-->>B: Returns download URL
    B->>F: Writes download URL to document
```

## URL Denormalisation

Download URLs returned by Storage are permanent public URLs containing a token. They are written directly into Firestore documents immediately after upload, enabling the client to display images without making additional authenticated Storage requests.

```mermaid
flowchart LR
    Upload["Upload completes"] --> URL["Get download URL from Storage"]
    URL --> Write["Write URL to Firestore document"]
    Write --> Display["Client reads URL from Firestore\nand renders image directly"]
```

## Cascading Image Updates

When a community icon is changed, the new download URL must be propagated to all locations where the old URL was denormalised.

The update is performed in two separate, **non-atomic** operations:

1. **Community document update** — An `updateDoc` call writes the new `imageURL` to the `communities/{communityId}` document.
2. **Snippet batch write** — A separate `batch.commit()` call updates the `communityImageURL` field across all matching `communitySnippets` documents belonging to members of that community.

Because these two operations are independent, they are **not atomic**. If the community document update succeeds but the subsequent batch write fails (for example, due to a network interruption or a Firestore batch size limit), the community document will reflect the new icon while all `communitySnippets` documents continue to reference the old URL. There is no rollback mechanism, and this inconsistency can persist indefinitely.

## Known Gaps

| Gap | Impact |
|---|---|
| No client-side file type validation beyond MIME type | Malformed files may be uploaded successfully |
| No maximum file size enforced client-side | Large uploads may fail only at the Storage layer |
| GIF animation is silently destroyed during canvas re-encoding | Users uploading animated GIFs receive no warning and lose the animation permanently |
| Community icon and snippet updates are non-atomic | A partial failure leaves the community document and snippets in an inconsistent state with no recovery path |
| Storage Security Rules not reviewed | Bucket access posture is not verified in this document |

# Authentication

## Supported Providers

| Provider | Type | Notes |
|---|---|---|
| Email / Password | Native | Default provider; supports password reset flow |
| Google OAuth | Federated | Sign-in via Google account; profile data populated from OAuth token |

## Auth vs Firestore Data Split

Firebase Auth maintains a canonical user record for authentication purposes. A separate Firestore document in `users/{uid}` is created by the `createUserDocument` Cloud Function immediately after the user's first successful sign-in.

The Cloud Function uses the Admin SDK to serialise and store the **entire** Firebase Auth `UserRecord` object into the `users/{uid}` document. This includes:

| Field category | Fields stored |
|---|---|
| Core identity | `uid`, `email`, `displayName`, `photoURL` |
| Provider data | `providerData` — an array of provider-specific objects containing identifiers and any linked email addresses or display names from each connected OAuth provider |
| Account metadata | `metadata` — creation time and last sign-in time |
| Account status | `emailVerified`, `disabled`, `phoneNumber`, `providerId` |

> **Privacy concern:** The `providerData` array may contain OAuth provider-specific identifiers (such as Google account subject identifiers) and email addresses that the user may not expect to be stored in the application database. In the current open-rules state, this data is readable by any authenticated caller, exposing the OAuth provider identities of every registered user. See Section 7 for the full security and privacy implications.

The Firestore `users/{uid}` document is used for application-level data (profile customisation, community membership), whilst Firebase Auth remains the authoritative source for credentials and session management. Any profile field updated in the application must be written to Firestore separately; Auth and Firestore are not automatically synchronised.

## Sync Challenges

| Challenge | Description |
|---|---|
| Display name divergence | A user may update their display name in Firestore without updating the Auth record, or vice versa |
| Denormalised stale data | `creatorDisplayName` copied into posts and comments is never automatically updated when a user renames their profile |
| Account deletion | Deleting a Firebase Auth user does not trigger automatic cleanup of the corresponding Firestore `users/{uid}` document or any subcollections |

# Cloud Functions

## Functions Overview

| Function | Trigger | Purpose |
|---|---|---|
| `createUserDocument` | `auth.user().onCreate` | Creates a `users/{uid}` document in Firestore, storing the full Firebase Auth UserRecord |
| `deleteSavedPost` | `firestore.document("posts/{postId}").onDelete` | Removes all `savedPosts` records referencing the deleted post across all users |

## User Lifecycle

```mermaid
sequenceDiagram
    participant U as User
    participant A as Firebase Auth
    participant CF as createUserDocument
    participant F as Cloud Firestore

    U->>A: Completes first sign-in
    A->>A: Creates Auth user record
    A-->>CF: auth.onCreate event (full UserRecord payload)
    CF->>F: Admin SDK: setDoc to users/{uid}<br/>(full UserRecord serialised)
    F-->>CF: Write confirmed
```

## Post Deletion Cascade

```mermaid
sequenceDiagram
    participant C as Client
    participant F as Cloud Firestore
    participant CF as deleteSavedPost

    C->>F: Delete post document
    F->>F: Document deleted
    F-->>CF: document.onDelete event
    CF->>F: collectionGroup("savedPosts")<br/>.where("postId", "==", deletedId)
    F-->>CF: Returns all matched savedPost documents
    CF->>CF: Places ALL documents into a single batch
    CF->>F: batch.commit()
    F-->>CF: Success (only if ≤ 500 documents)
```

## Known Limitations

| Limitation | Description | Severity |
|---|---|---|
| Batch size hard limit | The `deleteSavedPost` function places **all** matched saved-post documents into a single, unguarded batch write. Firestore imposes a hard limit of 500 operations per batch. For any post that has been saved by more than 500 users, this is a **guaranteed hard failure** — the function will throw an error and no saved-post records will be deleted. The deletion cascade is silently incomplete with no retry, compensation, or alerting mechanism. | Critical |
| No idempotency | Re-triggering the function for the same post deletion produces duplicate query-and-delete attempts; already-deleted documents are silently ignored by Firestore, but the function has no guard against double invocation | Low |
| Function generation | Uses 1st-generation Cloud Functions, which have been superseded by 2nd-generation functions offering improved concurrency, longer timeouts, and richer configuration options | Low |

# Security and Privacy

## Current Security Posture

The application does not deploy custom Firestore or Storage Security Rules specific to its data model. Both services are operating under default or open rules, meaning any authenticated user can read and write any document in Firestore and any file in Storage. This posture is appropriate for rapid development but is unsuitable for production.

## Role Model

```mermaid
flowchart TD
    A["Unauthenticated User"] -->|"Blocked"| F["Firestore / Storage"]
    B["Authenticated User"] -->|"Read/write any document\n(no ownership checks)"| F
    C["Community Moderator"] -->|"No additional rule enforcement\ncurrently in place"| F
    D["Cloud Functions (Admin SDK)"] -->|"Full access — bypasses all rules"| F
```

## Privacy Model

| Data Category | Location | Current Access | Expected Access |
|---|---|---|---|
| Auth credentials (passwords, tokens) | Firebase Auth — never stored in Firestore | Auth-internal only | Correct — never exposed |
| User profile (display name, photo) | `users/{uid}` | Any authenticated user | Owner only for writes; appropriately scoped reads |
| OAuth provider data (`providerData`) | `users/{uid}` | Any authenticated user | Should not be stored in an open database |
| Community membership | `users/{uid}/communitySnippets` | Any authenticated user | Owner only |
| Vote history | `users/{uid}/postVotes` | Any authenticated user | Owner only |
| Saved posts | `users/{uid}/savedPosts` | Any authenticated user | Owner only |

## Security and Privacy Gaps

| # | Gap | Description | Severity |
|---|---|---|---|
| 1 | Open read/write rules | Any authenticated user can read or overwrite any other user's Firestore documents or Storage files without restriction | Critical |
| 2 | Full Auth UserRecord stored in open database | The `createUserDocument` Cloud Function serialises the entire Firebase Auth `UserRecord` — including the `providerData` array — into `users/{uid}`. In the current open-rules state, this data is readable by any authenticated caller, exposing OAuth provider identifiers and linked email addresses for every registered user | Critical |
| 3 | No moderator-level rule enforcement | Community moderator status is stored in the `isModerator` field on `communitySnippets`, but no Security Rules use this field to restrict destructive actions within communities | High |
| 4 | Storage bucket access posture not verified | Storage Security Rules have not been reviewed; overly permissive rules may allow unauthenticated downloads or cross-user overwrites | High |
| 5 | No rate limiting on writes | Authenticated users can write to Firestore and Storage at the full quota rate; no per-user throttling is in place | Medium |

## Recommended Controls

| Control | Description | Priority |
|---|---|---|
| Restrict Firestore reads to document owners | Apply path-based ownership checks so that subcollection documents under `users/{uid}` can only be read by the owning user | Critical |
| Restrict write access to `users/{uid}` to the owning user | Write access to `users/{uid}` documents and all subcollections (including `communitySnippets`) must be limited to the authenticated user whose UID matches the document path. Without this restriction, any authenticated caller can overwrite another user's profile or inject arbitrary data into their community snippet sub-documents, potentially escalating their own moderator permissions. | Critical |
| Restrict `providerData` exposure | Do not store the full `UserRecord` in Firestore. Extract only the application-specific fields required (such as `uid`, `displayName`, and `photoURL`). If `providerData` must be retained for any reason, store it in a field readable only by the document owner or in a separate, appropriately restricted collection. | Critical |
| Implement chunked batch deletes in `deleteSavedPost` | Replace the single unguarded batch with a chunked loop that processes at most 500 documents per batch and continues until all records are deleted, preventing guaranteed failures on popular posts | Critical |
| Apply Storage Rules per user | Restrict uploads under `users/{uid}/` to the owning user; restrict community icon uploads to verified community moderators | High |
| Enforce moderator rules in Firestore | Read the `isModerator` field from `communitySnippets` in Security Rules to gate destructive community-level write operations | High |

# References

1. Firebase Web Setup — https://firebase.google.com/docs/web/setup
2. Cloud Firestore Data Model — https://firebase.google.com/docs/firestore/data-model
3. Structuring Firestore Data — https://firebase.google.com/docs/firestore/manage-data/structure-data
4. Firestore Queries — https://firebase.google.com/docs/firestore/query-data/queries
5. Firestore Composite Indexes — https://firebase.google.com/docs/firestore/query-data/indexing
6. Firebase Storage — Upload Files — https://firebase.google.com/docs/storage/web/upload-files
7. Firebase Storage — Download Files — https://firebase.google.com/docs/storage/web/download-files
8. Firebase Storage Security Rules — https://firebase.google.com/docs/storage/security/get-started
9. Firebase Authentication (Web) — https://firebase.google.com/docs/auth/web/start
10. Firebase Auth User Lifecycle Triggers — https://firebase.google.com/docs/functions/auth-events
11. Cloud Functions Firestore Triggers — https://firebase.google.com/docs/functions/firestore-events
12. Firestore Security Rules Overview — https://firebase.google.com/docs/firestore/security/get-started
13. Firestore Security Rule Conditions — https://firebase.google.com/docs/firestore/security/rules-conditions
14. Firebase Admin SDK — https://firebase.google.com/docs/admin/setup
15. Firestore Batch Writes — https://firebase.google.com/docs/firestore/manage-data/transactions
