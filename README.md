# Global GK GS — Super Admin Panel

**Phases 1–6 + Cloud Functions backend — complete** · v2.0.0 · 2026-12-27

A production-oriented Super Admin web panel for the Global GK GS quiz platform.
Plain HTML + CSS + Vanilla JavaScript, Firebase Compat SDK 10.14.1, Firebase
Authentication and Firebase Realtime Database (root path `nodes/`).

This is the complete panel: every sidebar item opens a working page (Phases
1–6) **and** the trusted backend is included — `backend/functions/index.js`
holds the six Cloud Functions the panel calls for anything financial or
privileged (manual wallet credit/debit, Razorpay webhook, payment approval,
FCM push, campaign review, admin roles). `DEPLOY.md` is the end-to-end deploy
runbook.

---

## 1. Files

```
global-gkgs-admin/
├── super_admin.html               Login page (Firebase Auth + Super Admin check)
├── dashboard.html                 Main dashboard (live KPIs, charts, date filters)
├── all_users.html                 Phase 2 — users table: search, filters, sort, pagination
├── user_profile.html              Phase 2 — user_profile.html?uid=… (all user sections)
├── edit_user.html                 Phase 2 — edit_user.html?uid=… (validated profile edit)
├── blocked_users.html             Phase 2 — blocked accounts only
├── user_reports.html              Phase 2 — user analytics
│
├── quizzes.html                   Phase 3 — quiz catalog table + publish/delete
├── quiz_builder.html              Phase 3 — create/edit quiz + questions
├── quiz_details.html              Phase 3 — read-only quiz detail + stats
├── subjects.html                  Phase 3 — subjects CRUD
├── chapters.html                  Phase 3 — chapters CRUD
├── quiz_attempts.html             Phase 3 — all attempts + accuracy
├── quiz_statistics.html           Phase 3 — quiz_stats metrics
│
├── wallet.html                    Phase 4 — wallet list (read-only balances)
├── transactions.html              Phase 4 — coin ledger
├── payments.html                  Phase 4 — sponsorship payments (read-only)
│
├── referrals.html                 Phase 5 — referral network
├── advertisements.html            Phase 5 — ad settings, placements, campaigns
├── advertisers.html               Phase 5 — sponsor accounts
├── notifications.html             Phase 5 — send in-app notifications + history
│
├── banners.html                   Phase 6 — home banners CRUD
├── announcements.html             Phase 6 — announcements CRUD
├── content.html                   Phase 6 — daily quiz, exam categories, feedback, reports
├── app_settings.html              Phase 6 — app_config, coins, maintenance, versions
├── admin_management.html          Phase 6 — admins + last-super-admin guard
├── audit_logs.html                Phase 6 — admin_audit_logs (read-only)
├── reports.html                   Phase 6 — 8 CSV reports
│
├── assets/
│   ├── css/
│   │   ├── style.css              Design system (white + very light sky blue)
│   │   └── responsive.css         Tablet + mobile layout, off-canvas sidebar
│   ├── js/
│   │   ├── firebase-config.js     Firebase config + app init (FILL IN apiKey etc.)
│   │   ├── auth-guard.js          Per-page Super Admin verification + redirect
│   │   ├── admin-layout.js        Shared sidebar, topbar, profile dialog, logout
│   │   ├── database-service.js    Every DB path + dashboard aggregation
│   │   ├── notifications.js       Toasts + confirmation dialog
│   │   ├── utilities.js           Formatting, date ranges, CSV download
│   │   ├── charts.js              Dependency-free SVG line / bar / h-bar charts
│   │   ├── login.js               super_admin.html controller
│   │   ├── users-service.js       Phase 2 — users, profile bundle, block/unblock
│   │   ├── user-moderation.js     Phase 2 — block/unblock dialog with reason
│   │   ├── page-users.js          Phase 2 — all_users.html + blocked_users.html
│   │   ├── page-user-profile.js   Phase 2 — user_profile.html
│   │   ├── page-edit-user.js      Phase 2 — edit_user.html
│   │   └── page-user-reports.js   Phase 2 — user_reports.html
│   └── images/                    (empty — icons are inline SVG in admin-layout.js)
│
├── firebase.json                  Hosting + functions + database rules config
├── .firebaserc                    default project: app-store-b5d17
├── DEPLOY.md                      End-to-end deploy runbook
│
└── backend/
    ├── database.rules.json        Realtime Database security rules (see section 5)
    ├── README.md                  Backend notes + function contracts
    └── functions/
        ├── index.js               6 Cloud Functions (see section 3f)
        └── package.json           firebase-admin + firebase-functions (Node 20)
```

