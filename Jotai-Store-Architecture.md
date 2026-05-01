# Overview

Jotai is a lightweight, primitive state management library for React, designed around the principle that global state should be composed from small, independent units called atoms [1]. It was created primarily to address two longstanding pain points in React applications: the re-render inefficiencies introduced by the Context API, and the organisational burden of what the community refers to as "provider hell."

When applications grow, sharing state through React's built-in context mechanism requires nesting multiple providers, each carrying a slice of application state. Any update to a context value triggers a re-render of every component that consumes that context, regardless of whether the component actually cares about the changed value [2]. This creates a performance ceiling that becomes increasingly difficult to engineer around as a codebase scales.

Jotai's answer to this is the atomic model — a bottom-up approach to state composition. Rather than declaring a single, centralised store at the top of the component tree and distributing state downward, atoms are defined independently and composed upward. This mirrors how React itself thinks about UI: components are the primitive unit of the view layer, and atoms are the analogous primitive unit of the state layer. A component subscribes only to the atoms it directly uses; a change to one atom causes only the components subscribed to that atom to re-render [3].

This stands in direct contrast to the top-down single-store model, popularised by libraries such as Redux, where a single state object lives at the root of the application. All state transitions flow downward via selectors, and the library must provide an optimisation layer — selectors, memoisation, structural equality checks — to avoid excessive re-renders. The developer is responsible for correctly structuring both the state shape and the selector logic.

```mermaid
graph TD
    subgraph Top-Down["Top-Down Single-Store Model"]
        direction TB
        Store["Global Store\n(Single Object)"]
        Selector1["Selector A"]
        Selector2["Selector B"]
        CompA["Component A"]
        CompB["Component B"]
        CompC["Component C"]
        Store --> Selector1 --> CompA
        Store --> Selector2 --> CompB
        Store --> CompC
        style Store fill:#f4a261,stroke:#e76f51
    end

    subgraph Bottom-Up["Bottom-Up Atomic Model (Jotai)"]
        direction TB
        AtomX["Atom X"]
        AtomY["Atom Y"]
        AtomZ["Atom Z"]
        CX["Component X"]
        CY["Component Y"]
        CZ["Component Z"]
        AtomX --> CX
        AtomY --> CY
        AtomZ --> CZ
        AtomX -.->|"derived"| AtomY
        style AtomX fill:#2a9d8f,stroke:#264653,color:#fff
        style AtomY fill:#2a9d8f,stroke:#264653,color:#fff
        style AtomZ fill:#2a9d8f,stroke:#264653,color:#fff
    end
```

For this project, Jotai v2 was selected on several grounds. Its API surface is intentionally minimal — there are no action creators, reducers, or middleware conventions to learn [4]. Subscriptions are fine-grained by default: each hook call subscribes a component to the atoms it directly uses, eliminating the need to write selectors for performance. The library ships at approximately 3.3 kB minified and compressed, making it negligible relative to the broader Next.js bundle [5]. It is also fully compatible with React Suspense and React 18's concurrent features, an important consideration given the project's use of Next.js 14's App Router. Finally, the absence of boilerplate means that adding a new piece of shared state requires nothing more than defining a single atom — a low ceremony that fits well with the iterative nature of a growing platform.

In this project, Jotai v2.15.1 is used. This is significant: Jotai v2 introduced breaking changes from v1, including a redesigned store API, the promotion of read-only and write-only hooks to stable status, and a change in how async atoms behave [8]. Developers consulting v1 examples or tutorials will find important differences. The state layer here consists of five primitive atoms only — no derived atoms, no async atoms, and no atom families — making the surface area of Jotai used in this codebase intentionally minimal.

---

# Core Jotai Concepts

## Atoms: Config vs Value

A common source of confusion when first encountering Jotai is the distinction between an atom config and an atom value. Calling the atom creation function does not allocate or store a value anywhere. Instead, it produces a plain, immutable configuration object that describes the atom's initial value and, in the case of derived atoms, its read and write behaviour [1]. This object is essentially a key.

