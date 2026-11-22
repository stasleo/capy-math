# Capy Math on Google Play: plan

Goal: publish the **free** version of Capy Math on Google Play. No payments,
no merchant account, no taxes for now. Premium is a separate, later step
(see the end).

How it works: the app stays the same PWA on GitHub Pages. A small Android
"wrapper" (a Trusted Web Activity, TWA) opens the site full screen, without
the browser bar. Updates keep coming from `main` as today; a new upload to
Play is needed only when the wrapper itself changes.

Who does what:
- 👤 **Stanislav** — accounts, identity, payments of fees, Play Console
  forms, testers, pressing "publish".
- 🤖 **Claude** — anything in the repositories: files, texts, translations,
  screenshots, Bubblewrap config, instructions.

Requirements below were checked on 22 Nov 2026 (sources at the end). Google
changes them often, so re-check Play Console messages as you go.

---

## Branches and hosting

The live web app must not change because of Play work, so:

- **`main`** — the live app at `https://stasleo.github.io/capy-math/`, as
  today. Fixes for everyone still go here.
- **`google-play`** — the Play version: analytics, privacy page, own font,
  Play-only tweaks. All Play work from Step 0 on is committed here. From time
  to time `main` is merged into `google-play` so Play users also get new
  features and fixes.

The TWA has to open a real URL, and GitHub Pages "deploy from a branch" can
serve only one branch per repo. Plan:

1. 👤 In **Settings → Pages**, switch **Source** to **"GitHub Actions"**.
2. 🤖 Claude adds a workflow that, on every push to either branch, builds one
   site from both: `main` → `/capy-math/` (same address as now, nothing
   changes for current users), `google-play` → `/capy-math/play/`. The TWA
   opens `https://stasleo.github.io/capy-math/play/`.
3. 🤖 One small, safe change on `main` first: `sw.js` deletes **every** cache
   that is not its own when it updates. Both versions live on the same
   domain (and share storage inside Chrome), so the live app would wipe the
   Play version's offline copy and the other way round. Each version must
   delete only its own old caches and use its own cache names.

Until step 1 is done, `google-play` is just a branch: work can start there,
but nothing is published from it.

## Step 0. Prepare the web app 🤖

Before anything goes to Google, the app must pass the Families (kids) rules.

1. **Replace GoatCounter with product analytics that is allowed in a kids
   app** (see "Product analytics" below). GoatCounter only counts page views
   and rough daily visitors; it cannot give DAU/MAU per user, retention or
   events like "lesson finished". The new tool must be in place before the
   closed test, so we have numbers from day one.
2. **Host the font ourselves.** The page loads Google Fonts from
   `fonts.googleapis.com`, which sends the child's IP address to Google. Put
   the font file in the repo instead. This also makes the app fully offline.
3. ✅ (v1.11.0, `google-play` branch) **Welcome wizard** on first launch:
   language → parent (math lock) → rules, privacy and statistics consent →
   first settings. Consent is stored on the device; statistics are off unless
   a parent ticks them.
4. ✅ (v1.11.0) **Rules and privacy policy page** `privacy.html`, all 10
   languages. Public URL after hosting is set up:
   `https://stasleo.github.io/capy-math/play/privacy.html`. Update it when
   PostHog replaces GoatCounter and when the font is self-hosted.
5. Check the manifest (`manifest.webmanifest`): name, icons (512 px and
   maskable are already there), `start_url`, `scope`, theme colours. ✅ Mostly
   done.
6. Make sure links that leave the app (if any) are behind the parent gate ⚙.

## Product analytics (DAU, MAU, retention) 🤖 + 👤

Goal: from the first day of the closed test, see DAU, WAU, MAU, retention
(day 1 / day 7 / day 30), lessons per user, which levels and operations are
played, where children stop, mistakes rate, language and app version.

**Rules that limit the choice (kids app in the Families policy):**
- Only tools approved for child-directed services; no advertising ID (AAID),
  no device IDs (IMEI, MAC …), no location, no ads features, no
  remarketing.