---

## 2. Setup (5 minutes)

1. **Firebase config** — open `assets/js/firebase-config.js` and replace the three
   placeholders with values from Firebase Console → Project settings → General →
   Your apps → Web app:

   ```js
   apiKey: "YOUR_API_KEY",
   messagingSenderId: "YOUR_MESSAGING_SENDER_ID",
   appId: "YOUR_APP_ID"
   ```
   `authDomain`, `databaseURL`, `projectId`, `storageBucket` are already set to
   project `app-store-b5d17`.

   Never put a service-account key, FCM server key or Razorpay secret in this file.

2. **Enable Email/Password sign-in** — Firebase Console → Authentication →
   Sign-in method → Email/Password → Enable. Create the Super Admin user in
   Authentication → Users, then copy its UID.

3. **Confirm the admin record** — in Realtime Database the uid must exist at
   `nodes/admins/{uid}` with:

   ```json
   { "active": true, "name": "…", "role": "super_admin", "superAdmin": true }
   ```
   (`role: "super_admin"` OR `superAdmin: true` — either one passes.)

4. **Publish security rules** — Realtime Database → Rules → paste
   `backend/database.rules.json` → Publish. **Read section 5 first** — the
   database is currently readable by anyone without signing in.

5. **Serve the folder** over HTTPS (Firebase Hosting, Netlify, any static host).
   Opening the HTML files directly from `file://` works for layout testing but
   Firebase Auth requires an authorised domain (`localhost` and the Firebase
   Hosting domain are already authorised).

6. Sign in at `super_admin.html` → you land on `dashboard.html`.

---

## 3. What Phase 1 delivers

| Requirement | Where |
|---|---|
| Firebase App + Auth + RTDB init (Compat 10.14.1) | `assets/js/firebase-config.js`, `<script>` tags in both HTML files |
| Super Admin login, non-admins signed out | `super_admin.html`, `assets/js/login.js` |
| Per-page authorisation (not just on login) | `assets/js/auth-guard.js` on every protected page |
| Shared sidebar + topbar, collapsible, mobile drawer | `assets/js/admin-layout.js` |
| Dashboard overview — 16 KPIs, 8 charts, date filters, quick actions, recent activity | `dashboard.html` |
| Loading / empty / error states | skeletons on KPI cards, `Charts.empty()`, warning banner, toasts |
| Security rules + indexes | `backend/database.rules.json` |
| Immutable admin audit log (login events) | `nodes/admin_audit_logs` via `GKGSDB.logAdminAction()` |

Sidebar entries for Phase 3–6 modules are visible but disabled and tagged
**Soon** — there are no dead links. `My Profile` and `Logout` work today.

## 3a. What Phase 2 delivers — User Management

| Requirement | Where |
|---|---|
| All Users table (profile, name, username, email, phone, state, gender, UID, registered, status, role, actions) | `all_users.html` + `assets/js/page-users.js` |
| Filters: search (name/username/email/phone/UID), state, gender, status, role, registration date range; reset; count | same |
| Sorting on name, username, state, registration date, status | same |
| Pagination (10/25/50/100 per page, page numbers, showing X–Y of Z) | same |
| Row actions: view profile, edit profile, block/unblock, view wallet, quiz history, transactions, referrals | same |
| Export CSV of the filtered list | same |
| User Profile page (`user_profile.html?uid=…`) | `assets/js/page-user-profile.js` |
| Sections: personal info, performance overview, wallet overview, quiz history + accuracy trend, transaction history, referral history, moderation history, login history (only if tracked) | same |
| Edit User page (`edit_user.html?uid=…`) with validation; UID and email are read-only | `assets/js/page-edit-user.js` |
| Block / Unblock with mandatory reason, admin UID, timestamp, moderation history | `assets/js/user-moderation.js`, `GKGSUsers.setStatus()` |
| Blocked Users page | `blocked_users.html` |
| User Reports (user analytics: registrations, state/gender/role/exam split, most active, wallet, referrals) | `user_reports.html` + `assets/js/page-user-reports.js` |

