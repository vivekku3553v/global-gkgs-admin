# Deploying Global GK GS Super Admin — end to end

Everything below runs from the `global-gkgs-admin/` folder on your own machine
(Cloud Functions cannot be deployed from the browser).

## 0. What you need

- Firebase CLI: `npm install -g firebase-tools`, then `firebase login`
- Node 20 (Cloud Functions runtime)
- The project is already pinned to `app-store-b5d17` in `.firebaserc`
- The three config values in `assets/js/firebase-config.js` (`apiKey`,
  `messagingSenderId`, `appId`) from Firebase Console → Project settings →
  General → Your apps

## 1. Hosting the panel

```bash
firebase deploy --only hosting
```

`firebase.json` publishes this folder (ignoring `backend/`, `README.md`,
`DEPLOY.md`) and leaves `super_admin.html` as the entry page. Open
`https://app-store-b5d17.web.app/super_admin.html`, sign in with the Super Admin
account and you land on the dashboard.

## 2. Security rules

```bash
firebase deploy --only database
```

This publishes `backend/database.rules.json`. **Read README section 5 first** —
the database is currently world-readable and these rules close that. Test in the
Rules Playground with a normal user uid and an admin uid before going live.

## 3. Cloud Functions

```bash
cd backend/functions
npm install
cd ../..
firebase deploy --only functions
```

Functions deployed:

| Function | Type | What it does |
|---|---|---|
| `adminAdjustWallet` | callable | Manual coin credit / debit — transaction on the wallet, ledger row, idempotency record, audit log |
| `razorpayWebhook` | HTTP | Verifies the Razorpay signature and marks the payment paid |
| `approvePayment` | callable | Admin approval of a payment that already has a Razorpay payment id |
| `sendNotification` | callable | In-app notification records + FCM push |
| `reviewCampaign` | callable | Approve / reject / pause / resume a campaign (blocks approval when payment is required and unpaid) |
| `setAdminRole` | callable | Add / edit an admin, with last-super-admin protection, mirrors custom claims |

### Secrets

```bash
firebase functions:secrets:set RAZORPAY_WEBHOOK_SECRET
```

Paste the webhook secret from Razorpay Dashboard → Settings → Webhooks, then
deploy again (the secret is bound to `razorpayWebhook`).

Point the Razorpay webhook at the URL printed by the deploy, e.g.
`https://us-central1-app-store-b5d17.cloudfunctions.net/razorpayWebhook`
(events: `payment.captured`, `payment.failed`).

### Region

The functions deploy to the default `us-central1`, which matches the panel's
callable calls with no extra config. To move to `asia-south1`, add
`setGlobalOptions({ region: 'asia-south1' })` in `backend/functions/index.js`
**and** change the client call to
`firebase.app().functions('asia-south1').httpsCallable('…')`.

## 4. Enable Email/Password sign-in

Firebase Console → Authentication → Sign-in method → Email/Password → Enable.
Create the Super Admin user in Authentication → Users, copy the UID, and make
sure `nodes/admins/{uid}` has:

```json
{ "active": true, "name": "…", "role": "super_admin", "superAdmin": true }
```

## 5. What the panel now does on its own vs through the functions

| Action | Where it runs | Notes |
|---|---|---|
| Block / unblock user | browser + rules | Atomic multi-path update; rules refuse writes from blocked accounts |
| Edit user profile | browser + rules | Only whitelisted fields; audit log row |
| Quiz / subject / chapter CRUD | browser + rules | Super Admin write only |
| Ad settings, placements, campaigns | browser + rules | Approve / pause also available through `reviewCampaign` |
| Banners, announcements, app settings, versions | browser + rules | Field-by-field updates |
| Manual wallet credit / debit | **`adminAdjustWallet`** | Wallet page button calls the function; shows a clear message if it is not deployed yet |
| Payment verification | **`razorpayWebhook` / `approvePayment`** | Payments page button calls `approvePayment`; refuses without a Razorpay payment id |
| Push notification | **`sendNotification`** | Notifications page tick-box "Also send FCM push" |
| Add admin | **`setAdminRole`** | Admin Management page calls it; falls back to a direct write when the function is absent |

## 6. Post-deploy checklist

1. Sign in at `/super_admin.html` → dashboard loads with real numbers.
2. `firebase deploy --only database` → open `…/nodes/users.json` in a private
   window: it must return *Permission denied* now.
3. Wallet page → ⋯ → *Manual credit / debit* → credit 10 coins to a test user →
   the wallet balance, `coin_transactions` and `admin_audit_logs` all change;
   repeat the same request (same id) → it is not applied twice.
4. Notifications page → send to yourself → the record appears; tick FCM push →
   the device receives it (only if a token exists under `nodes/users/{uid}/fcm_token`).
5. Admin Management → try to deactivate the only active Super Admin → blocked.
6. Audit Logs → every action above appears with the admin uid and timestamp.
