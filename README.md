# HotBox Website

Static booking website for HotBox - PC & PS Gaming Lounge, Thane.

## PS5 Pricing

- 1 player on PS5: Rs 100 per hour
- 2 players on one PS5: Rs 180 per hour

## Firebase Setup

1. Create a Firebase project.
2. Enable Firestore Database.
3. Create a Web App in Firebase project settings.
4. Paste the Web App config into `firebase-config.js`.
5. Install Firebase CLI if needed:

```bash
npm install -g firebase-tools
```

6. Login and deploy:

```bash
firebase login
firebase init
firebase deploy
```

The website saves bookings locally until `firebase-config.js` contains real Firebase values. After that, new bookings are also written to the `bookings` Firestore collection.