### Blocking schema (proposed and implemented)

`nodes/users/{uid}` keeps `account_status` as the source of truth (the field the
app already reads). A block writes three places in **one atomic multi-path update**:

```json
"nodes/users/{uid}": {
  "account_status": "blocked",
  "moderation": {
    "status": "blocked",
    "reason": "spam / abuse …",
    "admin_uid": "<admin uid>",
    "admin_email": "<admin email>",
    "timestamp": 1798…,
    "previous_status": "active"
  },
  "updated_at": 1798…
},
"nodes/user_moderation/{uid}/{pushId}": {
  "action": "block",              // or "unblock"
  "reason": "…",
  "admin_uid": "…", "admin_email": "…",
  "timestamp": 1798…,
  "previous_status": "active",
  "new_status": "blocked",
  "result": "success"
}
```

An `admin_audit_logs` row (`user_block` / `user_unblock`) is added as a best-effort
second write. **No user record is ever deleted.**

**Enforcement.** Setting the flag is not enough on its own, so the rules file now
also refuses *every* client write from a blocked account
(`root.child('nodes/users').child(auth.uid).child('account_status').val() !== 'blocked'`)
for `users/{uid}`, `quiz_attempts/{uid}`, `user_saved_quizzes/{uid}`,
`user_info/{uid}`, `referral_list/{uid}`, `feedback`, `reports`,
`quiz_approval_queue` and `user_created_quiz_requests`. The mobile app must
additionally check `account_status` at sign-in and sign the user out — that part
lives in the app, not in this panel.

### New node created by Phase 2

`nodes/user_moderation/{uid}/{pushId}` — append-only moderation history, read and
write restricted to Super Admins in `backend/database.rules.json`.

---

## 3b. Phase 3 — Quiz Management

| Page | What it does | Paths |
|---|---|---|
| `quizzes.html` | Catalog table with exam/subject/type/difficulty/status filters, sort, pagination, publish ↔ draft toggle, delete with confirmation, CSV | `nodes/quiz_catalog/example/{key}` |
| `quiz_builder.html[?id=]` | Create or edit a quiz (catalog + `quiz_details`), then add / edit / delete its questions in one modal (question, options A–D, correct option, explanation, order) | `quiz_catalog`, `quiz_details`, `quiz_questions`, `quiz_options`, `quiz_answers` — all under `example/{quizKey}` |
| `quiz_details.html?id=` | Read-only quiz card, `quiz_stats` figures, question list with the correct option highlighted | `quiz_stats/example/{quizKey}` |
| `subjects.html` | Add / edit / activate / delete subjects; quiz count per subject | `nodes/subjects/example/{subject_id}` |
| `chapters.html` | Add / edit / activate / delete chapters, filtered by subject | `nodes/chapters/example/{chapter_id}` |
| `quiz_attempts.html` | All attempts flattened from every uid, accuracy computed from `quiz_answers`, filters, CSV | `nodes/quiz_attempts/{uid}/{attemptId}` |
| `quiz_statistics.html` | Views, attempts, completions, completion rate, ratings; top-8 charts; CSV | `nodes/quiz_stats/example/{quiz_id}` |

A new quiz gets key `quiz_<timestamp>` and `quiz_id = <timestamp>` (the same
pattern the app already used for `quiz_1798187197775`). Deleting a quiz clears
its catalog, details, questions, options, answers and stats rows — **attempts are
kept**. `question_count` on the catalog card is refreshed after every question
change.

## 3c. Phase 4 — Finance

- `wallet.html` — totals (coins, deposit, winning, bonus) and a wallet table;
  spendable = deposit + winning, bonus shown separately.
- `transactions.html` — the whole coin ledger with type/source/date filters, CSV.
- `payments.html` — reads `nodes/sponsorship/payments` (template only today, so
  it shows an empty state). Read-only by design.

## 3d. Phase 5 — Growth

- `referrals.html` — referrers, referred users, referral bonus rows
  (`coin_transactions` source `referral_reward`), top-referrer charts, CSV.
- `advertisements.html` — ad serving settings form (`sponsorship/settings`),
  placements table with enable/disable + ad-serving on/off + edit dialog, and a
  campaigns table with **Approve / Reject / Pause / Resume** (writes
  `approval_status`, `approved_by`, `approved_at`, `status`).
