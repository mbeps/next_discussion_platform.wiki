# Introduction

Circus is a Reddit-style community discussion platform that allows users to create communities, publish text and image posts, vote on content, write threaded comments, save posts for later, and search across the platform. Its technical philosophy is server-first: pages are rendered by Next.js server components that read directly from Firestore at request time, delivering fully-formed HTML to the browser before any client-side JavaScript runs. A lightweight layer of atomic client state, managed by Jotai, then bootstraps interactivity on top of that foundation — keeping the client bundle lean whilst preserving a responsive, reactive user experience. Firebase underpins the entire backend, providing authentication, document storage, file storage, and serverless functions. This document provides a unified overview of the platform's architecture, design decisions, and data model. Dedicated wikis cover the [Jotai Store Architecture](Jotai-Store-Architecture.md) and [User, Community & Admin](User-Community-Admin.md) concerns in greater depth.


# Technology Stack

Circus is built on a deliberately narrow set of modern, well-supported technologies, each chosen for a clear purpose.

**Next.js 16** with the App Router provides the application shell, routing, and server-side rendering. TypeScript is used throughout — in application code, schema definitions, and tests — enforcing type safety across both client and server boundaries.

**Firebase** (Firestore, Authentication, Storage, and Cloud Functions) serves as the platform's backend. Firestore is a NoSQL document database that underpins all persistent state. Firebase Authentication manages identity, and a Cloud Function creates a corresponding Firestore user profile on every new sign-up.

**Jotai v2** provides atomic client state. The application uses exactly five atoms, each with a tightly scoped responsibility. Atoms act as a reactive UI cache over the Firebase source of truth rather than as a general-purpose state store.

**Chakra UI v3**, built on top of Ark UI and Zag.js state machines, provides the component library. Emotion handles CSS-in-JS styling, and Framer Motion handles animations.

**React Hook Form** with **Zod** handles form state and validation. **Vitest** is used for unit and integration testing.

```mermaid
graph TD
    subgraph Browser["Browser Layer"]
        UI["Chakra UI v3 · Emotion · Framer Motion"]
    end
    subgraph ClientLayer["React Client Layer"]
        State["Jotai Atoms · Hooks · Event Handlers"]
    end
    subgraph AppRouter["Next.js App Router"]
        SC["Server Components · Client Components · Layouts"]
    end
    subgraph FirebaseLayer["Firebase Platform"]
        FB["Firestore · Auth · Storage · Cloud Functions"]
    end

    Browser -->|"interactions & mutations"| ClientLayer
    ClientLayer -->|"optimistic updates / SDK calls"| AppRouter
    AppRouter -->|"server-side reads"| FirebaseLayer
    FirebaseLayer -->|"documents & auth tokens"| AppRouter
    AppRouter -->|"RSC payload + hydrated HTML"| Browser
```


# High-Level Architecture

## Hybrid Server and Client Rendering

Circus exploits the Next.js App Router's hybrid rendering model deliberately. Route pages are server components by default: when a request arrives, the server reads the relevant Firestore documents directly — without an HTTP round-trip through a separate API — and serialises them into the React Server Component (RSC) payload. Client components receive this data as plain props and hydrate immediately with meaningful content, rather than rendering a loading state and then fetching.

This approach keeps initial page loads fast, improves SEO, and ensures that the data a user sees on first paint is consistent with what was in Firestore at request time.

## Provider Tree and Application Bootstrap

The root layout wraps the entire application in a layered provider tree. Jotai's `JotaiProvider` sits at the outermost boundary, giving all descendent client components access to the atom store. Inside it, `EmotionRegistry` and `ChakraProvider` establish the styling and component contexts, followed by a `ColorModeProvider`. The innermost persistent layer is `Layout`, which renders the `Navbar` and, critically, a headless component called `GlobalHooks`.

`GlobalHooks` has no visible output — its sole responsibility is to run on mount, read the authenticated user's community memberships and saved posts from Firestore, and write them into the appropriate Jotai atoms. This is the bootstrap handshake between the Firebase source of truth and the in-memory reactive cache. From that point forward, the UI can derive community membership status, saved-post state, and directory listings from atoms synchronously, without additional Firestore reads on every interaction.

## Authentication as a First-Class Concern

