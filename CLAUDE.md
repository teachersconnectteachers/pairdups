# CLAUDE.md — PairdUps

> Persistent context for Claude Code. Loads at the start of every session.
> Place this file in the **repo root**. Keep it up to date as work progresses.

## What PairdUps is

PairdUps is a PWA (pairdups.com, hosted on Vercel) where users post short
activity listings ("PairdUps") and browse a Discover feed to send join
requests. It's an activity-partner matcher — think Bumble BFF + Meetup.
Features: messaging, three tiers (Free / Premium $4.99 / Gold $9.99 via Stripe),
gamification (XP + badges), and Gold-only perks (saved filters, up to 12 photos,
custom theme colors, pinned/featured listings, instant push, read receipts).

Goal: finish the pre-launch checklist, wrap with Capacitor, and submit to the
app stores. **Android is LIVE on Google Play since Dec 7, 2026. Next: payments
compliance, then iOS — see "Google Play submission progress" below.**

## Stack

- **Frontend:** a single `public/index.html` (~12,880 lines, vanilla JS + inline
  styles). `admin.html` is a small admin panel. No build step, no framework.
- **Backend:** Supabase (Postgres, Auth, Storage, Edge Functions).
- **Payments:** Stripe subscriptions (`manage-subscription` + `stripe-webhook`).
- **Email:** `send-pairdups-email` edge function is the unified sender
  (`notifications@pairdups.com`); `send-welcome-email` sends the welcome email
  (`noreply@pairdups.com`), one per signup.
- **Push:** OneSignal web push (send by calling `send-pairdups-email` with
  `push_only: true`).
- **Hosting:** Vercel, auto-deploys on push to `main` of the repo.

## How to work in this repo (please follow)

1. **Start in Plan mode.** Propose the approach and wait for approval before
   editing. The owner is non-technical and reviews every diff — small, focused,
   clearly-explained changes only.
2. **One task → one PR.** Keep each change self-contained and easy to review and
   verify live. Don't batch unrelated changes.
3. **Verify after merge.** Merging to `main` triggers a Vercel deploy (~30s).
   Confirm a deploy landed by checking `view-source:https://pairdups.com/index.html`
   for a string unique to the new code (e.g. a new function name), then a
   hard-refresh + behavioral check.
4. **Quality over speed.** The owner explicitly prioritizes a clean, bug-free
   launch. When unsure, ask.

## Absolutely critical rules

1. **Filename case matters** on Linux/GitHub. The main file is `index.html`
   (lowercase i). Always state the exact path (`public/index.html`).
2. **Silent-RLS trap.** RLS-filtered UPDATEs return HTTP 200 with `data: []` /
   0 rows — that is NOT an error. Always log/verify the row count. The
   `profiles.email` reconcile and the theme save both read the value back after
   writing; keep that pattern. **See also the Oct 23 finding below: client
   writes also silently fail BEFORE a new account confirms its email, because
   the session isn't authenticated yet.**
3. **Supabase auth client** must be initialized with `persistSession: true`,
   `autoRefreshToken: true`, `detectSessionInUrl: true`,
   `storage: window.localStorage`, or sessions silently fail to persist → silent
   RLS write failures.
4. **Preserve the two email-reconcile paths.** Do not remove or break the code
   near the log strings `Detected confirmed email change` and
   `profiles.email reconciled to auth`. This was the original launch blocker.
5. **localStorage keys:** `pu_db` = USER_DB, `pu_ses` = session.
   (`pu_user_db` / `pu_session` do NOT exist.)
6. **Colorblind constraint (owner is red-green colorblind).** Never rely on
   color alone to convey meaning — distinguish by weight, size, shape, or
   position. Describe any proposed color in words + hex. This also improves
   accessibility for end users.
7. **Avoid spaces in any filename that becomes a URL** (OneSignal images,
   Supabase Storage uploads, repo assets) — use dashes (`pear-logo.png`).
