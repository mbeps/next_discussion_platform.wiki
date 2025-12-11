# **Requirements**

These are the components needed to run the project:

  * **Node**: 20 (LTS)
  * **Yarn**: 1.22+
  * **Firebase**: v12

# **Local Project Environment**

## Step 1: **Clone the project locally**

To clone the project repository to your local machine, open a terminal and run:

```sh
git clone https://github.com/mbeps/next_discussion_platform.git
```

## Step 2: **Set up the environment**

1.  Navigate to the project directory:

    ```sh
    cd next_discussion_platform
    ```

2.  Copy the `.env.example` file and rename it to `.env.local`:

    ```sh
    cp .env.example .env.local
    ```

3.  Open the `.env.local` file and populate it with the required Firebase secrets (obtained in Step 3.2).

## Step 3: **Set up Firebase**

These are step-by-step instructions on how to configure Firebase for the Next.js application. It covers obtaining Firebase secrets, enabling authentication methods, setting up the Firestore database and indexing, configuring storage, and enabling cloud functions.

### Step 3.1: **Create a Firebase project**

1.  Go to the [Firebase Console](https://console.firebase.google.com/).
2.  Click on "Add project" to create a new Firebase project.
3.  Fill in the required details, enable Google Analytics if desired, and create the project.

### Step 3.2: **Obtain Firebase secrets and add them to the `.env.local` file**

1.  In your Firebase project, go to "Project settings" by clicking on the gear icon in the top left corner.

2.  In the "General" tab, scroll down to the "Your apps" section and click on the "\</\>" icon to add a web app.

3.  Fill in the app details and register the app.

4.  After registering, you will be provided with a Firebase SDK configuration object. Copy the values of `apiKey`, `authDomain`, `projectId`, `storageBucket`, `messagingSenderId`, and `appId`.

5.  Open the `.env.local` file in your Next.js project and populate it with the copied Firebase secrets:

    ```env
    NEXT_PUBLIC_FIREBASE_API_KEY=<your-api-key>
    NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=<your-auth-domain>
    NEXT_PUBLIC_FIREBASE_PROJECT_ID=<your-project-id>
    NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=<your-storage-bucket>
    NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=<your-messaging-sender-id>
    NEXT_PUBLIC_FIREBASE_APP_ID=<your-app-id>
    ```

### Step 3.3: **Enable authentication methods**

These are required to allow you to authenticate into the app using these providers:

1.  In your Firebase project, go to the "Authentication" section from the left-side menu.
2.  Click on the "Sign-in method" tab.
3.  Enable and configure the desired sign-in providers, such as GitHub, Google, and Email/Password.

**For GitHub authentication:**

  * Go to [GitHub Developer settings](https://github.com/settings/developers).
  * Click on "New OAuth App" and fill in the required details. Use the "Authorized callback URL" provided by Firebase.
  * After registering, copy the "Client ID" and "Client Secret".
  * Paste them into the GitHub authentication configuration in Firebase.

**For Google authentication:**

  * Click on "Google" in the sign-in providers list in Firebase.
  * Enable the provider and fill in the required details, such as the "Project support email".
  * Save the changes.

### Step 3.4: **Set up Firestore database and indexing**

Firebase indexing is used to improve query performance. The project requires specific indexes for feeds and comments.

1.  In your Firebase project, go to the "Firestore Database" section from the left-side menu.
2.  Click on "Create database" and choose the location (e.g., `us-central1`).
3.  In the "Indexes" tab, click on "Add index" and set up the following three indexes:

| Collection ID | Fields Indexed |
| :--- | :--- |
| `posts` | `communityId` Ascending `createdAt` Descending `__name__` Descending |
| `comments` | `postId` Ascending `createdAt` Descending `__name__` Descending |
| `posts` | `communityId` Ascending `createTime` Descending `__name__` Descending |

### Step 3.5: **Set up Firebase Storage**

This is required to allow Firebase to store post images.

1.  In your Firebase project, go to the "Storage" section from the left-side menu.
2.  Click on "Get started" and follow the prompts to set up a Cloud Storage bucket.

### Step 3.6: **Set up Cloud Functions**

These cloud functions manage user data syncing and cleanup of saved posts.

1.  Install Firebase tools globally (if not already installed):

    ```sh
    npm install -g firebase-tools
    ```

2.  Log in to Firebase:

    ```sh
    firebase login
    ```

3.  In your Next.js project directory, initialize the Firebase project:

    ```sh
    firebase init
    ```

    When prompted:

      * Select `Functions: Configure a Cloud Functions directory and its files`.
      * Choose `Use an existing project` and select the project you created.
      * Choose `TypeScript` as the language.
      * Select `Y` for using ESLint.
      * Select `Y` to install dependencies.

4.  Navigate to the `functions` directory:

    ```sh
    cd functions
    ```

5.  Install dependencies and build the TypeScript code:

    ```sh
    yarn install
    yarn build
    ```

6.  Deploy the cloud functions to Firebase:

    ```sh
    firebase deploy --only functions
    ```

## Step 4: **Run the Next.js project**

1.  In your terminal, navigate back to the root of the project directory:

    ```sh
    cd ..
    ```

2.  Install the required dependencies using Yarn:

    ```sh
    yarn install
    ```

3.  Run the development server:

    ```sh
    yarn dev
    ```

The project should now be running on `http://localhost:3000`.