The actual values live inside a store — internally a WeakMap that maps atom config objects to their current values. Because the store holds weak references to atom configs, atoms that are no longer referenced by any component are eligible for garbage collection, meaning memory usage scales naturally with the active component tree rather than with the total number of atoms ever defined [2].

This separation has an important practical consequence: the same atom config can yield different values in different parts of the component tree, provided those subtrees are wrapped in different Provider instances. Atoms are not globally unique value buckets; they are globally unique descriptors that the store resolves into values at runtime.

## The Four Atom Types

Jotai defines four compositional forms of atom, each serving a distinct purpose [3]:

**Primitive atoms** hold a read-write value initialised to a constant. They are the foundational building blocks and behave similarly to a piece of component state that has been lifted to the global store.

**Read-only derived atoms** are defined with a single read function that receives a get accessor. They derive their value by reading one or more other atoms and computing a result. They cannot be written to directly; their value updates automatically whenever a dependency changes.

**Read-write derived atoms** extend the read-only form with a write function. The write function receives both a get accessor and a set dispatcher, allowing it to read current atom values and dispatch updates to any atom — including atoms other than itself. This makes them suitable for encapsulating coordinated state transitions.

**Write-only action atoms** are initialised with a null read value and defined entirely by their write function. They act as dispatchable commands: components can call them to trigger state changes without needing to read any value from them. This pattern mirrors the concept of a command or action in more ceremony-heavy libraries, but without the surrounding infrastructure.

## Automatic Dependency Tracking

One of Jotai's most significant engineering characteristics is its approach to dependency tracking in derived atoms [4]. When a derived atom's read function executes, every atom accessed via the get accessor is recorded as a dependency of that atom. This tracking is lazy — it occurs at evaluation time rather than at definition time — which means conditional dependencies are handled correctly. If an atom is only accessed under a certain condition, it only becomes a dependency when that condition is true. When the condition becomes false, the dependency is pruned from the tracked set, ensuring that stale dependencies do not cause unnecessary re-evaluations [5].