Firebase Authentication drives both UI gating and data scoping. Guest users see a public feed and can browse communities; most write operations intercept the action and display an authentication modal before proceeding. Once authenticated, the application scopes community snippets, post votes, and saved posts to the signed-in user's Firestore subcollections. On sign-out, all five Jotai atoms are reset to their default values, ensuring no cross-session data leakage.

```mermaid
sequenceDiagram
    participant B as Browser
    participant N as Next.js Server
    participant F as Firestore
    participant C as Client Hydration
    participant J as Jotai

    B->>N: HTTP request
    N->>F: Server-side Firestore read
    F-->>N: Document data
    N-->>B: RSC payload + HTML shell
    B->>C: Hydration
    C->>J: Bootstrap atoms (community snippets, saved posts)
    J-->>C: Reactive state initialised
    C-->>B: Fully rendered page
```


# Data Model

Circus stores all persistent state in Firestore using a flat-plus-subcollection pattern that balances query simplicity with per-user data isolation.

## User Identity and Profile

Firebase Authentication is the authoritative source of user identity — it holds credentials and issues tokens. On sign-up, a Cloud Function creates a corresponding document in the top-level `users` collection, storing the display name, email, photo URL, and authentication provider. All user-specific subcollections (community snippets, post votes, saved posts) hang beneath this document.

## Communities

A community is the top-level organising entity. Each community document records its name, creator, current member count, privacy type (public, restricted, or private), and an optional image. When a user joins a community, a lightweight `CommunitySnippet` document is written into their personal subcollection — acting as a denormalised cache that allows the application to display the user's community list without querying every community document individually. An `adminIds` array on the community document controls elevated permissions.

## Posts, Votes, and Comments

Posts belong to a community and a creator. Vote aggregation is stored directly on the post document as a running `voteStatus` integer, avoiding the need to count individual vote documents on every read. Individual votes are recorded in a per-user `postVotes` subcollection, which prevents double-voting and enables efficient retrieval of a user's voting history for a given set of posts.

Comments are stored in a single top-level collection filtered by `postId`. Threading is implemented to a maximum depth of two: top-level comments have a `null` `parentId` and a depth of `0`; replies carry the parent comment's ID and a depth of `1`. This flat structure keeps Firestore queries simple while supporting the visual thread hierarchy.

Saved posts are per-user snapshots of post data, written at the point of saving. This means saved posts remain readable even if the original post is later deleted.

```mermaid
erDiagram
    USER {
        string uid
        string email
        string displayName
        string photoURL
        string providerId
    }
    COMMUNITY {
        string communityId
        string name
        string creatorId
        int numberOfMembers
        string privacyType
        string imageURL
        array adminIds
    }
    POST {
        string postId
        string communityId
        string creatorId
        string title
        string body
        string imageURL
        int voteStatus
        int numberOfComments
        timestamp createTime
    }
    COMMENT {
        string commentId
        string postId
        string creatorId
        string parentId
        int depth
        string text
        timestamp createTime
    }
    POSTVOTE {
        string voteId
        string postId
        int voteValue
    }
    SAVEDPOST {
        string postId
        string title
        string communityId
        string creatorDisplayName
    }
    COMMUNITYSNIPPET {
        string communityId
        string imageURL
        bool isAdmin
    }

    USER ||--o{ COMMUNITY : "creates"
    USER ||--o{ POST : "creates"
    USER ||--o{ COMMENT : "writes"
    USER ||--o{ POSTVOTE : "casts"
    USER ||--o{ SAVEDPOST : "saves"
    USER ||--o{ COMMUNITYSNIPPET : "holds"
    COMMUNITY ||--o{ POST : "contains"
    COMMUNITY ||--o{ COMMUNITYSNIPPET : "referenced by"
    POST ||--o{ COMMENT : "has"
    POST ||--o{ POSTVOTE : "receives"
    POST ||--o{ SAVEDPOST : "captured in"
    COMMENT }o--o| COMMENT : "replies to"
```


# Authentication

Circus uses Firebase Authentication with three identity providers: email/password, Google OAuth, and GitHub OAuth. All authentication flows are surfaced through a single **AuthModal**, which renders one of three views — Sign In, Sign Up, or Password Reset — controlled by `authModalStateAtom`. Switching between views updates this atom; no separate components are mounted.