- Everything collected must be in the privacy policy and the Data safety
  form.
- The Families "self-certified SDK" list covers **ads SDKs only**; there is no
  official list of approved analytics tools, so we pick one that can be set
  up without personal data and document that setup.
- Our app is a web page inside the TWA, so we use the tool's **JavaScript**
  version in `index.html`, not an Android SDK. That keeps the Android
  wrapper free of any SDK at all, which makes the Play review simpler.

**Options:**

| Tool | DAU/MAU, retention, funnels | Kids-app fit | Cost |
|---|---|---|---|
| **PostHog (EU cloud)** ✅ recommended | Yes, built in; also funnels and per-event breakdowns | Can run without cookies (`persistence: 'localStorage'`), with "discard client IP", no ads features at all; data stays in the EU | Free up to 1M events/month |
| Amplitude | Yes, very good | Possible with IP and device-ID tracking turned off; EU data center; heavier script | Free tier, then expensive |
| Firebase / Google Analytics 4 | Yes | Part of Google's ads ecosystem; must disable Google signals, ads personalization and data sharing; the Android Firebase SDK reads more device data than we want | Free |
| Umami / Plausible (self-hosted or cloud) | Visitors and pages only, no real per-user retention | Very privacy-friendly | Free self-hosted / ~€9 month |
| GoatCounter (now) | Page views only | Fine | Free |

**Recommendation: PostHog (EU cloud), set up like this:**
1. 👤 Create a free PostHog account in the **EU** region, a project "Capy
   Math", turn on "Discard client IP data"; give Claude the project API key
   (it is public by design, safe to put in `index.html`).
2. 🤖 Load PostHog from `index.html` with `persistence: 'localStorage'`,
   `autocapture: false`, `disable_session_recording: true`,
   `person_profiles: 'identified_only'` (no person profiles), and an
   anonymous random ID created by the app (no name, no email, no
   Google account).
3. 🤖 Send a few clear events: `app_open`, `lesson_start`, `lesson_finish`
   (operation, level, mistakes, time), `mistake_review`, `language_change`,
   with properties `app_version`, `language`, `platform` (`play` / `web`).
4. 🤖 Queue events while offline and send them later (the app works offline).
5. ✅ (v1.11.0) Consent is asked in the welcome wizard: **off unless a parent
   ticks it**, switchable in ⚙, described in the privacy policy. PostHog must
   only start when `S.consent.stats` is true (same as GoatCounter now).
6. 👤 In PostHog, build a dashboard: DAU / WAU / MAU, retention, lessons per
   user, levels and operations, version adoption.
7. Remove GoatCounter once PostHog works.

## Step 1. Google Play developer account 👤

1. Go to <https://play.google.com/console/signup>, choose **"Yourself"
   (personal account)**.
2. Pay the one-time **$25** registration fee.
3. Verify your identity (ID document, legal name, address) and a phone
   number. Can take a few days.
4. Fill in the **developer email** shown on the store (can be a separate
   Gmail just for the app) and confirm it.
5. You need an **Android phone** to verify the account in the Play Console
   app (Google asks for this for new personal accounts).

No merchant / payments profile is needed for a free app.

## Step 2. Digital Asset Links (proves the site and app belong together) 🤖 + 👤

The TWA only hides the browser bar if the site publishes
`/.well-known/assetlinks.json` with the app's signing key fingerprint.

**Catch:** this file must be at the **root of the domain**:
`https://stasleo.github.io/.well-known/assetlinks.json`. The `capy-math`
repo is served at `/capy-math/`, so a file inside it is not enough. Options:

- **A (recommended, free):** create a repo named **`stasleo.github.io`** 👤
  (it serves the root of the domain). Claude adds
  `.well-known/assetlinks.json` and an empty `.nojekyll` file (otherwise
  GitHub Pages hides folders starting with a dot).
- **B:** buy your own domain (e.g. `capymath.app`, ~€10–20/year) and point
  GitHub Pages at it. Nicer address, but costs money every year.