This stands in contrast to approaches where developers must manually declare dependency arrays (as in React's built-in memoisation and effect hooks), where omitting or incorrectly specifying a dependency leads to subtle, hard-to-diagnose bugs.

## Object-Valued Atoms and Re-render Behaviour

Several project atoms hold complex objects as their values rather than primitives. Jotai uses reference equality by default when determining whether a re-render is needed: if an atom is updated by replacing its value with a structurally identical but newly allocated object, the component will still re-render, because the comparison detects a different object reference. This is identical to React's own behaviour with its built-in state hook, and it means that mutating an existing object without creating a new reference will not trigger re-renders. Hooks in this project consistently replace atom values with new objects rather than mutating in place, which ensures correct reactivity.

## The Provider Component and the Default Store

Jotai's Provider component creates an isolated store context for its subtree. Any atom read or written within that subtree resolves against the store created by that Provider. This project wraps the entire application in a single Provider with no custom store configuration, creating a single store scoped to the application root. This is distinct from Jotai's provider-less mode, in which atoms resolve against a globally accessible default store rather than a store tied to the component tree. Using an explicit Provider is preferable for application code, as it keeps atom state within the React lifecycle and makes the application's state boundaries unambiguous [6].

Provider is useful in three specific scenarios: isolating independent subtrees so that their atom values do not interfere with one another, providing server-fetched values as initial atom state during hydration, and enabling reset-by-remount patterns where unmounting a Provider discards all associated atom state.

## The Store API

A Jotai store exposes three low-level operations that underpin all higher-level hooks [5]:

- The get operation retrieves the current value of an atom, evaluating any derived read function if necessary.
- The set operation writes a new value to a writable atom and propagates the change to all subscribers.
- The subscribe operation registers a callback that is invoked whenever a specified atom's value changes, returning an unsubscribe function.

The three primary consumer hooks are all implemented in terms of these primitives, wiring React's component lifecycle into the store's subscription mechanism. The read-and-write hook is appropriate when a component both consumes and modifies state. The read-only hook is preferred in components that never write, as it avoids allocating a setter reference. The write-only hook is preferred in components that only dispatch changes, as it does not subscribe the component to re-renders caused by value changes.

Note that this project uses only primitive atoms — the four atom types described above are capabilities of the library, but only the primitive form is present in this codebase. The description is included for completeness and to aid future development decisions.

```mermaid
flowchart TD
    AtomDef["Atom Config\n(immutable descriptor)"]

    subgraph StoreLayer["Jotai Store (WeakMap)"]
        direction LR
        AtomVal["Atom Value"]
        SubList["Subscriber List"]
        AtomVal <--> SubList
    end

    Provider["Provider\n(creates store context)"]

    subgraph Components["React Component Tree"]
        direction TB
        CompRead["useAtomValue\n(subscribes, read-only)"]
        CompWrite["useSetAtom\n(write-only, no re-render)"]
        CompBoth["useAtom\n(read + write)"]
    end

    AtomDef -->|"resolves via"| StoreLayer
    Provider -->|"injects store"| Components
    StoreLayer -->|"get / sub"| CompRead
    StoreLayer -->|"set"| CompWrite
    StoreLayer -->|"get / set / sub"| CompBoth
    CompRead -->|"re-renders on change"| CompRead
    CompWrite -.->|"no subscription"| CompWrite

    style AtomDef fill:#457b9d,stroke:#1d3557,color:#fff
    style Provider fill:#e9c46a,stroke:#f4a261,color:#333
    style StoreLayer fill:#f1faee,stroke:#a8dadc
```

---

# Project Atom Store

The project's client-side state is managed through five discrete Jotai atoms. Together they form a lightweight, flat state layer that sits between the Firebase backend and the React component tree. Each atom is a plain primitive atom [1] — there are no derived atoms, no compositions, and no parameterised per-entity stores. This deliberate minimalism keeps the state layer easy to reason about and straightforward to trace.

## The Single-Responsibility Principle

Each atom owns exactly one domain of application state. No atom carries mixed concerns, and no domain is fragmented across multiple atoms. This mirrors the single-responsibility principle applied at the state layer: a developer investigating a navigation display issue need only examine one atom; a developer investigating post feed behaviour examines exactly one other. The domain boundaries are stable and non-overlapping.

## The Five Atoms

**Authentication Modal State**

This atom controls the visibility of the authentication modal overlay and tracks which sub-view is currently active — login, sign-up, or password reset. It holds no user identity data; that responsibility belongs to Firebase Authentication [2]. Its sole concern is the modal's current display state. The modal component itself is the only consumer that both reads and writes this atom, since it must know the active sub-view to render the correct form. Every other consumer — navigation buttons, user menus, and several feature hooks — is write-only: they trigger the modal in a specific view but never inspect its current state.

**Community State**

This atom is the broadest in scope. It holds three tightly related pieces of data: the list of community snippets the authenticated user has joined, the community entity currently being viewed, and a flag indicating whether the snippet list has been fetched from Firebase. The snippets list powers the navbar's community directory dropdown and the personal home sidebar. The current community entity is referenced by hooks that need to scope their operations to the active community. Multiple hooks mediate writes — joining, leaving, updating community privacy settings, updating the community image, and adding or removing administrators — whilst several components and the directory navigation hook consume the snippets list as readers. A dedicated community state hook provides a shared read-write accessor used by page-level components, and community settings components also consume it as readers.

**Directory Menu State**

This atom manages the navbar's community directory dropdown. It tracks whether the dropdown is open or closed and which navigation item is currently highlighted — either the generic Home entry or a specific community the user is browsing. Uniquely amongst the five atoms, the directory menu atom has a single mediator: one specific hook is its sole consumer. Every read and every write flows through this hook, making the atom's usage pattern exceptionally clean and self-contained.

**Post State**

This atom is the central store for the post feed. It holds the array of posts currently displayed, the single post the user has navigated into for full reading, and the user's vote records for the visible posts. A dedicated post state hook acts as the primary read-write accessor and owns the canonical entry point for feed state. Several other hooks write to this atom — feed loading and comment operations all mutate the posts array or vote records. The post deletion hook both reads from and writes to this atom, as it must locate the post within the feed before removing it. One hook also reads from the post state atom in order to find a deleted post's entry in the saved list, making it a subscriber rather than a write-only consumer.

**Saved Post State**

This atom manages the user's bookmarked posts. It stores the list of saved post records, a flag indicating whether the list has been retrieved from Firebase, and a boolean that controls the visibility of the saved posts modal. The modal component and the saved posts hook share full read and write access. Post deletion writes to this atom to remove any deleted post from the saved list. The navbar's icons component writes the visibility boolean to open and close the modal, without needing to read any other part of the atom's state.

## Atom Domain Map

```mermaid
graph LR
    subgraph Atoms
        A[Auth Modal State]
        B[Community State]
        C[Directory Menu State]
        D[Post State]
        E[Saved Post State]
    end

    AuthModal -->|read + write| A
    AuthButtons -->|write only| A
    UserMenu -->|write only| A
    FeatureHooks -->|write only| A

    NavDirectory -->|read| B
    PersonalHome -->|read| B
    CommunitySettings -->|read| B
    DirectoryHook -->|read| B
    CommunityStateHook -->|read + write| B
    PageComponents -->|read + write| B
    CommunityHooks -->|write| B

    DirectoryHook -->|read + write| C

    PostStateHook -->|read + write| D
    FeedHooks -->|write| D
    PostDeletionHook -->|read + write| D
    CommentHooks -->|write| D

    SavedModal -->|read + write| E
    useSavedPosts -->|read + write| E
    NavIcons -->|write| E
    PostDeletion -->|write| E
```

---

# Reading and Writing Atoms

Jotai exposes three primary hooks for consuming atoms, each with a distinct contract. Understanding when to use each is fundamental to the project's performance characteristics and to reading the codebase effectively.

## The Three Hooks

**useAtom** provides both a current value and a setter in a single call, subscribing the calling component to changes. The component will re-render whenever the atom's value changes. This is appropriate when a component both displays state and mutates it — for example, a modal that must render its own sub-view whilst also being able to switch between views.

**useAtomValue** provides a read-only subscription to an atom's current value. The component re-renders on changes but receives no setter. This is the correct choice for display-only components that consume but never modify state, such as a sidebar that renders a list of communities the user has joined.

**useSetAtom** provides a setter with no subscription. The calling component does not re-render when the atom's value changes, because it holds no reference to the current value. This is a deliberate performance optimisation [1]: if a component only ever triggers state changes and never needs to display the current state, subscribing it to updates is wasteful. useSetAtom avoids that cost entirely.

## The Dominant Write-Only Pattern

The most prevalent pattern in the project is the write-only hook. The majority of feature hooks mutate atoms but do not consume their values. A hook responsible for joining a community, for instance, writes to the community state atom after a successful Firebase operation but has no need to read the current community list. A hook that opens the authentication modal sets its state to open with a specific view but has no reason to read whether it is currently open.

This pattern reflects a clean separation of concerns: the decision of what to display belongs to reading components; the act of triggering a state change belongs to writing hooks. Because most hooks sit on the writing side of that boundary, the write-only hook is far more common than the combined read-write hook across the codebase [2].

## The Read-at-Leaf Pattern

Display components at the leaves of the component tree — sidebars, directory dropdowns, post lists — subscribe to atom values using the read-only hook. These components have no mutation responsibilities; they simply project state onto the screen. Keeping them read-only means they can be optimised independently of writing logic, and their re-render conditions are trivially predictable: they update when and only when the relevant atom changes.

## The One-Owner Pattern

Each atom has a clear primary consumer that holds full read and write access. All other consumers are write-only. This one-owner discipline helps prevent a class of bugs common in shared state systems, where multiple components independently read and write the same atom and produce conflicting updates. The owner is either a dedicated hook that encapsulates the atom's business logic, or the primary component for that domain.

| Atom                       | Primary owner (read + write)                 | Secondary writers                                                                           |
| -------------------------- | -------------------------------------------- | ------------------------------------------------------------------------------------------- |
| Authentication Modal State | Auth Modal component                         | Navigation buttons, user menu, several feature hooks                                        |
| Community State            | Community State hook + page-level components | Seven distinct write hooks (join, leave, snippets, privacy, image, add admin, remove admin) |
| Directory Menu State       | Directory hook (sole consumer)               | None                                                                                        |
| Post State                 | Post State hook                              | Feed hooks, post deletion hook (also reads), comment hooks                                  |
| Saved Post State           | Saved Posts modal + saved posts hook         | Post deletion hook, navbar icons                                                            |

## Cross-Atom Coordination

No inter-atom dependencies are encoded in the atom definitions themselves. Instead, hooks act as explicit coordinators, reading from one atom and writing to another in response to a user action or a server event. This keeps the atom layer flat and free of hidden coupling [3].

The project contains four such coordination points:

**Unauthenticated save attempt.** When a user who is not signed in attempts to bookmark a post, the saved posts hook detects the absence of an authenticated Firebase user and writes to the authentication modal state atom, opening the login view. The saved post state atom is never written to — the operation is aborted and replaced with an authentication prompt.

**Post deletion and saved posts.** When a post is deleted, the relevant hook writes to both the post state atom — removing the post from the feed — and the saved post state atom — removing the post from the user's bookmarks if it appears there. A single user action thus triggers coordinated writes to two independent atoms.

**Directory navigation sync.** The directory hook reads the community state atom to determine which community is currently being viewed, then writes to the directory menu atom to update the highlighted navigation item. The navbar directory always reflects the current community without either atom needing any awareness of the other.

**Vote scoping.** The vote synchronisation hook reads the current community from the community state atom to correctly scope vote records to the active community context. This is a read-only coordination — the hook reads one atom to inform logic that ultimately writes to another.

## Cross-Atom Coordination Sequence

The following diagram illustrates the unauthenticated save attempt — the most instructive of the four coordination patterns, as it involves both an aborted write and a write to a separate atom:

```mermaid
sequenceDiagram
    participant User
    participant PostItem as Post Item
    participant Hook as Saved Posts Hook
    participant Firebase
    participant SavedAtom as Saved Post State
    participant AuthAtom as Auth Modal State
    participant Modal as Auth Modal

    User->>PostItem: Clicks Save
    PostItem->>Hook: Invokes save handler
    Hook->>Firebase: Checks current user
    Firebase-->>Hook: No authenticated user
    Hook->>AuthAtom: Writes open=true, view="login"
    AuthAtom-->>Modal: Triggers re-render
    Note over Modal: Login modal displayed
    Note over SavedAtom: Never written to
```

In this flow, the saved post state atom is never touched. The hook acts as a gatekeeper, routing the interaction away from its primary atom and into a different domain entirely. This pattern — hooks as cross-atom coordinators — is how the project handles complex multi-domain interactions without introducing derived atoms or atom composition [4].

---

# Architecture Decisions

The Jotai integration in this project reflects a set of deliberate, scale-appropriate decisions that prioritise simplicity and maintainability over extensibility features that would add overhead without proportionate benefit at its current size.

## Flat Primitive Atoms Only

All atoms in this project are defined as plain atoms initialised with a default value [2]. There are no derived atoms and no atom families. This design choice is driven by two complementary factors.

First, the application has a small, well-bounded set of global state concerns — authentication modal display, community listings, post listings, directory navigation, and saved posts. None of these require computed cross-atom values that would justify derived atoms. Jotai's atom composition capabilities are powerful for managing complex dependency graphs [6], but introducing derived atoms without a clear necessity adds cognitive overhead and couples atom definitions in ways that become difficult to untangle as requirements evolve.

Second, cross-atom logic resides in custom hooks rather than in atom definitions. Hooks can read and write multiple atoms, coordinate asynchronous operations, and orchestrate state transitions in a testable, encapsulated unit. Embedding that logic inside derived atoms would scatter business rules across the atom layer, making data flow harder to trace. Keeping atoms as pure state containers and reserving logic for hooks produces a clean separation of concerns [11].

Atom families — which generate per-key atom instances dynamically — were similarly omitted. Collections such as communities and posts are stored as arrays within single atoms. For a platform of this scale, iterating over an in-memory array is negligible in cost, and a single atom per collection is far simpler to reason about than a dynamic family of keyed atoms.

## Two Categories of Atom

Not all five atoms serve the same role. It is useful to distinguish between two categories:

**Data cache atoms** — community state, post state, and saved post state — hold data that originates in Firebase. They are populated when the user authenticates and relevant data is fetched, and they are explicitly cleared when the user logs out by hooks that listen for the authenticated user transitioning to null. These atoms act as a client-side reactive cache for Firebase data.

**UI state atoms** — authentication modal state and directory menu state — hold purely local interface state. They are never populated from Firebase. They reset to their defaults when the page is refreshed but are not tied to the authentication lifecycle in the same way.

## No Persistence: Firebase as the Source of Truth

The project avoids persistence utilities such as storage-backed atom wrappers [9]. All atom state is ephemeral — it exists only in memory for the duration of the user's session.

Firebase is the canonical data store. When a user authenticates, the application fetches the relevant data from Firebase and populates the data cache atoms. Those atoms then serve as the reactive layer that drives component rendering. When the user logs out, hooks explicitly reset the data atoms to their default states by calling the atom setters with the initialised default values. On the next login, the cycle begins again from Firebase.

Persisting atoms to browser storage would introduce a secondary source of truth. Any drift between persisted atom values and the Firebase records — caused by updates from other sessions, administrative changes, or data expiry — would require a reconciliation strategy. By treating data atoms as transient, the application sidesteps this class of inconsistency altogether. The browser never holds authoritative data; only Firebase does [7].

The diagram below illustrates the data lifecycle for the two categories of atom. Data cache atoms are populated from Firebase on login and reset on logout. UI state atoms are always initialised to their programmatic defaults and reset to those defaults on page refresh.

```mermaid
flowchart TD
    Firebase[(Firebase\nSource of Truth)]
    Firebase -->|On login: fetch & populate| DataAtoms["Data Cache Atoms\n(community, posts, saved posts)"]
    DataAtoms -->|Subscribe| Components[React Components]
    Components -->|Write via hooks| DataAtoms
    DataAtoms -->|On logout: reset to defaults| Cleared([Empty Default State])
    Cleared -.->|Next login| Firebase

    UIAtoms["UI State Atoms\n(auth modal, directory menu)"]
    UIAtoms -->|Subscribe| Components
    Components -->|Write on user action| UIAtoms
    UIAtoms -->|On page refresh| UICleared([Programmatic Defaults])
```

## App Router and Client Component Constraints

In Next.js 14's App Router, Jotai hooks — like all React state hooks — may only be used inside Client Components. This is not a limitation specific to Jotai but applies equally to any library that uses React's hook and context mechanisms. The Provider component itself must be declared as a Client Component, which is why the application's providers wrapper uses the appropriate client directive. Server Components in this project do not interact with atom state directly; they pass data down via props to Client Components that may then populate atoms as needed.

## No Dedicated Devtools

The project does not integrate a dedicated atom inspection tool [1]. Development-time atom inspection relies on React DevTools, which surfaces component state and hook values through the standard component tree view. For a project with five primitive atoms and straightforward data flows, the additional overhead of installing, configuring, and maintaining a dedicated atom inspector is difficult to justify at this scale.

If the project were to grow significantly in atom count and complexity — particularly if derived atoms or async atoms with intricate dependency chains were introduced — adding dedicated atom devtools would become worthwhile. At the current scale, the tooling cost exceeds the diagnostic benefit.

## Single Provider for the Entire Application

A single Jotai Provider wraps the entire application at its root [4]. There are no scoped sub-Providers, no multiple stores, and no isolated atom subtrees.

For a single-tree application where all global state is genuinely global, this is the simplest and most appropriate configuration. Scoped Providers are a tool for multi-tenant layouts, component library isolation, or cases where the same atom must hold different values in different parts of the tree simultaneously [8]. None of those scenarios apply here.

The single Provider also means that all atoms share one reactive graph. State changes propagate uniformly, and there is no risk of a component inadvertently subscribing to a different store instance than expected.

---

# Comparison with Alternatives

## A Taxonomy of React State Management

React state management libraries broadly fall into three families [10][11]:

**Flux-based** libraries, such as Redux, model state as a single store. State changes are driven by dispatched actions that pass through reducer functions. Components subscribe to slices of the store using selectors. The data flow is top-down and explicit, making it straightforward to audit but verbose to configure.

**Store-based** libraries, such as Zustand, take a simplified approach to the single-store model without the Flux ceremony. There are no action types, no reducers, and no dispatcher. A store is a plain function that returns state and mutators. This produces a minimal API with a flat learning curve, whilst remaining top-down in nature.

**Proxy-based** libraries, such as MobX and Valtio, track which properties a component accesses at runtime and automatically subscribe it to precisely those properties. The developer writes plain object mutations; the library handles reactivity transparently.

**Atomic** libraries, such as Recoil and Jotai, distribute state into small, independent units called atoms. Components subscribe to individual atoms, and re-renders are scoped to exactly the atoms a component uses. Derived atoms compose upstream atoms into computed values, forming a reactive dependency graph that lives inside the React tree [11].

## Library Comparison

The following table compares Jotai against the most common alternatives across dimensions relevant to a Next.js application of this scale. Bundle sizes are approximate minified and gzipped figures; the Redux RTK figure includes the react-redux binding.

| Dimension             | Context API             | Redux (RTK)                           | Zustand          | Recoil                         | Jotai    |
| --------------------- | ----------------------- | ------------------------------------- | ---------------- | ------------------------------ | -------- |
| Mental model          | Shared value tree       | Flux (actions / reducers)             | Simplified store | Atomic                         | Atomic   |
| Approx. bundle size   | 0 kB (built-in)         | ~16 kB (RTK + react-redux)            | ~3 kB            | ~14 kB                         | ~3.3 kB  |
| Re-render granularity | All consumers re-render | Selector-based                        | Selector-based   | Per-atom                       | Per-atom |
| Boilerplate           | Low (degrades at scale) | Medium (RTK simplifies vanilla Redux) | Low              | Medium                         | Minimal  |
| Devtools              | React DevTools only     | Redux DevTools (full, time-travel)    | Redux DevTools   | Limited                        | Minimal  |
| Suspense-native       | No                      | No                                    | No               | Yes                            | Yes      |
| Active maintenance    | Built-in (React team)   | Yes                                   | Yes              | Maintenance mode (Meta, ~2023) | Yes      |

Sources: [10][12][13]

The following chart positions these libraries across two axes: re-render granularity and boilerplate cost.

```mermaid
quadrantChart
    title React State Libraries — Re-render Granularity vs Boilerplate
    x-axis Low Boilerplate --> High Boilerplate
    y-axis Coarse Re-renders --> Fine-grained Re-renders
    quadrant-1 Verbose but precise
    quadrant-2 Optimal zone
    quadrant-3 Simple but blunt
    quadrant-4 High cost, limited gain
    Jotai: [0.1, 0.9]
    Recoil: [0.35, 0.85]
    MobX: [0.15, 0.75]
    Zustand: [0.25, 0.65]
    Redux RTK: [0.75, 0.6]
    Context API: [0.3, 0.15]
```

## Why Jotai Was Chosen

**Context API** is the most immediately apparent alternative, as it requires no additional dependencies. However, the Context API re-renders every consuming component whenever the context value changes, regardless of which part of the value the component actually reads [10]. Mitigating this requires splitting state into many fine-grained contexts — a pattern that quickly produces deeply nested provider trees with significant maintenance overhead.

**Redux (including Redux Toolkit)** is the industry-standard solution for large, team-maintained applications with demanding audit and debuggability requirements. Its action-reducer architecture, combined with Redux DevTools' time-travel debugging, is genuinely powerful. Redux Toolkit substantially reduces the boilerplate of vanilla Redux, but the architectural overhead — slices, selectors, store configuration — remains disproportionate to the benefit at this project's scale. Jotai's atom primitive subsumes both the state slice and the selector into a single declaration [2][10].

**Zustand** is the closest viable alternative and shares Jotai's philosophy of a minimal API surface. Its module-level store is straightforward to reason about and integrates seamlessly with Redux DevTools [13]. The key architectural difference is that Zustand stores state outside the React tree, whereas Jotai stores state inside it via Provider. Jotai's context-first model aligns more naturally with React's component lifecycle, particularly for Suspense-native async patterns. The official Jotai documentation characterises the distinction succinctly: Jotai is to Recoil as Zustand is to Redux [1].

**Recoil** was the direct inspiration for Jotai and shares the atomic model [12]. It supports a Snapshot API for time-travel debugging and offers atom family, selector family, and a wider set of async patterns. However, Recoil requires string keys for atom identity, carries a larger bundle (~14 kB), has a more complex API surface, and — critically — is no longer under active development, with Meta winding down contributions around 2023. Jotai offers equivalent atomic semantics using object reference identity rather than string keys, a smaller bundle, a simpler API, and active community maintenance [1][12].

In summary, Jotai's combination of per-atom subscription granularity, a minimal API, Suspense-native async support, and a ~3.3 kB bundle makes it the most appropriate choice for a small-to-medium Next.js application that uses Firebase as its primary data layer and has no requirement for time-travel debugging or complex derived state graphs.

---

# References

[1] Jotai. "Introduction." https://jotai.org/docs/introduction. Accessed 2026.

[2] Jotai. "Core — atom." https://jotai.org/docs/core/atom. Accessed 2026.

[3] Jotai. "Core — useAtom." https://jotai.org/docs/core/use-atom. Accessed 2026.

[4] Jotai. "Core — Provider." https://jotai.org/docs/core/provider. Accessed 2026.

[5] Jotai. "Core — store." https://jotai.org/docs/core/store. Accessed 2026.

[6] Jotai. "Guides — Composing Atoms." https://jotai.org/docs/guides/composing-atoms. Accessed 2026.

[7] Jotai. "Guides — Persistence." https://jotai.org/docs/guides/persistence. Accessed 2026.

[8] Jotai. "Guides — Migrating to v2." https://jotai.org/docs/guides/migrating-to-v2. Accessed 2026.

[9] Jotai. "Utilities — atomWithStorage." https://jotai.org/docs/utilities/storage. Accessed 2026.

[10] Jotai. "Basics — Comparison." https://jotai.org/docs/basics/comparison. Accessed 2026.

[11] Jotai. "Basics — Concepts." https://jotai.org/docs/basics/concepts. Accessed 2026.

[12] Bose, Ivaylo. "Jotai vs. Recoil: What are the differences?" LogRocket Blog. https://blog.logrocket.com/jotai-vs-recoil-what-are-the-differences/. Accessed 2026.

[13] Zustand. "Comparison." https://zustand.docs.pmnd.rs/getting-started/comparison. Accessed 2026.