## Auth Modal Interception

Any interaction attempted by an unauthenticated user — voting, commenting, saving a post, joining a community, or creating content — is intercepted before execution. The intended action is blocked and the AuthModal opens automatically. This pattern is applied consistently across all interactive components rather than at a route or page level.

## Session Lifecycle

Firebase manages session persistence via browser `localStorage` by default, so users remain authenticated across page reloads without any additional token handling in the application layer.

On successful sign-in, the AuthModal closes and Jotai atoms are populated with user-specific data: community snippets, saved posts, and profile state. On sign-out, all atoms are reset to their defaults and private user data is cleared from in-memory state.
The full atom lifecycle — including population sequences, reset triggers, and the ownership model — is detailed in the **[Jotai Store Architecture](Jotai-Store-Architecture.md)** wiki.

```mermaid
graph TD
    A[User attempts action] --> B{Authenticated?}
    B -- Yes --> C[Perform action]
    B -- No --> D[AuthModal opens]
    D --> E[User signs in or signs up]
    E --> F[Firebase Auth resolves]
    F --> G[Jotai atoms populated]
    G --> C
```


# Communities

## Privacy Levels

Communities operate under one of three privacy modes, which govern both visibility and participation rights.

```mermaid
graph TD
    NM[Non-member]
    M[Member]

    NM -->|Public| A[View, post, vote, comment]
    NM -->|Restricted| B[View only]
    NM -->|Private| C[Lock banner shown]

    M -->|Public| D[View, post, vote, comment]
    M -->|Restricted| E[View, post, vote, comment]
    M -->|Private| F[View, post, vote, comment]
```

**Public** communities permit any visitor — member or not — to view content and interact fully. **Restricted** communities allow anyone to view posts, but posting, commenting, and voting are limited to members. **Private** communities are completely hidden from non-members; visiting one without membership displays a lock banner in place of the feed.

## Community Creation

Creating a community requires a globally unique name. The operation is wrapped in a Firestore transaction to guarantee atomicity: the community document and the creator's initial `CommunitySnippet` are written together as a single unit. If either write fails, neither is committed. The creator is automatically assigned as the community's first member and its admin.

## Joining and Leaving

Joining executes a Firestore batch write that increments the community's `memberCount` and creates a new `CommunitySnippet` in the user's subcollection. Leaving performs the inverse — decrementing `memberCount` and deleting the snippet — but is preceded by a `ConfirmationDialog` to prevent accidental departures.

## CommunitySnippet

`CommunitySnippet` is a lightweight per-user record containing the community ID, an optional image URL, and an `isAdmin` flag. These snippets are stored in a subcollection on the user's Firestore document and loaded into `communityStateAtom` via `GlobalHooks` immediately after login. This avoids redundant Firestore reads during a session by caching membership state in Jotai.

Admin-specific capabilities — including content moderation and community settings management — are described in the dedicated *User, Community & Admin* wiki.


# Posts and Comments

## Post Types and Feed Ordering

Posts support two formats: text-only (a title with an optional body), or text with a single attached image. Feed ordering varies by context: community feeds and the authenticated home feed both surface posts chronologically, newest first. The guest home feed ranks posts by aggregate vote score, surfacing the most upvoted content to anonymous visitors.

## Voting

Votes are stored in a `postVotes` subcollection on the user's Firestore document, which serves as the source of truth for whether a user has already voted and in which direction. When a vote button is clicked, the UI applies an optimistic update to `postStateAtom` immediately, providing instant feedback. An asynchronous Firestore batch write then runs in the background, simultaneously updating the `postVotes` entry and adjusting the post's aggregate `voteStatus` field. Clicking in the same direction as an existing vote toggles it off; clicking in the opposite direction reverses it.

```mermaid
sequenceDiagram
    actor U as User
    participant J as Jotai State
    participant FS as Firestore

    U->>J: Click vote button
    alt Not authenticated
        J->>U: Open AuthModal
    else Authenticated
        J->>J: Check existing PostVote direction
        note over J: Same direction = toggle off<br/>Opposite direction = change vote<br/>No prior vote = new vote
        J->>J: Optimistic update to postStateAtom
        J->>FS: Batch write: update postVotes subcollection
        J->>FS: Batch write: adjust post.voteStatus
    end
```

