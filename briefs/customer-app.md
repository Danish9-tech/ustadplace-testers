# Brief: UstadPlace (Customer Flutter App)

Read `AGENT_BRIEF.md` first: its tools, rules and final report all apply.
This brief adapts the goal to the UstadPlace Customer app (`pk.ustadplace.app`).

## What the app is
Voice-first home repair and live PKR bidding marketplace for customers. Built with Flutter, featuring an intro gate, authentication, a live `flutter_map` radar home screen with a draggable bottom sheet, trade filter chips, voice/text job posting, live technician bidding, active job tracking (4-digit Start PIN, chat, safety share), Urdu RTL toggle, and light/dark theme toggle.

## Test priority (reach core screens first)
- Go directly to the **Email** tab (Phone SMS OTP is not active on Staging).
- **Create a fresh account early** using a unique throwaway email (e.g. `anna.test.8472@example.com` — pick any random digits) and a 6+ character password **before** spending turns on negative/empty validation tests.
- Avoid pressing system Back on the root auth screen (it exits the app).
- Once signed in, spend most of your budget testing the **core post-login screens**: home radar map, bottom sheet (`0.38` / `0.72` / `0.92`), trade filter chips, job posting screen, tabs, profile/settings, Urdu (RTL), and dark mode.

## Test data & safety
- Never use a real phone number, real email, or real personal data.
- For email/account fields, use `success+<persona>@simulator.amazonses.com` or `<persona>@example.com`.
- If a step asks for an OTP/SMS verification code or real phone call, treat it as blocked/auth-gated, screenshot it, and note whether a demo/guest/skip path exists.
- Out of scope: real payments, sending real WhatsApp/SMS messages outside the app, and placing real phone calls. Stop before confirming external shares or calls.

## Your goal (as your persona)
1. **Launch & intro:** Go through the intro screen (`CustomerYangoIntroGate`) and note loading speed, visual clarity, and any overflow/clipping.
2. **Authentication:** Inspect the auth screen (`CustomerAuthScreen`). Check field layout, keyboard overlap, error validation on invalid/empty input, and whether you can sign in or explore further.
3. **Home radar & bottom sheet (if reachable):**
   - Look at the map radar, trade filter chips, and the draggable bottom sheet (`0.38`, `0.72`, `0.92` snaps).
   - Check the voice orb ("Hold to Speak / بول کر بتائیں") and job posting screen (`PostJobScreen`) layout and empty/error states.
4. **Language & theme:** If the Urdu (RTL) toggle and dark/light theme toggle are reachable, switch each one on, inspect layout mirroring/alignment/contrast, and look for clipped text or Flutter yellow/black overflow stripes.
5. **Accessibility & device fit:** Pay special attention to touch target sizes (48 dp), button labels, notch/home-bar safe areas, large font scaling, and dark mode contrast on your device.