The fingerprint comes from Step 4, so this file is finished after that.

## Step 3. Build the Android app with Bubblewrap 🤖 (👤 runs it once)

Bubblewrap is Google's command-line tool that turns a PWA into a TWA project.

1. Needs Node.js; Bubblewrap downloads Java (JDK) and the Android SDK itself.
2. `npx @bubblewrap/cli init --manifest https://stasleo.github.io/capy-math/play/manifest.webmanifest`
3. Answers: package name e.g. **`io.github.stasleo.capymath`** (permanent,
   cannot be changed later), app name "Capy Math", orientation portrait,
   no location delegation, no Play Billing (for now).
4. Bubblewrap creates an **upload key** (`android.keystore`). 👤 Keep it and
   its password safe (password manager + a backup copy). **Never put it in
   the repo.**
5. `npx @bubblewrap/cli build` → `app-release-bundle.aab` (this goes to Play).
6. **Target API level:** since 31 Aug 2026, new apps must target **Android 16
   (API 36)** or higher. Check `targetSdkVersion` in the generated
   `app/build.gradle`; raise it to 36 if Bubblewrap set something lower.
7. Claude can add the Bubblewrap config (`twa-manifest.json`) to the repo, in
   a folder like `android/`, so the build is repeatable. The keystore stays
   only on your computer.

## Step 4. App signing 👤

1. In Play Console, create the app (name, default language English, "App",
   "Free"). **Free cannot be changed to paid later** — but in-app purchases
   in a free app are still possible later, so this is fine for premium.
2. Use **Play App Signing** (default): Google keeps the final signing key,
   you keep only the upload key from Step 3.
3. After the first upload, open **Test and release → App integrity → App
   signing**, copy the **SHA-256 fingerprint of the app signing key** (not
   only the upload key) and give it to Claude.
4. 🤖 Claude puts both fingerprints (app signing + upload key) into
   `assetlinks.json` (Step 2). Then the browser bar disappears.

## Step 5. Play Console forms ("App content") 👤, Claude prepares the answers 🤖

Claude writes a cheat sheet with exact answers; you click through them.

| Form | Answer for Capy Math |
|---|---|
| Privacy policy | URL from Step 0 |
| App access | All functions available without login |
| Ads | No ads |
| Content rating (IARC questionnaire) | Category "Game" or "Education"; no violence etc. Expect "Everyone" / PEGI 3 |
| Target audience | Choose only the ages the app is made for, e.g. **6–8** and **9–12** (not "5 & under" unless you mean it). → App joins the **Families** policy |
| Data safety | Collected: **App activity → App interactions** and **Device or other IDs** (our random app ID), purpose **Analytics**, not shared, not linked to identity, encrypted in transit. Nothing else (after Step 0: own font, no GoatCounter) |
| Government app / financial features / health | No |
| News app | No |
| Families: "Appeals to children" | Yes |

Families rules that matter for us: no ads (✅), no SDKs that collect data
from children, no device identifiers, no location, accurate Data safety,
content suitable for kids. After approval you can opt in to **Teacher
Approved** (optional, not guaranteed).

## Step 6. Store listing in 10 languages 🤖 + 👤

🤖 Claude prepares, 👤 uploads (or pastes):
- App name (≤ 30 chars), short description (≤ 80), full description
  (≤ 4000) — in EN, RU, PL, BY*, DE, ES, FR, PT-BR, UK, ZH-CN.
  *Play has no Belarusian listing language, so Belarusian users see
  Russian/English.
- App icon 512×512 PNG (have it).
- Feature graphic 1024×500.
- At least 2 phone screenshots (Claude makes them in the headless browser,
  per language).
- Category: Education (or Educational game), contact email, website (GitHub
  Pages URL), privacy policy URL.

## Step 7. Closed test: 12 testers, 14 days 👤

Required for **personal accounts created after 13 Nov 2023**. Production
stays locked until it is done.