## Saving Posts

Authenticated users can bookmark any post. Saved posts are stored as document snapshots in a `savedPosts` subcollection on the user's Firestore document, preserving the post data at the point of saving. They are surfaced through the SavedPosts modal and are not accessible to unauthenticated users.

## Comments

Comments are stored in a flat top-level Firestore collection and filtered by `postId` at query time. Threading is implemented via a `parentId` field, supporting up to two levels of nesting. The Chakra UI TreeView component handles hierarchical rendering. Comments are sorted newest first.

## Deletion and Moderation

Posts may be deleted by their creator or by a community admin; both flows present a `ConfirmationDialog` before the Firestore write is executed. Deletion is the primary moderation tool — there is no hide, report, or shadow-ban mechanism.


# Search

Circus includes a global search modal accessible from the navbar, openable from any page. On open, the modal fetches all public communities and the 100 most recent posts from Firestore in a single preload. All subsequent filtering is performed entirely client-side as the user types — no further queries are issued to the server.

Matching is applied against community names and post titles and body text. Results are grouped into separate communities and posts sections within the modal.

## Trade-offs

The client-side approach delivers instant, latency-free filtering once the initial data is loaded. However, it is inherently limited: only the 100 most recent posts are searchable, older content is unreachable, and there is no support for fuzzy matching or ranked relevance. There is no dedicated search infrastructure in use — no Algolia, Elasticsearch, or other full-text indexing service. For a platform at small-to-medium scale this is a pragmatic trade-off; at larger scale, server-side indexing would be a natural next step.


# State Management

Circus uses Jotai as a lightweight, atomic state management library that acts as an in-memory reactive cache layered over Firebase. Firebase (Firestore and Authentication) remains the single source of truth for all persisted data; Jotai holds a synchronised snapshot of that data in memory to drive reactive UI updates without repeated network calls.

The application defines exactly five atoms:

- **`authModalStateAtom`** — controls whether the authentication modal is open and which view (login, sign-up, or password reset) is currently displayed.
- **`communityStateAtom`** — holds the current community's data, the authenticated user's list of joined communities as lightweight snippets, and a loading flag.
- **`postStateAtom`** — stores the post feed for the current community, the currently selected post, and a cache of the user's vote records.
- **`directoryMenuAtom`** — tracks whether the navbar community directory dropdown is open and which community is selected.
- **`savedPostStateAtom`** — holds the user's saved posts list and a corresponding loading flag.

On login, owner hooks populate these atoms from Firestore; on logout, all atoms are reset to their defaults, clearing the cache without any persistence layer. A cross-cutting pattern worth noting is **auth modal interception**: any action requiring authentication — voting, posting, joining a community — triggers the authentication modal via `authModalStateAtom` rather than redirecting the user.

For a full treatment of atom ownership, cross-atom coordination, and writing patterns, refer to the dedicated **[Jotai Store Architecture](Jotai-Store-Architecture.md)** wiki.

```mermaid
graph LR
    Firebase -->|"read on mount"| Atoms["Jotai Atoms"]
    Atoms -->|"reactive subscription"| UI["UI Components"]
    UI -->|"user interaction"| Write["Write Operation"]
    Write -->|"optimistic update"| Atoms
    Write -->|"persist"| Firebase
```


# Rendering Strategy

Circus adopts the Next.js App Router's server/client rendering model, drawing a deliberate boundary between components that require interactivity and those that do not.

## Server Components

Community pages, post lists, and post detail views are Server Components. They read from Firestore directly at request time, ship no JavaScript to the browser, and cannot hold local state or event handlers. This keeps the initial client bundle lean and avoids exposing Firestore credentials to the browser.

## Client Components

Any component that requires local state, event handlers, or Jotai hooks — the Navbar, vote buttons, authentication modals, comment forms, and community creation flows — is a Client Component. Provider components (Jotai, Chakra UI, Emotion) must also be Client Components, so they are declared in the root layout, which persists across navigations and therefore never remounts.

## Hybrid Pattern

