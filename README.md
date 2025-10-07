# FoodieX - Mini Food Ordering App (Expo + Firebase)

A professional, minimal food ordering UI with real-time Firestore menu, cart, and checkout.

## Setup

1) Prerequisites
- Node.js LTS, npm
- Expo Go on your phone or Android emulator

2) Install deps
```bash
npm install
```

3) Firebase config
- Create a Firebase project
- Enable Firestore (in test mode for demo)
- Create a web app and copy config values
- Add to `app.json` → `expo.extra` or use Expo public env vars:
```json
{
  "expo": {
    "extra": {
      "EXPO_PUBLIC_FIREBASE_API_KEY": "...",
      "EXPO_PUBLIC_FIREBASE_AUTH_DOMAIN": "...",
      "EXPO_PUBLIC_FIREBASE_PROJECT_ID": "...",
      "EXPO_PUBLIC_FIREBASE_STORAGE_BUCKET": "...",
      "EXPO_PUBLIC_FIREBASE_MESSAGING_SENDER_ID": "...",
      "EXPO_PUBLIC_FIREBASE_APP_ID": "..."
    }
  }
}
```
Expo automatically injects `process.env.EXPO_PUBLIC_*` to the app.

4) Seed Firestore (collection: `menu`)
Example documents:
```json
{
  "name": "Margherita Pizza",
  "description": "Classic tomatoes, mozzarella, basil",
  "price": 10.99,
  "imageUrl": "https://images.unsplash.com/photo-1604908554075-1e42c1f1d7a9"
}
{
  "name": "Chicken Burger",
  "description": "Grilled chicken, lettuce, aioli",
  "price": 8.5,
  "imageUrl": "https://images.unsplash.com/photo-1550547660-d9450f859349"
}
```

## Run
```bash
npm run android
# or
npm start
```
Scan the QR with Expo Go.

## Screens
- Menu: real-time list from Firestore, add to cart
- Cart: adjust quantities, totals, clear
- Checkout: submit order to `orders` collection

## Screenshots
Add your screenshots to `screenshots/` and include them in your submission zip.

## Notes
- Cart is persisted with AsyncStorage
- Simple 5% service fee example
- Uses React Native Paper for a clean, modern UI