- `advertisers.html` — sponsor accounts with approve / reject / verify.
- `notifications.html` — compose a notification for **all users**, **selected
  UIDs** or **a state**; one record is written per recipient at
  `nodes/notifications/example/{uid}/{id}`; history table with read/unread.

## 3e. Phase 6 — Content & System

- `banners.html`, `announcements.html` — CRUD for `nodes/banners/example` and
  `nodes/announcements/example`.
- `content.html` — four tabs: daily quiz pointer (`nodes/daily_quiz/example/{date}`),
  exam categories (edit/activate), help & support (`nodes/feedback`, mark
  reviewed/resolved), content reports (`nodes/reports`, resolve/dismiss).
- `app_settings.html` — four forms: app (`app_config/example`), coin settings
  (`app_config/coins_settings`), maintenance (`maintenance/example`), versions
  (`app_versions/example`). Every save is written field-by-field and logged.
- `admin_management.html` — list admins, add an admin by existing Firebase Auth
  UID, edit role/superAdmin/active. **The last active Super Admin cannot be
  deactivated or demoted** (guarded in the page and reported with a toast).
- `audit_logs.html` — read-only `nodes/admin_audit_logs` with action/date/search
  filters and CSV export.
- `reports.html` — eight CSV reports (users, quizzes, performance, wallet,
  transactions, referrals, advertisements, payments) with an optional date range.

## 3f. The Cloud Functions backend (implemented)

`backend/functions/index.js` — Node 20, firebase-functions v2, firebase-admin.
Every callable re-checks `nodes/admins/{uid}` in the function (a client flag is
never trusted) and writes an `admin_audit_logs` row.

| Function | Type | What it does | Called from |
|---|---|---|---|
| `adminAdjustWallet` | callable | Manual coin credit / debit: `transaction()` on `wallet_summary/example/{uid}`, ledger row in `coin_transactions/example/{uid}`, idempotency record in `admin_wallet_adjustments/{requestId}`, audit row. Refuses bonus debits and negative buckets. | `wallet.html` → ⋯ → *Manual credit / debit* |
| `razorpayWebhook` | HTTPS | Verifies `X-Razorpay-Signature` with HMAC-SHA256 over the raw body (secret `RAZORPAY_WEBHOOK_SECRET`), finds the payment by `razorpay_order_id`, marks it paid / failed, sets the campaign `payment_status`, logs the event | Razorpay dashboard |
| `approvePayment` | callable | Marks a sponsorship payment paid — only if the record already carries a Razorpay payment id; sets campaign `payment_status` | `payments.html` → ⋯ → *Verify payment* |
| `sendNotification` | callable | Writes the in-app records for the target uids **and** sends FCM (`sendEachForMulticast`, tokens read from `nodes/users/{uid}/fcm_token` or `nodes/user_tokens/{uid}/token`) | `notifications.html` → *Also send FCM push* |
| `reviewCampaign` | callable | Approve / reject / pause / resume a campaign; blocks approval when `payment_required` and unpaid | alternative to the page's own approve/pause buttons |
| `setAdminRole` | callable | Adds / edits an admin in `nodes/admins/{uid}`, refuses to remove the last active Super Admin, verifies the Firebase Auth user exists, mirrors `{ admin, superAdmin, adminActive }` custom claims | `admin_management.html` (falls back to a direct write if the function is not deployed) |

The client calls them through `assets/js/functions-client.js`
(`AdminFunctions.call(name, data)`), which turns "function not deployed" into a
plain-English message instead of a silent failure. Deploy steps, secrets and the
region note are in `DEPLOY.md`.

## 4. Database schema observed in the live project

Read from the project's REST endpoint before writing any code. **Most content
nodes wrap their real entries in an `example` container** and carry `path` /
`purpose` documentation strings next to them — `GKGSDB.unwrap()` handles both
shapes, so the panel works whether data sits directly under the node or inside
`example/`.