The typical composition pattern is: a Server Component fetches and serialises data from Firestore, passes it as props across the Client Component boundary, and the Client Component handles interactivity using the pre-fetched data as its initial state. This avoids a client-side loading flash on first render.

Infinite scroll at the bottom of post feeds is implemented via the browser's `IntersectionObserver` API, a client-side-only mechanism that triggers additional paginated fetches as the user scrolls.

```mermaid
graph TD
    Request["HTTP Request"] --> Server["Server Component"]
    Server -->|"Firestore read"| Payload["RSC Payload"]
    Payload --> Client["Client Component Boundary"]
    Client -->|"hydration"| Interactive["Interactive UI"]
    Providers["Root Layout Providers"] -->|"wraps tree"| Interactive
    Interactive -->|"IntersectionObserver"| Scroll["Infinite Scroll"]
```


# Cloud Functions

Three Firebase Cloud Functions handle operations that must execute server-side with guaranteed atomicity and cannot be delegated to the browser client.

**User document creation** is triggered by the Firebase Authentication `onCreate` event. When a new account is created — whether via email/password or OAuth — the function writes a corresponding document to the users collection in Firestore, seeding it with the user's email, display name, photo URL, and authentication provider identifier.

**User document deletion** mirrors the creation function, triggered by the Authentication `onDelete` event. When a Firebase Auth account is deleted, the function removes the associated Firestore user document, preventing orphaned profile data accumulating in the database.

**Saved post cleanup** is triggered when a post document is deleted from Firestore. It queries all users who had saved that post and removes the corresponding saved-post snapshot documents, maintaining referential integrity across the saved posts collection.

Using Cloud Functions for these operations ensures they execute even if the client disconnects mid-action or is deliberately circumvented. One known gap remains: **account deletion does not remove the deleted user's UID from the `adminIds` array on communities they administered**, leaving stale entries in affected community documents. The practical impact and mitigation strategies are discussed in the **[User, Community & Admin](User-Community-Admin.md)** wiki.


# Key Design Decisions

## One-time Reads Over Real-time Listeners

Post feeds and community data are fetched using one-time read queries rather than persistent real-time listeners. This simplifies connection lifecycle management and reduces Firestore read costs, but means the feed does not auto-refresh when other users post or vote. Optimistic local state — updating Jotai atoms immediately on the current user's action — fills the gap for that user's own interactions, but a second user's changes are only visible on next navigation.

## Client-side Permission Checks

Admin-gating of community management features is enforced in the browser by checking membership of the community's admin identifiers array. Firestore security rules provide the authoritative enforcement boundary at the database level. The client-side checks are a UX convenience — hiding controls that would fail at the database layer regardless — not a security guarantee.

## Flat Comments Collection

Comments are stored in a top-level collection filtered by post identifier, rather than as a subcollection nested under each post. This enables Collection Group Queries across all comments and simplifies security rules authorship, but it means deleting a post does not automatically cascade to its comments. Post deletion must explicitly query and batch-delete the related comment documents.

## No Server-side Search

Search is implemented entirely client-side over a preloaded data set. This avoids infrastructure complexity — no third-party search index or dedicated search endpoint is required — but results are constrained to data already in memory and do not scale to large community or post volumes.

## Snapshot Denormalisation for Saved Posts

When a user saves a post, a full snapshot of the post document is stored rather than a reference back to the original. This allows saved posts to be displayed without a secondary Firestore read, improving feed load performance. The trade-off is eventual inconsistency: if the original post is edited after being saved, the saved copy reflects the post as it appeared at save time.


# Further Reading

- [Next.js App Router](https://nextjs.org/docs/app)
- [Next.js Rendering](https://nextjs.org/docs/app/building-your-application/rendering)
- [Firebase Firestore Data Model](https://firebase.google.com/docs/firestore/data-model)
- [Firebase Authentication](https://firebase.google.com/docs/auth)
- [Firebase Cloud Functions Triggers](https://firebase.google.com/docs/functions/firestore-events)
- [Jotai Documentation](https://jotai.org/docs/core/atom)
- [Chakra UI v3](https://chakra-ui.com/docs/get-started/overview)
- [Zod Schema Validation](https://zod.dev)
- [React Hook Form](https://react-hook-form.com)
- [Framer Motion](https://www.framer.com/motion/)