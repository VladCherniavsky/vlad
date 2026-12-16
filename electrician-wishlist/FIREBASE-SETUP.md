# Shared wishlist setup

Use a **dedicated** Firebase project; do not overwrite security rules of an existing production database.
1. Open https://console.firebase.google.com/ and create a Firebase project (Analytics is optional).
2. Add a Web app. Copy its public Firebase web config object as JSON into `firebase-config.json`. Do not add a service account, private key, or admin credential.
3. Enable Authentication > Sign-in method > Anonymous. If needed, add vladcherniavsky.github.io under authorized domains. Do not enable automatic anonymous account cleanup while claims must remain editable.
4. Create a Cloud Firestore database in production mode. Publish the contents of `firestore.rules` under Firestore > Rules. These rules restrict writes to the 11 current item IDs and the claimant's UID. The app uses the electricianWishlistItems collection; documents are created on demand.
5. Refresh the GitHub Pages site on two separate browser profiles. Wait for the shared-status banner. Reserve an item in A; verify B sees it and cannot overwrite it. Mark bought in A; verify B sees it under "Купленные". Undo in A and verify B sees the item return. Check offline behaviour and reconnection.
6. Existing local purchases are not imported automatically. Ask the buyers to mark them again once sync is active, or set up their claims manually through the console with the correct UID. The same browser profile is required for visitors to undo their own reservations/purchases. An administrator can remove a claim in the console if that browser was lost.
7. Price edits and "В комплект" selections remain local. The public link has no access gate: anyone with anonymous access to the project can claim available items. This is appropriate only for a low-risk shared gift list, not a private or sensitive service. Consider App Check and quota monitoring if you share the link widely. No personal names or contact data are saved.

The GitHub Pages URL does not change. The app uses Firebase's modular CDN SDK and transactions; if connection fails, status controls are disabled rather than saving falsely shared purchases. An empty config retains clearly labelled local-only mode.
