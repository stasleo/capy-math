# Capy Math — to-do list

Finished work is listed in [release-notes.md](release-notes.md).

## Next up

### Menu behind the ⚙️ gear (asked 13 Dec 2026)
Instead of opening the settings right away, the gear opens a small menu:
- **About the app:** name, version, short description, link to the privacy
  policy.
- **Contact us:** a form with a reason (🐞 bug, 💡 feature request, other), a
  text field, adding pictures (screenshots), and a box "Add system info" (app
  version, screen size, OS/browser).
- **Settings:** the parent settings as today.

All three new texts in every app language.

**Privacy check (kids' app: Google Play Families policy, COPPA, GDPR art. 8):**
- **Put the whole menu behind the grown-ups check** (gear → sum → menu). Play
  Families wants contact forms, links out of the app and anything that sends
  data to sit behind a parent gate; it also keeps a child from writing to us
  and sending us pictures. "About" alone is harmless, but one gate for the
  whole menu is simpler than gating two of three items.
- **Where the form goes decides everything:**
  1. *Email, no server (recommended for now).* "Send" opens the parent's own
     email app with the reason, text and system info filled in (`mailto:` on
     the web; Android share sheet in the Play app, which can also attach the
     pictures; on the web the parent attaches pictures by hand, `mailto:`
     can't). The app itself sends nothing, so Data safety can stay "No data
     collected" and no consent screen is needed. The privacy policy gets one
     line: "If you write to us, we get your email address and what you send;
     we use it only to answer and delete it after N months."
  2. *Our own endpoint (e.g. a Cloudflare Worker that forwards to email).*
     The app then collects data itself: Data safety must list it (messages,
     photos, app info, email if asked for a reply address), the privacy policy
     needs what/why/how long, pictures must be shrunk and stripped of EXIF
     (GPS, camera), plus size limits and spam protection. Only worth it if
     email turns out to be too awkward.
  3. *A third-party form (Google Forms, Formspree...):* same duties as 2 plus
     another company in the policy. Not recommended.
- **System info:** only app version, screen size and OS/browser name, no
  device ids, no game history. The box is **off by default**, and the exact
  text that will be added is shown before sending (and is visible in the
  email anyway).
- **Pictures:** warn under the button "Make sure the picture shows no names
  or faces". Screenshots of the app itself are fine.
- **Never ask for the child's name or age** in the form; the reply address is
  the parent's own email.

## Maybe later
- Pictures for younger kids (apples, oranges) next to the numbers.
- Round numbers (e.g. 39−10) are still possible on Medium.
- Copyright notice in README ("all rights reserved").
- Count a right answer in "My mistakes" mode as "learned" for the weak list too
  (right now only normal games update it).