1. (Optional first) **Internal testing** track: upload the `.aab`, install it
   yourself, check it opens without the browser bar.
2. Create a **closed testing** track, upload the same `.aab`, add testers by
   email list or Google Group.
3. Find **at least 12 people** with Android phones (friends, family, parents
   from school). Better 15–20, because some drop out.
4. Each tester: opens the opt-in link, joins, installs the app from Play and
   **keeps it installed and opted in for 14 days in a row**. If someone leaves
   and comes back, their 14 days start again.
5. Ask them to really use it (play several lessons) and send feedback.
   Write down the feedback; Google asks about it.
6. Fix anything they find (🤖) and upload an update during the test — that
   also shows Google the test was real.

## Step 8. Apply for production and publish 👤

1. Dashboard → **"Apply for production"**. Three groups of questions:
   - about the test (how easy it was to find testers, how they used the app,
     what feedback came and how);
   - about the app (who it is for, what value it gives, expected installs in
     the first year);
   - readiness (what you changed after the test, why it is ready).
   🤖 Claude can draft these answers from the feedback.
2. Google answers in about **7 days** (sometimes longer).
3. Create a **Production** release with the `.aab`, choose countries
   (e.g. all), roll out. The first review of a kids app can take several
   days.

## After publishing

- Web updates pushed to `google-play` reach Play users automatically, like
  `main` does for the web. Merge `main` into `google-play` to bring over new
  features. Bump the version as usual.
- New `.aab` only when the wrapper changes (icon, name, new Android target
  API each year — Google raises the target every August).
- Answer Play Console policy emails; kids apps get checked more often.

## Rough timeline

| Week | What |
|---|---|
| 1 | Account + ID check (👤), web app fixes, analytics and privacy page (🤖) |
| 1–2 | Bubblewrap build, assetlinks, Play Console forms, listing |
| 2–4 | Closed test, 14 days minimum |
| 4–5 | Production review, publish |

---

## Later: premium (not now)

Only if the free version finds users.

1. **Payments profile (merchant account)** 👤 in Play Console with real name,
   address and a verified bank account. Google collects and pays VAT to
   buyers' countries itself.
2. **Products** in Play Console: a subscription (month/year) and/or a
   one-time "Lifetime premium".
3. **Google Play Billing in the TWA** via the **Digital Goods API** + Payment
   Request API (Bubblewrap has a "Play Billing" option). Other payment
   methods for digital content are not allowed in Play.
4. **Server check of purchases** (Firebase or Supabase): the server asks
   Google whether a purchase is real and stores the premium status;
   otherwise premium is easy to fake. This also means accounts / sign-in.
5. **Premium for friends:**
   - **Promo codes** from Play Console for the one-time product — no code
     needed, limited number per quarter.
   - Or an **own list** on the server (sign in with Google, a "premium
     forever" flag set by you) — more flexible, needs the server.
6. **Kids rules for payments:** purchases behind the parent gate ⚙, no
   pressure on children to buy.
7. **Tax in Poland:** income from sales must be declared. For small amounts
   there is **działalność nierejestrowana** (no company needed while income
   stays below the quarterly limit, about 225% of the minimum wage); the
   income goes into the yearly PIT. **Check the current limits with an
   accountant (księgowy) before the first sale.**

---

## Sources (checked 22 Nov 2026)

- [App testing requirements for new personal developer accounts](https://support.google.com/googleplay/android-developer/answer/14151465?hl=en)
- [Target API level requirement](https://developer.android.com/google/play/requirements/target-sdk)
- [Families policy](https://support.google.com/googleplay/android-developer/answer/9893335?hl=en)
- [20 → 12 testers change (Android Authority, Dec 2024)](https://www.androidauthority.com/google-play-app-testing-requirement-3510580)
- [Families Self-Certified Ads SDK list (ads SDKs only)](https://support.google.com/googleplay/android-developer/answer/12955712)
- [Trusted Web Activity: Android concepts for web developers](https://developer.chrome.com/docs/android/trusted-web-activity/android-for-web-devs)
