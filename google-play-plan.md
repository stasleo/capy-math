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

## Step 0. Prepare the web app 🤖

Before anything goes to Google, the app must pass the Families (kids) rules.

1. **Remove or switch off analytics in the Play version.** `index.html` loads
   GoatCounter (`gc.zgo.at/count.js`). It is privacy-friendly, but an app
   aimed only at children may not include any SDK/API not approved for
   child-directed services, and everything sent must be declared. Simplest:
   do not count visits when the app runs inside the Play wrapper (detect it by
   `document.referrer` starting with `android-app://`), or drop GoatCounter
   entirely.
2. **Host the font ourselves.** The page loads Google Fonts from
   `fonts.googleapis.com`, which sends the child's IP address to Google. Put
   the font file in the repo instead. This also makes the app fully offline.
3. **Privacy policy page** `privacy.html` in the repo (all 10 languages, or
   at least EN + the main ones): what is stored (progress, settings, only on
   the phone), what is sent (nothing), no ads, no accounts, contact email,
   how a parent can delete data (clear app data / uninstall). It must be at a
   public URL: `https://stasleo.github.io/capy-math/privacy.html`.
4. Check the manifest (`manifest.webmanifest`): name, icons (512 px and
   maskable are already there), `start_url`, `scope`, theme colours. ✅ Mostly
   done.
5. Make sure links that leave the app (if any) are behind the parent gate ⚙.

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
2. `npx @bubblewrap/cli init --manifest https://stasleo.github.io/capy-math/manifest.webmanifest`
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
| Data safety | "No data collected, no data shared" — true only after Step 0 (no analytics, no Google Fonts) |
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

- Web updates (`index.html` on `main`) reach Play users automatically, like
  today. Bump the version as usual.
- New `.aab` only when the wrapper changes (icon, name, new Android target
  API each year — Google raises the target every August).
- Answer Play Console policy emails; kids apps get checked more often.

## Rough timeline

| Week | What |
|---|---|
| 1 | Account + ID check (👤), web app fixes and privacy page (🤖) |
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
- [Trusted Web Activity: Android concepts for web developers](https://developer.chrome.com/docs/android/trusted-web-activity/android-for-web-devs)
