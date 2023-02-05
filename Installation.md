# Requirements
* **Node**: 18 (LTS)
* **Firebase**: v9

# Usage
1. [Clone the repository](#clone-the-repository)
2. [Generate `env.local` for Firebase Web App](#generate-envlocal-for-firebase-web-app)
3. [Configure Firebase Authentication](#configure-firebase-authentication)
4. [Enable Cloud Functions for Firebase](#enable-cloud-functions-for-firebase)
5. [Run Project](#run-project)

## Clone the repository
```bash
git clone git@github.com:mbeps/next_discussion_platform.git
```
Or download the Zip archive file and extract it.

## Generate `env.local` for Firebase Web App
1. Go to [Firebase Console](https://console.firebase.google.com/) 
2. Create a project with any name
3. Select `Web` project from created project page
4. Give the web app any nickname
5. Firebase SDK will provide the necessary keys 
6. Copy the keys 1 by 1 and add them to a `env.local` file (`env.example` is provided)

## Configure Firebase Authentication
**This is required for the app to be able to authenticate users**
1. Go the Authentication section
![Screenshot from 2023-02-05 14-07-56](https://user-images.githubusercontent.com/58662575/216824411-827e6767-a18c-4d4c-b37c-66e01b0e8717.png)
2. Go to `Sign-In method` and `Add new provider` 
![Screenshot from 2023-02-05 14-08-07](https://user-images.githubusercontent.com/58662575/216824461-c427348a-ce92-4675-b0b8-c82b91f26238.png)
3. Add `Google`, `GitHub` and `Email/Password`


## Enable Cloud Functions for Firebase 
1. On the Firebase project console, go to the `Functions` section
![Screenshot from 2023-02-05 13-40-09](https://user-images.githubusercontent.com/58662575/216824614-67aa9530-9d83-4431-915f-dfe05f4b34ff.png)

2. Click on `Get Started` 
3. Install Firebase Tools using 
```bash
npm install -g firebase-tools
```
> You may need elevated privileges in which case you `sudo`
4. Initialize Firebase project
```bash
firebase init
```
5. On the terminal, select `Functions: Configure a Cloud Functions directory and its files` by pressing `Space` to select and `Enter` to submit
6. For `Please select an option:` select `Use an existing project`
7. For `Select a default Firebase project for this directory:`select the appropriate project
8. For `What language would you like to use to write Cloud Functions?` select `TypeScript`
9. For `Do you want to use ESLint to catch probable bugs and enforce style?` select `Y` (yes)
10. For `Do you want to install dependencies with npm now?` select `Y` (yes)
11. Deploy the functions to Firebase
```bash
firebase deploy --only functions
```

## Run Project
```bash
npm run dev
```