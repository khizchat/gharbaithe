# GharBaithe setup
1. Go to console.firebase.google.com and create a project.
2. Build > Authentication > Sign-in method: enable Email/Password.
3. Build > Firestore Database: create it (production mode). In the Rules tab, paste firestore.rules and Publish.
4. Project settings > Your apps > Web (</>): copy the values into cfg at the top of the script in index.html.
5. Admin: Authentication > Users > Add user. Email 03141661459@gharbaithe.app, password of your choice. Copy the User UID.
   In Firestore, create collection `admins` with a document whose ID is that UID (add any field, e.g. role: admin).
6. Put the site online: drag this folder onto app.netlify.com/drop.
7. Open the link on your phone > browser menu > Add to Home screen.
In the app, the admin signs in with 03141661459 and that password.