| Path | Shape | Used by dashboard |
|---|---|---|
| `nodes/admins/{uid}` | `active`, `name`, `role`, `superAdmin` | auth check, admin count |
| `nodes/users/{uid}` | `name, username, email, phone, state, gender, role, account_status, create_at, updated_at, referral_code, profile_image` | users KPIs, registration chart |
| `nodes/quiz_catalog/example/{key}` | `quiz_id, title, status, active, exam_id, subject_id, chapter_id, quiz_type, difficulty, duration, is_paid, price, question_count, createdAt, creator_id, views` | quiz KPIs |
| `nodes/quiz_stats/example/{quiz_id}` | `attempt_count, average_rating, rating_count, total_completions, total_views` | total views |
| `nodes/quiz_attempts/{uid}/{attemptId}` | `attempt_id, quiz_id, quiz_title, exam_id, total_q, attempted_q, skip_q, completed, elapsed_millis, createdAt, updatedAt, answers` | attempts, completions, charts, recent activity |
| `nodes/wallet_summary/example/{uid}` | `balance, deposit_balance, winning_balance, bonus, updatedAt` | wallet coins |
| `nodes/coin_transactions/example/{uid}/{txId}` | `amount, balance_after, created_at, description, reference_id, source, type` | wallet transaction trend |
| `nodes/referral_list/{referrerUid}/{newUid}` | — | **node not present in the database yet** → card shows "—" |
| `nodes/sponsorship/{placements,ad_serving,settings,campaigns,creatives,payments,sponsors,enquiries,audit_logs,analytics}` | campaigns carry `approval_status`, `status`, `budget`; only `_template` records exist today | pending campaigns, active ads, campaign chart |
| `nodes/subjects/example/{subject_id}` | `subject_id, name, naam, subtitle, active, order` | popular subjects |
| `nodes/app_config` | `example: {app_name, maintenance_mode, support_email…}`, `coins_settings`, `developer` | system status |
| `nodes/maintenance`, `nodes/app_versions` | `example: {enabled, message}` / `{version_name, latest_version, minimum_version, force_update}` | system status |
| `nodes/admin_audit_logs/{logId}` | **new node created by this panel** — append-only | audit trail (login) |

### Definitions used on the dashboard

- **Active user** = `account_status` is not `blocked`/`suspended` and no `blocked: true` flag.
- **Published quiz** = `status` is `approved` or `published`; **draft** = `status === "draft"`.
- **Total wallet coins** = sum of `balance` (falls back to `deposit_balance + winning_balance`
  when `balance` is missing). Deposit, winning and bonus are shown separately in the card note.
  Bonus coins are never added to spendable balance.
- **Views ≠ attempts**: views come from `quiz_stats.total_views`; attempts are counted
  from `quiz_attempts`.
- **Popular subjects / quizzes** are computed from real `quiz_attempts` records
  (`quiz_id` is matched to `quiz_catalog` with the `quiz_` prefix normalised, because the
  catalog stores both `1001` and `"1001"` style ids).
- **Pending payment requests** reads `nodes/sponsorship/payments` (status `pending`,
  `created`, `initiated`). There is no user payment (Razorpay) node in the database yet,
  so the card stays at 0 until that schema exists (Phase 4).
- **Revenue trend** stays an empty state on purpose: no financial records exist yet.
- The documented sample record `USER_UID_001` (wallet + coin transactions) is excluded
  from all totals (`PLACEHOLDER_KEYS` in `database-service.js`).

---

## 5. Security — read before publishing rules

### Finding: the database is currently world-readable

`https://app-store-b5d17-default-rtdb.firebaseio.com/nodes.json` returns the whole
`nodes` tree without any authentication, including `users` (email, phone),
`admins`, `wallet_summary` and `coin_transactions`. Anyone with the database URL
can read all of it today. Publishing `backend/database.rules.json` closes this.

### What the proposed rules do

- Default deny at the root, at `nodes` and at every unlisted node.
- **Super Admin check** (same expression everywhere):
  `auth != null && nodes/admins/{auth.uid}.active === true && (role === 'super_admin' || superAdmin === true)`.
- **Super Admin only (read)**: `users` (all), `wallet_summary`, `coin_transactions`,
  `quiz_attempts` (all), `referral_list`, `admin_audit_logs`, `sponsorship/payments`,
  `sponsorship/sponsors`, `sponsorship/enquiries`, `sponsorship/audit_logs`,
  `teacher_users`, `admin_users`, `analytics`, `feedback`, `reports`,
  `quiz_approval_queue`, `user_created_quiz_requests`.
- **Self-access kept for the app**: a user can read/write their own
  `users/{uid}` (but cannot change `role` or `account_status`), own
  `quiz_attempts/{uid}`, own `wallet_summary`/`coin_transactions` (read only) and
  own `referral_list/{uid}` branch.
