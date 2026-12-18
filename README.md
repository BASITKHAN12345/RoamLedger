# RoamLedger setup

RoamLedger uses Firebase Anonymous Authentication and Cloud Firestore to sync groups and expenses across devices. The Firebase web configuration is already added to `index.html`.

## Firebase setup

1. In Firebase Console, open **Authentication → Sign-in method** and enable **Anonymous**.
2. Create a **Cloud Firestore** database in production mode.
3. Open Firestore **Rules**, replace the rules with the rules below, and click **Publish**.

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /groups/{code} {
      // A signed-in app user can look up a group using its 6-character invite code.
      allow get: if request.auth != null;
      // Group lists must be queried with memberUids array-contains the signed-in UID.
      allow list: if request.auth != null
                  && resource.data.memberUids.hasAny([request.auth.uid]);
      // Only the creator can create a group containing their own UID.
      allow create: if request.auth != null
                    && request.auth.uid in request.resource.data.memberUids
                    && request.resource.data.ownerUid == request.auth.uid;
      // Existing members can update. A new member can only add their own UID and member entry.
      allow update: if request.auth != null && (
        request.auth.uid in resource.data.memberUids
        || (request.auth.uid in request.resource.data.memberUids
            && !(request.auth.uid in resource.data.memberUids)
            && request.resource.data.diff(resource.data).affectedKeys()
                 .hasOnly(['memberUids', 'members']))
      );
      // Only the group creator can delete the group.
      allow delete: if request.auth != null
                    && resource.data.ownerUid == request.auth.uid;
    }
  }
}
```

**Important:** The 6-character code is an invitation secret. Share it only with people you want in the group. Anonymous Authentication identifies a browser/device, not a verified real-world person.

## Run and publish

The app uses Firebase's browser ES modules, so run it from a web server or host it over HTTPS; opening `index.html` directly as a `file://` page may not work. You can publish the `index.html` and `style.css` files using GitHub Pages, Netlify, or Firebase Hosting. Keep both files in the same folder.

On each phone or computer, open the same hosted link, enter a name and mobile number, and join using the group's code. Groups and expenses sync live. The profile name/number is stored locally on each device; Firebase Anonymous Authentication is used for cloud access.

## Free usage

Firebase offers a no-cost Spark plan with usage limits. It is not unlimited or guaranteed free forever; check the Firebase pricing and quota pages as your app grows.