8. **Do NOT add a www↔non-www redirect in `vercel.json`.** Vercel already
   canonicalizes the custom domain at the platform level, so a repo redirect
   fights Vercel's own primary-domain redirect → an infinite loop
   (`ERR_TOO_MANY_REDIRECTS`) that takes the live site down. This happened
   Nov 7, 2026 (added in PR #33, reverted in PR #34). To force a single canonical
   host, set the **primary domain in the Vercel dashboard**, never a `vercel.json`
   redirect. Also: a `permanent` (301) redirect is cached hard by browsers, so a
   bad one keeps looping even after removal until the cache is cleared — prefer
   `302`/temporary for any redirect you do add.

## Membership / tier mechanics (how Gold/Premium work)

- Tier is stored in `profiles.subscription_tier` — values `'free'`, `'premium'`,
  `'gold'` — plus `profiles.subscription_expires_at`.
- `getUserTier()` (index.html ~L3331) returns the tier, but downgrades to
  `'free'` only if `subscription_expires_at` exists AND is past (with a 24h
  grace). If `subscription_expires_at` is **NULL**, the tier is treated as
  permanent (never expires). So **tier=gold + expires=NULL = permanent Gold**.
- `isPremium()` = premium or gold; `isGold()` = gold. `getPhotoLimit()` = 12
  gold / 5 premium / 1 free.
- `window.setTestTier('gold'|'premium'|'free')` is a debug helper BUT has a bug:
  its DB write (`.update(...).eq('id', ...)`) is **not awaited**, and an
  un-awaited supabase-js query is never actually sent, so it flips the on-screen
  tier but doesn't persist. To set a tier reliably, either edit the row in the
  Supabase Table Editor, or run an awaited console update, e.g.
  `await _supabase.from('profiles').update({subscription_tier:'gold',subscription_expires_at:null}).eq('id',currentUser.supabaseId).select()`.
  (Fixing setTestTier to await is a queued minor fix.)

## Stripe billing & subscriptions (Nov 15, 2026 overhaul)

All three Stripe edge functions live ONLY in the Supabase Dashboard (not the repo);
deploy from there. `create-checkout` (new subscriptions), `manage-subscription`
(cancel / reactivate / upgrade / downgrade / **preview**), `stripe-webhook` (keeps
`profiles` in sync).

- **SECURITY — Stripe secret key.** Rotated Nov 15 and moved OUT of the code into a
  Supabase Edge Function secret `STRIPE_SECRET_KEY`; all three functions read it via
  `Deno.env.get("STRIPE_SECRET_KEY")`. **Never hardcode a key again.** (It had been
  hardcoded as `sk_live_…`; rotated with a 24h grace window.)
- **Duplicate-subscription / random tier-flip bug — FIXED.** Root cause:
  `create-checkout` made a NEW Stripe customer + subscription on every "upgrade," so
  a user could hold several active subs at once, and `invoice.paid` set the tier from
  whichever sub renewed last (the random Gold↔Premium flips). Three-part fix:
  1. `stripe-webhook` `invoice.paid` ignores any subscription whose id ≠ the user's
     stored `stripe_subscription_id` (safety net against flips).
  2. `create-checkout` reuses one Stripe customer per user and refuses to create a
     SECOND active subscription (returns `already_subscribed`).
  3. `index.html` **(PR #40):** `subscribeToPlan()` routes an already-subscribed
     user's upgrade through `manage-subscription` (price swap on the one sub) instead
     of a fresh checkout. Keyed on `currentUser.stripeSubscriptionId`.
- **Plan-change mechanics.** Upgrade = immediate price swap with
  `proration_behavior: always_invoice` (Stripe charges the prorated difference now to
  the card on file — no checkout page). Downgrade/cancel = scheduled at period end
  (`proration_behavior: none`, keeps current tier until then). A downgrade "holding
  Gold until month-end" is CORRECT, not a bug.
- **Billing transparency (PR #41 + `manage-subscription` `preview` action + email
  amounts).** Before an upgrade charges, the app shows a confirm popup with the exact
  prorated amount ("about $X.XX today, then $9.99/mo starting <date>") and only
  charges on Confirm; toasts and the plan_upgraded/downgraded/cancelled emails show
  the amounts. **Stripe gotcha:** `invoices/upcoming` is DEPRECATED, and
  `invoices/create_preview` did NOT return proration lines for our setup (only the
  next recurring line). So the `preview` action computes the proration DIRECTLY:
  `(new_price − old_price) × fraction_of_period_remaining` (matches Stripe's math
  within a cent; Stripe still charges the exact amount via always_invoice). Displayed
  as "about $X".
- **Testing note.** The demo/reviewer account "Alex" (`fredhockey23+demo`) is
  permanent Gold set in the DB (`subscription_tier=gold`, `subscription_expires_at=NULL`,
  `pending_downgrade` null) with NO Stripe subscription — leave it; a downgrade tapped
  on it just errors harmlessly ("No active subscription found"). Test billing with
  Frederick (`fredhockey23@gmail.com`) only. Live-mode Stripe testing costs real
  (refundable) money; there is no test-mode wiring.

## Queued code fixes (status)

1. **Silent write failures (onboarding + listings data loss). ✅ FIXED.** Root
   cause: without a fully authenticated Supabase session, client writes are
   rejected while the UI updates optimistically, so data silently vanishes
   (profiles: 0 rows; listings INSERT: RLS error 42501).
   - *Onboarding/email-confirmation path* — fixed in **PR #27**: signup with
     "Confirm email" ON now shows a "Confirm your email" modal instead of
     dropping unconfirmed users into profile setup where writes fail.
   - *Listing-create path* — fixed in **PR #31 (Nov 7)**: Supabase client now
     initialized with `persistSession`/`autoRefreshToken`/`detectSessionInUrl`/
     `storage` (rule #3); `_createListingFromForm()` verifies a live session
     (`auth.getUser()` id == owner) and awaits the insert BEFORE celebrating,
     and on failure shows a clear toast and leaves no ghost listing. Found via a
     real tester (Brendan) whose posted PairdUp silently failed — Postgres 42501
     in the Supabase logs. (The `listings` RLS INSERT policy is correct; the bug
     was entirely client-side.)
2. **Edited-listing detail card not opening. ✅ FIXED (PR #28).** The edit path
   in `saveListing()` now uses the same `esc()` escaping as the display path,
   and `esc()` was hardened to escape line terminators — multi-line descriptions
   were breaking the inline onclick (`Uncaught SyntaxError`).
3. **Admin "edit user account" feature. ✅ DONE (PR #29).** `admin.html` Users
   table now has a membership-tier selector (free/premium/gold, permanent via
   `subscription_expires_at=NULL`) and an Edit modal for name/location/birthday/
   bio (email/password deliberately excluded to protect the email-reconcile gate).
4. **setTestTier await bug (minor, debug-only). Open but moot** — the admin UI
   (#3) now sets tiers reliably; the un-awaited debug helper is low priority.
   **"Set as Main" had the same un-awaited bug: FIXED for 1.0.4.** It now saves first,
   checks the row count, and puts the old order back if it fails partway.
   **`saveAlertPreferences()` (Gold instant alerts) too: FIXED for 1.0.4.** Loading the
   saved choices also no longer switches alerts back on after a member turned them off
   (apps on 1.0.3 or older still do that).
5. **Session persistence + clean logout. ✅ DONE (PR #31, #33, #36).** With
   `autoRefreshToken` on, access tokens (3600s) refresh silently, so signed-in
   users stay logged in across visits — Supabase → Auth → Sessions confirmed at
   Time-box = never, Inactivity = never, single-session off (leave these).
   The listing-post path refreshes a lapsed token before giving up (PR #33).
   When a session genuinely dies (refresh token revoked, or signed out on
   another device), the `onAuthStateChange` listener catches `SIGNED_OUT` (when
   `isSignedIn` and not a user-initiated sign-out, guarded by `_signingOut`) and
   runs `logOut('Your session ended — please sign in again.')` to land the user
   on the welcome/login screen — no more half-logged-in state where writes fail.
   (Brendan's suggestion, Nov 9.)

## Google Play submission progress (updated Dec 29, 2026)

**Store assets — DONE (all created, delivered, saved on owner's PC):**
- App icon (512 store + 1024 launcher), feature graphic (1024×500), 8 final
  phone screenshots (numbered upload order), short + full descriptions, privacy
  policy (live at `pairdups.com/privacy.html`). The screenshot set leads with a
  diverse Discover feed (female + male listings) and balances dating vs.
  activity-partner framing.

**App created in Play Console — DONE:**
- App name: **PairdUps: Activity Partners**
- Package name (PERMANENT, registered to the account): **`com.pairdups.app`**
  (matches `appId` in `capacitor.config.ts`).
- App, Free, English (US).

**App content declarations — ALL DONE:**
- Content rating (IARC): submitted. Social category, "significant portion used
  for dating = Yes" → Mature 17+/PEGI 18/USK 18 across regions (fits 18+).
- Sign in details: reviewer demo account provided (see Test accounts).
- Target audience: 18 and over; "Restrict users Google determines to be minors"
  opt-in = ON.
- Data safety: submitted. No third-party sharing; encrypted in transit = Yes;
  deletion URLs = pairdups.com/privacy.html; collects Name/Email/User IDs/Other
  info (age), Approximate location, In-app messages, Photos, App interactions +
  Other UGC, Device/other IDs; purposes mostly App functionality (+ Account
  management on identity, Developer communications on email, Analytics on app
  interactions).
- Ads = No; Advertising ID = No; Government apps = No; Financial features =
  None; Health = None.
- Child Safety Standards: submitted. Published standards page live at
  `pairdups.com/child-safety.html` (**PR #30**); in-app Report User / Report
  listing / Block User satisfy the required reporting mechanism.

**Closed test — LIVE (app APPROVED Oct 29, 2026):**
- **Main store listing — DONE:** icon, feature graphic, 8 screenshots,
  descriptions; category = **Social**; contact details set.
- **Signing key + signed `.aab` — DONE:** upload key generated and backed up
  (Carbonite + a `.jks` entry in Dashlane Secure Notes). Losing it = no future
  updates.
- **Closed-testing release — LIVE & APPROVED (Oct 29):** release "Available to
  selected testers." Testers are managed by a **Google Group**
  (`pairdups-testers@googlegroups.com`); the track is set to Google-Groups mode
  (NOT an email list — the two are mutually exclusive, and switching to Groups
  drops the old email-list testers unless they're added to the group). Group is
  "anyone can join." Reviewer demo account (`fredhockey23+demo`) does NOT need to
  be in the group — it's a `+` alias of the owner account, which is already a
  member.
- **Now recruiting toward 12 opted-in testers for 14 continuous days**, then
  apply for production. CRITICAL distinction: *group join ≠ opt-in ≠ engagement.*
  Google counts **opt-ins + real app sessions** (Android Vitals / installs), not
  group membership. Monitor real engagement via Play Console Statistics (lags
  ~2–3 days) and the app's own Supabase `auth.users` last-sign-in + `listings`
  activity — NOT the group member count (browse-without-account testers are
  real but invisible in `auth.users`). Considering a paid top-up (e.g. TesterBee,
  ~$15 for 15) to reach 12 — buy engagement, not just opt-ins; never give any
  service Google/Play Console account access (only the public group + opt-in
  links). Reddit r/AndroidAppTesters + ACT Party used for free reciprocal swaps.
  **PROGRESS TRACKER location:** Play Console → **Dashboard → Production → "Apply
  for access to production"** (NOT Publishing overview — there is no live progress
  bar there, and it is checked at apply-time). It lists the 3 criteria and a line
  like "12 testers have currently been opted in for N days continuously"; that
  counter **resets to 0 if the opted-in count ever drops below 12**, and the
  14-day clock starts when testers are actually opted in (not at publish).
  **Status Nov 12, 2026:** 12+ opted in, **Day 6 of 14** (clock started ~Nov 6
  from organic testers). Paid top-up PURCHASED: **12testers.io** Starter (15
  testers, $19.99, runs Nov 10–~26) — buffer on top of organic testers.
  ~**Nov 20** the greyed "Apply for production" button should unlock → then answer
  Google's closed-test questions (how testers were recruited, what feedback they
  gave, what changed). A "Preview questions" link sits on that same Apply screen.

**Closed test COMPLETE — production application SUBMITTED (Nov 20, 2026):**
- All 3 criteria checked (closed release published; 12+ testers opted in; 14
  continuous days). "Apply for production" submitted Nov 20; Google's decision
  typically takes up to ~7 days. Check status at Dashboard → Production (the
  Apply card changes to an "in review" state) and the Play Console inbox / email.
- Answers given honestly: recruited via friends/family, Reddit
  r/AndroidAppTesters + reciprocal groups, AND a paid service (12testers.io).
  "Changes made" answer (300-char limit) cited: listing-save confirmation,
  session refresh + clean re-login, photo framing, single-subscription upgrades
  with prorated-charge confirmation, payment keys moved to server secrets.
- **v1.0.1 (versionCode 2) uploaded to Closed testing – Alpha Nov 20** — "In
  review"; **Managed publishing is OFF**, so it rolls out to testers
  automatically on approval. Contains all app-side fixes through PR #41 (the
  original 1 (1.0) build predates them). Plan: verify 1.0.1 on a real phone, then
  **promote this same release to Production** once production access is granted
  (no re-upload needed).
- Only Play warning on 1.0.1: "no deobfuscation file" — ignorable, because
  `minifyEnabled false` (code isn't obfuscated).

**PRODUCTION ACCESS GRANTED (email Nov 21, 2026).** v1.0.1 went live on the
closed track Nov 20 and was verified on the owner's phone (Play Store → PairdUps →
About this app → Version 1.0.1). **Production release SUBMITTED Nov 21:** promoted
`2 (1.0.1)` (same tested bundle, no re-upload) → full rollout (100%), countries =
**United States + Canada only** (deliberate: an activity app needs local density;
pricing is USD; add more countries later in Production → Countries / regions — no
rebuild needed). Public-launch release notes ("Welcome to PairdUps! …"). Managed
publishing OFF → goes live automatically when Google approves. NOTE: each track
has its OWN country list — the closed test (Alpha) is still 178 countries, left
untouched. Once live, Stripe charges are real money: watch the Stripe dashboard.

**PRODUCTION REJECTION (Nov 26) — Misleading Claims policy, "App store listing
mismatch: installed icon differs from store listing."** Root cause: the app's
Android launcher icon was still Capacitor's DEFAULT PLACEHOLDER (blue "X" on a
white tile) — the pear icon had only ever been uploaded to the store listing, never
put into the app. (Testers' home screens showed the blue X all along.) Fix, Nov 30:
Android Studio → right-click `app` → New → **Image Asset** → Launcher Icons
(Adaptive and Legacy), name `ic_launcher` (overwrite), Foreground = Image
`Assets\pairdups-icon-launcher-1024.png` (owner's PC), Trim No, Resize 75%;
Background = Color `#FFFFFF`. Generated `.webp` files in `mipmap-*` (replacing the
`.png` placeholders) + adaptive `ic_launcher.xml`. Verified on the emulator's app
drawer. Rebuilt as **3 (1.0.2)** and resubmitted to Production Nov 30 (full
rollout, US + Canada; replaces the rejected 2 (1.0.1)). No appeal needed.
- **✅ RESOLVED by PR #46 (Nov 30):** the pear icon files are now in the repo
  (15 `.webp` in `android/app/src/main/res/mipmap-*`, no `ic_launcher*.png`). The
  release checklist's Step 3 icon check guards this on every build.
- **Bigger pears for 1.0.3 (Dec 29):** Claude generated all 15 icon files plus the
  matching 512px store icon (`ic_launcher-playstore.png`) from the owner's
  `pairdups-icon-launcher-1024.png` at 100%. Do NOT rerun Image Asset. The icon
  background is now `#FFF0F5` (pale pink), and the `<monochrome>` line was removed
  (it pointed at a solid square, so themed icons would have shown a blank tile).
  The store listing keeps its original icon, whose pears are bigger still (same artwork).

**Version history:** `1 (1.0)` — closed test, released Oct 29. `2 (1.0.1)` —
closed test Nov 20 (fixes PR #31–#41); promoted to Production Nov 21 → **REJECTED**
Nov 26 (icon mismatch). `3 (1.0.2)` — pear launcher icon; submitted to
**Production** Nov 30 → **APPROVED & LIVE** (Play Console → Publishing overview →
Submission activity #7 = "Published"; noticed Dec 10 — Google sent NO approval email,
so check Submission activity rather than waiting for one). `4 (1.0.3)` — **closed test**
Dec 29 (submission #9, Published); not yet in Production. **Next build must be
`versionCode 5`.** (Uploading a bundle, even to a draft that's later discarded,
consumes its versionCode.)

**🎉 LIVE ON GOOGLE PLAY since Dec 7, 2026, v1.0.2** (launched in US + Canada;
public listing confirmed in incognito Dec 10).

**Canada temporarily removed from Production (published Dec 10, Submission activity
#8)** until billing is compliant there. The closed-test track keeps its own country
list. The owner is in Canada, so test new builds through the closed track, and PairdUps
may not show up when he searches the Play Store until Canada is added back.

**Play policy notice (Dec 9), deadline Feb 15, 2027:** new memory-usage thresholds
(check Play Console → Android vitals) and a code-optimization rule for apps with more
than 10 MB of DEX code (the whole PairdUps install is ~3 MB, so it should not apply).

**April 2027 — Zero-Tap Sign-In Restoration (NOT BUILT):** Play will require apps with
sign-in to restore the login automatically when a user moves to a new Android phone
(Restore Credentials API; support answer 17492799). Plan it alongside Play Billing.

**1.0.3 contents:** purchases hidden in the app (PR #50), plan-change button fix
(PR #51), system-bar spacing so the phone's buttons no longer cover the bottom menu
(PR #52; the "system bars" CSS must stay LAST in the stylesheet), bigger pears.
Owner verified on his Samsung Jan 1, 2027: bottom menu easy to tap, chat typing visible
with the keyboard open. Reviewer account (Alex) sign-in confirmed with the
Play Console details the same day. Promotion to Production was prepared on Jan 1 with the
new store listing (7 screenshots, no Membership Tiers section, original store icon
`pairdups-icon-store-512.png` kept). Confirm in Submission activity #10.

**For 1.0.4 — "Adjust photo" slider:** Edit Profile → Adjust on any photo; saves `face_pos`
on `profile_photos` (and on `profiles` for the main photo). `rememberFacePos()` makes saved
positions win over the automatic face guess (`smartFaceCenter`). Apps on 1.0.3 or older can
still guess again when showing other people's photos. `'center 20%'` means "nothing saved".
Verified live by the owner Jan 1.

**Also for 1.0.4 — photo viewer fix:** a mouse drag moved to the next photo and the click
that follows moved it back. `resetCarousel()` clears old handlers before each viewer opens.

**Also for 1.0.4 — alert categories:** `ALERT_CATEGORIES` must match the Activity Type list on
the Create screen. Old saved names are converted in `getAlertPreferences()`.
**OPEN, owner to decide:** alert matching is location AND (category OR type). With Type = All,
every category matches, so the category choice does nothing.

**Website vs. app footer:** the website KEEPS its Upgrade / "My Plan" button. Only the
Android app hides it. Seeing it on the web does not mean an old version is loaded.

**⚠ TOP PRIORITY OPEN ISSUE — in-app payments policy compliance (rechecked Dec 29).**
Premium/Gold are digital subscriptions sold inside the Android app via Stripe
(`subscribeToPlan()` → `create-checkout` → Stripe Checkout). The live app is NOT
enrolled in any Google program that permits this, so it is out of policy today.
Approval did not mean payments were checked; enforcement can come later.
- **US alternative billing program** (support.google.com/googleplay/android-developer/
  answer/16497028): enrolling is not just a form. It requires integrating Google's
  alternative billing APIs, reporting each US transaction within 24h, and, since
  Oct 1, 2026, paying Google 10% on subscriptions, on top of Stripe's own fee.
  External content links (answer/16470497) has similar terms. Both are US only.
- **Fee comparison (approx.):** Stripe + 10% = ~$0.94 on $4.99 and ~$1.59 on $9.99.
  Google Play Billing (10% + 5% billing fee) = ~$0.75 and ~$1.50.
- **Plan (Dec 29): do not enroll.** Step 1 is APPROVED by the owner; steps 2–3 are
  recommended, not yet approved:
  1. v1.0.3 (versionCode 4): hide all purchase and upgrade buttons in the native app
     only; existing subscribers still sign in and keep their tier; the website keeps
     Stripe. Google allows such "consumption-only" apps. No links to web checkout.
     *How:* `isNativeApp()` in index.html adds `native-app` to `<html>`; CSS hides
     `.purchase-ui` and `.nav-upgrade-btn`; `blockNativePurchase()` guards every
     purchase function. Put `purchase-ui` on any NEW upgrade button, and start any new
     purchase function with that guard. Members can still cancel in the app.
     *With the 1.0.3 release:* remove store screenshot 8 (it shows "Upgrade to
     Premium — $4.99/mo") and the MEMBERSHIP TIERS section of the store description.
  2. Then add Google Play Billing (likely via RevenueCat, which has a Capacitor
     plugin), keeping Stripe on the web. Canada can then come back.
  3. Reuse the same RevenueCat setup for Apple In-App Purchase on iOS.
- **Design risk for step 2:** one user could subscribe in both Stripe and a store.
  Record the billing source per profile and block a second subscription.
- **iOS:** Apple Guideline 3.1.1 requires In-App Purchase for digital subscriptions;
  the US storefront may also link out, other storefronts (incl. Canada) may not.

## Pre-launch checklist status (code)

- [x] Items 1–12 complete (see git history / prior notes). Highlights: offline
      behavior, push/OneSignal audit, console-error audit, Lighthouse (A11y/BP/
      SEO 100, Perf 84), image lazy-loading.
- [ ] Item 13 — "Rate the app" prompt (after Capacitor).
- [x] Email-change fix (original launch blocker).

## Recently completed (code; verify these stay intact)

- **"Need Ideas?" pill**, **Discover feed sort fix**, **first-load veil**,
  **image lazy loading**, **offline awareness** (banner + write-blocking at
  `_createListingFromForm()` / `sendMsg()` / `sendJoinRequest()`),
  **My PairdUps reconciliation fix**, **Discover filter badge + sync fixes**,
  and **Gold alert bell read/dismiss states**. (Full detail in prior git
  history; these all shipped from earlier sessions and are deployed.)

## Launch / Capacitor

**Strategy:** Android first — the owner is on Windows, so Android needs no
Mac. iOS is a post-launch fast-follow via a cloud Mac service.

**Decisions locked:** Google Play first; iOS later via a cloud Mac. **Package ID
= `com.pairdups.app` (FINALIZED & registered at app creation — cannot change).**

**v1.1 decision (Oct 8, 2026):** native push (Stage 3) deferred to post-launch
v1.1. v1.0 ships with web push + email + in-app alerts; only phone lock-screen
push banners are absent until v1.1.

### Stages

- **Stage 0 — Google Play Developer account. DONE (Sept 30, 2026):** Personal
  account, $25 paid, identity + phone verified.
- **Stage 1 — Windows toolchain. DONE.** Node 22 LTS, Android Studio, JDK.
- **Stage 2 — Capacitor added. DONE.** `capacitor.config.ts`, Android platform,
  `appId: com.pairdups.app`, pointed at `public/`.
- **Stage 3 — Native push. DEFERRED to v1.1.**
- **Stage 4 — Build & test in Android Studio. DONE (Oct 6, 2026):** builds and
  runs on the emulator (sign-in, Discover feed, nav, create listing confirmed).
  Needed Node 22, TypeScript dev dep, Gradle JVM 21.
- **Stage 5 — Store assets. DONE (Oct 23–24, 2026):** icon, feature graphic,
  8 screenshots, descriptions, privacy policy, content rating, data-safety — all
  complete. See "Google Play submission progress" above.
- **Stage 6 — Signing key + release build. DONE (Nov 2026):** upload key
  generated and backed up; signed release `.aab` built in Android Studio.
- **Stage 7 — Submit via Play Console. ✅ DONE.** App APPROVED Oct 29; closed test
  COMPLETED Nov 20; production access GRANTED Nov 21; v1.0.1 REJECTED Nov 26
  (launcher icon ≠ store icon); **v1.0.2 APPROVED & LIVE on Google Play (US +
  Canada)** (resubmitted Nov 30; published Dec 7). Open: payments-policy
  compliance (see "TOP PRIORITY OPEN ISSUE" above).
- **Stage 8 — Post-launch.** iOS via cloud Mac; updates repeat Stages 4→7.

### Releasing a new Android build (do this for ANY index.html change)

**CRITICAL:** the Android app does NOT load pairdups.com live.
`capacitor.config.ts` has `webDir: 'public'` and no `server.url`, so the `.aab`
**bundles its own copy of `public/` at build time.** A merged PR to
`public/index.html` reaches the website in ~30s but reaches Android users ONLY
after a rebuild + Play release. (Supabase edge functions / DB changes are
server-side and apply to the app immediately.) Watch for client↔server
mismatches: e.g. the old 1.0 app sends existing subscribers to `create-checkout`,
which the new backend refuses with `already_subscribed` → "Checkout setup failed".

**THE OWNER IS A ROOKIE AT THIS AND COUNTS ON CLAUDE TO KEEP HIM SAFE.** Walk him
through this checklist ONE step at a time, give exact copy-paste commands, and
have him send a screenshot after each check before moving on. Never skip the
STOP checks in steps 1 and 3 — they are what keep the blue-X placeholder icon
(which got the app rejected Nov 26) from ever shipping again.

Owner's local project: `C:\Users\Windows\PairdUps-app` (a clone of this repo).
All commands go in Android Studio's **Terminal** tab (Alt+F12; it's PowerShell),
one at a time.

**Step 1 — Be on `main` and up to date (the "branch rule").** Android Studio
builds from whatever files are in the folder RIGHT NOW, and those files change
with the current git branch. If the folder is on an old/other branch or out of
date, the bundle silently contains old code or the OLD ICON. (Nov 30 example: the
owner ran `git checkout main` before PR #46 was merged, so his folder briefly had
the blue-X files again — building then would have shipped the blue X.) Run:
```
git checkout main
git pull
git status
```
✅ `git status` must say **`On branch main`** and **`Your branch is up to date
with 'origin/main'`**. Modified-but-unstaged `android/app/build.gradle`,
`android/app/capacitor.build.gradle`, `android/capacitor.settings.gradle`,
`package.json`, `package-lock.json` are normal local setup — leave them.
🛑 STOP if it names any other branch or says "behind"/"diverged".

**Step 2 — Copy the website code into the app.**
```
npx cap sync android
```
✅ Ends with `Sync finished`. If this release includes a code change, verify it
landed (swap in a function name from the change):
`Select-String -Path android\app\src\main\assets\public\index.html -Pattern "<newFunctionName>"`
→ must print a line.

**Step 3 — ICON CHECK (never skip).**
```
Get-ChildItem android\app\src\main\res -Recurse -Filter "ic_launcher*.png"
```
✅ Must print **NOTHING**. (Any `ic_launcher*.png` = the Capacitor blue X is back.)
```
(Get-ChildItem android\app\src\main\res -Recurse -Filter "ic_launcher*.webp").Count
```
✅ Must print **15** (launcher + foreground + round × 5 sizes).
🛑 STOP on either failure — don't build. Re-check Step 1, or restore with
`git checkout main -- android/app/src/main/res` and re-run Step 3.

**Step 4 — Bump the version.** Gradle Scripts → `build.gradle (Module :app)` →
`defaultConfig` → `versionCode` = the number in "Version history" above
("Next build must be versionCode N"), and `versionName` +1 (e.g. `"1.0.3"`). Then
≡ → File → **Sync Project with Gradle Files** (no Build panel opening = success).
The version bump is a LOCAL edit (the repo's `android/app/build.gradle` still says
`versionCode 1`) — trust Play Console's version history, not the repo.

**Step 5 — See the icon with your own eyes.** Green **▶ Run** (device "Medium Phone
API 37.0") → emulator → Home → swipe up → **PairdUps must show the pears**, not a
blue X. Also open the app and quickly check whatever changed.

**Step 6 — Build the signed bundle.** ≡ → **Build → Generate Signed App Bundle or
APK…** (or Shift+Shift, type "Generate Signed") → **Android App Bundle** → keystore
`.jks` + passwords from Dashlane (never paste them in chat) → **release** → Create.
✅ "Generated Signed Bundle" popup / BUILD SUCCESSFUL. File:
`android\app\release\app-release.aab` (`explorer android\app\release`; check its
time is just now).

**Step 7 — Upload to Play Console.**
- Normal update → **Test and release → Production → Create new release**.
- Bigger/riskier change → first **Testing → Closed testing → Alpha → Create new
  release**, verify on the phone, then **Promote release → Production**.
- Upload the `.aab` → confirm it shows the NEW "versionCode (versionName)" → release
  notes inside `<en-US>…</en-US>` → Next. The "no deobfuscation file" warning is
  harmless. → **Save** → **Publishing overview** → **Send for review**.
- NEVER click "Promote release" on an OLD release page — it ships the old build.

**Never do these (each one can bring the blue X back or break the build):**
- Never run `npx cap add android`, and never delete/recreate the `android` folder —
  Capacitor would regenerate its default blue-X icons. (`npx cap sync android` is
  safe.)
- Never run Android Studio's **Image Asset** tool unless intentionally changing the
  icon — and then update the Play Store hi-res
  icon to match, and commit + PR the new icon files (as in PR #46).
- Don't accept tool upgrades right before a release (Android Studio's "AGP Upgrade
  Assistant" / "Gradle Daemon toolchain" / "new Gradle version" prompts, npm's "new
  major version" notice). The warnings `MODULE_TYPELESS_PACKAGE_JSON` and "Using
  flatDir should be avoided" are expected and harmless.

**Icon files are in the repo since PR #46 (Nov 30):** 15 `.webp` files in
`android/app/src/main/res/mipmap-*` + adaptive `mipmap-anydpi-v26/*.xml` +
`android/app/src/main/ic_launcher-playstore.png`. The owner's git commits use his
private GitHub noreply email (`52838872+teachersconnectteachers@users.noreply.github.com`,
set via `git config --global`); the repo is PUBLIC, so never commit with his Gmail.

## Test accounts

- **`fredhockey23+demo@gmail.com` — "Alex" — GOOGLE PLAY REVIEWER DEMO ACCOUNT.
  Do NOT delete, change its password, or remove Gold.** Set to permanent Gold
  (`profiles.subscription_tier='gold'`, `subscription_expires_at=NULL`). Its
  credentials + instructions are entered in Play Console → App content → Sign in
  details. Email is confirmed. profiles.id = auth uid =
  `a7929441-1e30-46c9-a3e4-dafce1dfc5ef`.
- `fredhockey23@gmail.com` — owner's primary account. **Tier varies** — he pays
  to test a tier, then refunds via Stripe. Ask which tier it's on; don't
  "correct" it. Also the only `admin.html` login.
- Juan — `fredhockey23+juan@gmail.com` — main messaging/test account.
- Amber — `fredhockey23+amber@gmail.com` — female test account (Ann Arbor, MI);
  created for screenshot gender balance.
- `fredhockey23+test1@gmail.com`, `+empty1..+empty6@gmail.com` — throwaway
  signups (Gmail `+` aliases route to the main inbox).

## Edge functions

Source in the repo may be stale — pull current source from the Supabase Dashboard
before editing `send-pairdups-email`, `manage-subscription`, `stripe-webhook`, or
`create-checkout`. The Stripe secret key is a Supabase secret (`STRIPE_SECRET_KEY`),
read via `Deno.env.get` — never hardcode it. (See "Stripe billing & subscriptions".)

## Post-launch / backlog

- **`profile_visitors` insert returns 401 / RLS policy violation** on profile
  views — likely a Supabase-dashboard RLS insert-policy fix, not index.html.
- **Offline queue-and-sync** — offline actions are blocked with a toast, not
  queued for retry. Deferred for v1.
- **OneSignal MCP connector** — explore post-launch for push campaign management.
- **Web-push opt-in is low** — expected to be superseded by native push (v1.1).
- **Spam/abuse protection:** "Confirm email" is ON (done Oct 8). `blocked_users`,
  `reports`, `support_tickets` tables exist; block user, report user, and report
  listing are all wired up in-app (confirmed Oct 23 — this also satisfies
  Google's UGC report/block requirement). Content moderation on listings is
  still a possible add.
- **Must-do before real users:** (1) Upgrade Supabase Free → Pro. ✅ DONE
  (Nov 5, 2026) — now on Pro + bumped compute (baseline disk IO 5→11 MB/s, daily
  backups). NOTE: the "Disk IO Budget about to deplete" warning is a per-tier
  BURST-budget heads-up, not an outage; it still appears under sustained IO. If
  it recurs, don't just upsize compute — find the disk-heavy query (prime
  suspect: the `profile_visitors` 401/RLS loop below) via Reports → Query
  Performance. A separate "Unhealthy / connection timeout" outage on Nov 5 was
  cleared by a project restart. (2) Test the signup confirmation email
  end-to-end (web + native). (3) Verify welcome / new-message / join-request
  emails fire from the native app flow.
- **In-app Privacy Policy link UX** — Settings → Privacy Policy opens
  `pairdups.com/privacy.html` via `window.open` (leaves the app on mobile).
  Consider an in-app slide-up/webview post-launch. Google's requirement (an
  in-app link) is already satisfied — not a blocker.
- **Photo cropping on cards — mostly resolved:** on a real device (S21+), one
  tester's photo (Juan's) was cut off while others framed fine; fixed by
  re-uploading/repositioning that photo. Photos are Supabase DATA, so a re-upload
  reflects in the installed app immediately (no rebuild). Watch for recurrence
  across device sizes — if several photos clip, revisit the card `object-position`.
- **iOS / Apple App Store — parallel prep during the Google 14-day wait.**
  Strategy stays Android-first, but the no-Mac groundwork can start now:
  (1) VERIFY the existing Apple Developer account (from the shelved RVxplore
  project — individual, in owner's name) is still active/paid ($99/yr; renew if
  lapsed) at developer.apple.com / appstoreconnect.apple.com; (2) prep Apple-spec
  assets (1024×1024 icon, no alpha; Apple screenshot sizes; privacy nutrition
  labels; age rating) — descriptions / privacy policy / content reuse from
  Android. The Mac-dependent part (`npx cap add ios`, Xcode signing/build,
  TestFlight, App Store submission) needs a Mac or cloud Mac (MacinCloud /
  Codemagic) — do it near/after the Android production launch so it doesn't split
  focus during the closed test. Apple review is stricter than Google for
  18+/dating-style UGC apps (wants reporting/blocking/moderation — already built,
  so in good shape). Can reuse the `com.pairdups.app` identifier.
- **Profile photo placeholders (v1.1 idea).** Replace the grey person-outline
  default (e.g. Brendan uploaded no photo) with a nicer default: a curated set of
  tasteful NON-face images (nature / restaurant) or a colored-initial avatar.
  CAVEAT — on an activity-partner/dating app, real faces drive trust + responses,
  so frame these as a placeholder that NUDGES toward a real photo ("Add a photo
  to get more responses"), not a permanent substitute. Use properly-licensed images.
- **Virtual profile backgrounds (Gold-tier perk, v1.1+).** Let users swap a poor
  photo background (e.g. a kitchen) for a nice scene (nature / restaurant / lake),
  Teams-style. Needs background segmentation — on-device ML (MediaPipe Selfie
  Segmentation / TensorFlow.js) or a background-removal API (per-image cost);
  single-photo segmentation can leave rough edges around hair, etc. Higher effort;
  good candidate to gate behind Gold alongside custom theme colors (adds polish +
  an upgrade incentive).

## Environment values (stable)

- Supabase project ref: `phajurcdiotfvtcwvydk`
  (URL `https://phajurcdiotfvtcwvydk.supabase.co`)
- Vercel project: `pairdups`, org `teachersconnectteachers-projects`
- GitHub repo: `github.com/teachersconnectteachers/pairdups`
- Custom domain: `pairdups.com` (+ www + raw `pairdups.vercel.app`);
  Supabase Site URL = `https://pairdups.com`
- OneSignal app ID: `133a857e-2a5c-4afe-b726-031f74f27586`; default icon
  `pear-logo.png`
- Admin email (only `admin.html` access): `fredhockey23@gmail.com`
- Android package ID: `com.pairdups.app`

## Supabase config (verified)

- "Password changed" / "Email address changed" notifications ON (confirmed).
- "Change email address" template exists (confirmed).
- Redirect URLs `https://pairdups.com/*` + `https://www.pairdups.com/*`.
- **"Confirm email" toggle: ON** (Oct 8, 2026). New signups require email
  confirmation before first login. NOTE the onboarding-write UX gap this creates
  — see Queued code fixes #1.