- **Public read kept as today** for catalog/content nodes the app loads before
  login: `quiz_catalog`, `quiz_details`, `quiz_questions`, `quiz_options`,
  `quiz_answers`, `quiz_stats`, `subjects`, `chapters`, `exam_categories`,
  `daily_quiz`, `announcements`, `banners`, `notifications`, `app_config`,
  `maintenance`, `app_versions`, `states`, `mock_tests`, leaderboards, and the
  ad-serving parts of `sponsorship` (`placements`, `ad_serving`, `settings`,
  `creatives`, `campaigns`, `analytics`).
- **Wallet and coin ledger are not client-writable** (`wallet_summary`,
  `coin_transactions` → `.write: false`), matching the note stored in the database
  itself ("Client direct writes prohibited"). All coin changes must go through
  Cloud Functions (Phase 4) — never a frontend balance write.
- **`admin_audit_logs` is append-only**: a Super Admin can create an entry
  (`!data.exists()`) and cannot update or delete one from the dashboard.
- **Indexes** added via `.indexOn`: `users.create_at`, `quiz_attempts/{uid}.createdAt`
  and `.quiz_id`, `coin_transactions/{container}/{uid}.created_at`,
  `quiz_catalog.status/subject_id/exam_id/createdAt`, `quiz_stats.attempt_count/total_views`,
  `chapters.subject_id/order`, `quiz_questions.quiz_id`, `quiz_options.quiz_id`,
  `quiz_answers.quiz_id`, `banners.order`, `subjects.order`, `exam_categories.order`,
  `admin_audit_logs.timestamp`.

### Before you publish — check these

1. **Test in the Rules Playground** with a real user uid and a real admin uid.
2. If the mobile app writes to a path this file locks (for example it writes
   `quiz_attempts/{uid}` — allowed — or reads `users` for a leaderboard — not
   allowed), add the narrowest rule that restores it.
3. Client-side checks are never sufficient on their own: the rules above are the
   real enforcement. Anything financial (manual credit/debit, payment approval,
   campaign approval) must additionally run in Cloud Functions with an admin
   token check — see `backend/README.md`.

---

## 6. Other issues noticed in the live data (not changed)

- `nodes/quiz_catalog/example/quiz_1001` and `quiz_1003` both have `quiz_id: 1001`
  (1001 is numeric in one record, string `"1001"` in another). Quiz ids should be
  unique; Phase 3 (Quiz Management) will need a de-duplication decision.
- `nodes/quiz_answers/quiz_1798187197775` sits at the top level of `quiz_answers`
  instead of inside the `example` container. `unwrap()` merges both, but the
  writer should be made consistent.
- `nodes/wallet_summary/example` mixes the documented sample (`USER_UID_001`,
  balance 2500) with a real wallet. The sample is excluded from totals in code;
  delete it in the console when convenient.
- `nodes/quiz_stats/example/quiz_1001` holds the documentation sample values
  (`attempt_count: 1250`, `total_views: 2300`). It is indistinguishable from real
  data in the live path and is counted in **Total quiz views** — replace or
  delete it in the console.
- `nodes/referral_list` does not exist yet, so the referrals card reads "—".
- `nodes/coin_transactions` has only the documented sample transactions.

---

## 7. Performance notes

- One parallel read per node on load (`Promise.all`), no realtime listeners are
  attached on the dashboard, so nothing leaks when you leave the page.
- Reads are scoped to the nodes the dashboard actually needs.
- For a large database, whole-node reads of `quiz_attempts`, `users` and
  `coin_transactions` will become expensive. RTDB has no server-side count, so
  the scalable path is Cloud Functions maintaining counters at e.g.
  `nodes/analytics/summary/{date}` and the dashboard reading that. Not built in
  Phase 1 (it needs a new schema — tell me before I add one).
- The date filter re-queries the same nodes; totals (all-time) never change with
  the filter, only the "in range" notes and the time-series charts do.
- Phase 2 reads whole nodes for `coin_transactions`, `wallet_summary` and
  `quiz_answers` (the profile page needs the answer keys to score attempts, and
  those two ledger nodes store data under `example/{uid}`). For a large database
  these are the first reads to move behind Cloud Functions or a per-user index.
  `GKGSUsers.loadUsers()` caches the user list in memory for 60 s and is
  invalidated after any edit or block.

---

## 8. Test checklist — Phase 2 (after Phase 1 works)

1. `all_users.html` lists every account in `nodes/users`; the count matches.
2. Search by name / username / email / phone / UID narrows the table.
3. State, gender, status, role and date filters combine; Reset clears them.
4. Click a column header — it sorts; click again to reverse.
5. Change rows per page and page through; "Showing X–Y of Z" updates.
6. Open the ⋯ menu: View profile, Edit profile, Block/Unblock, wallet, quiz
   history, transactions, referrals all land on the right section.
7. Block a user → dialog requires a reason → status badge turns Blocked →
   `nodes/users/{uid}/account_status` is `blocked`, `nodes/user_moderation/{uid}`
   has one row, `nodes/admin_audit_logs` has a `user_block` row.
8. `blocked_users.html` now lists that user; Unblock restores `active`.
9. `user_profile.html?uid=…` shows wallet (deposit/winning/bonus), attempts with
   accuracy, transactions, referrals and the moderation timeline.
10. `edit_user.html?uid=…`: invalid phone / username is rejected; saving writes
    only changed fields and redirects back with a success toast.
11. `user_reports.html` charts match the dashboard totals.
12. Export CSV on both pages downloads a file with the filtered rows.

## 8a. Test checklist — Phases 3–6

1. `quizzes.html`: filter by exam/subject/type, sort, open ⋯ → Publish/Unpublish
   flips `status`; Delete asks first and removes the quiz from all content nodes.
2. `quiz_builder.html`: create a quiz → it redirects to `?id=…` → add a question
   → it appears with its options and the correct one highlighted → `question_count`
   on the catalog card updates.
3. `subjects.html` / `chapters.html`: add, edit, activate/deactivate, delete.
4. `quiz_attempts.html`: rows from every user, accuracy filled where an answer key
   exists; filters and CSV work.
5. `quiz_statistics.html`: views are never added to attempts; top-8 charts match
   the table.
6. `wallet.html` / `transactions.html`: totals and ledger; the manual adjust button
   is disabled with a tooltip.
7. `advertisements.html`: change a setting and save; toggle a placement; approve /
   pause a campaign.
8. `notifications.html`: send to all users → history grows by one row per user.
9. `app_settings.html`: save each of the four forms; reload shows the new values.
10. `admin_management.html`: try to deactivate the only active Super Admin → blocked.
11. `audit_logs.html`: the actions you just performed appear as new rows.
12. `reports.html`: each button downloads a CSV with the expected columns.

## 9. Test checklist — Phase 1 (after you fill in the config)

1. Open `super_admin.html` → the config warning is hidden, the form is enabled.
2. Wrong password → "Incorrect email or password."
3. Sign in with a normal user account → signed out, "not an active Super Admin".
4. Sign in with the Super Admin → `dashboard.html`, sidebar + topbar visible.
5. Reload the dashboard while signed out (in a new tab) → redirected to login.
6. Set `nodes/admins/{uid}.active` to `false` → next reload signs you out.
7. KPIs show real values (1 user, 4 quizzes, 4 attempts, 3 completions…).
8. Change the range (Today / Yesterday / Last 7 / Last 30 / This month / Custom).
9. Refresh → success toast; Export CSV → file downloads.
10. Collapse the sidebar (desktop), open it as a drawer at < 900 px width.
11. Log out → confirmation dialog → back at login.

---

## 10. Remaining work (yours to run)

- **Deploy** — `firebase deploy --only hosting,database,functions`, set the
  `RAZORPAY_WEBHOOK_SECRET` secret, point the Razorpay webhook at the function
  URL. Full runbook: `DEPLOY.md`.
- **Rules test** — publish `backend/database.rules.json` and run the Rules
  Playground checks. `nodes/notifications` is still publicly readable (as it is
  today) — narrow it to owner-or-admin once the app's read path is confirmed.
- **FCM device tokens** — the user record has no token field yet;
  `sendNotification` looks for `nodes/users/{uid}/fcm_token` (or
  `nodes/user_tokens/{uid}/token`). Save the token there from the mobile app.
- **Advertiser wallet** — the database has no advertiser-wallet node yet; the
  webhook updates the payment and campaign records only. Add the node before
  crediting advertiser coins.
