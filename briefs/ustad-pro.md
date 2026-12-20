# Brief: UstadPlace Pro (Technician Flutter App)

Read `AGENT_BRIEF.md` first: its tools, rules and final report all apply.
This brief adapts the goal to the UstadPlace Pro technician app (`pk.ustadplace.pro`).

## What the app is
Technician dispatch app for UstadPlace Pros (0% commission). Built with Flutter, featuring an entry/splash and auth gate, a 3-tab/shell workspace (Live Jobs, Radar Map, Inbox/Chat, Profile/Settings), an Active ON/OFF toggle, KYC onboarding, NayaPay Pass wallet, Urdu RTL toggle, and light/dark theme toggle.

## Test priority (reach core screens first)
- Go directly to the **Email** tab (Phone SMS OTP is not active on Staging).
- **Create a fresh account early** using a unique throwaway email (e.g. `anna.pro.8472@example.com` — pick any random digits), a valid dummy phone (`0300-1234567`), and a 6+ character password **before** spending turns on negative/empty validation tests.
- Avoid pressing system Back on the root auth screen (it exits the app).
- Once signed in, spend most of your budget testing the **core post-login screens**: Live Jobs, Radar Map, Inbox, Profile/Account Settings, Active ON/OFF toggle, KYC/Wallet layout (no real uploads/payments), Urdu (RTL), and dark mode.

## Test data & safety
- Never use a real phone number, real CNIC, real selfie, real email, or real payment details.
- For email/account fields, use `success+<persona>@simulator.amazonses.com` or `<persona>@example.com`.
- If a step asks for an OTP/SMS verification code, background location permission, notification permission, or full-screen ring permission, screenshot the prompt and report how the app behaves both when granted and when denied (if reachable).
- Out of scope: real NayaPay/wallet top-ups, real KYC document uploads, live background GPS tracking over long periods, and external Google Maps navigation or phone calls. Stop before leaving the app or submitting real payments/documents.

## Your goal (as your persona)
1. **Launch & auth gate:** Go through the splash/entry screen (`ProEntryGate`) and auth flow. Check loading states, layout, keyboard overlap, and validation errors on empty/invalid input.
2. **Permissions:** Note what permission dialogs appear (location, notifications, etc.), whether the app explains why they are needed, and whether it recovers cleanly if denied.
3. **Workspace & navigation (if reachable):**
   - Inspect the shell tabs (Live Jobs, Radar Map, Inbox, Profile/Account Settings) and empty states.
   - Look at the persistent Active ON/OFF toggle positioning and readability.
   - Check the KYC onboarding screen and Wallet/Pass screen layout without submitting real data or payments.
4. **Language & theme:** If the Urdu (RTL) toggle and dark/light theme toggle are reachable, switch each one on, verify RTL mirroring/alignment, contrast, and look for clipped text or Flutter yellow/black overflow stripes.
5. **Accessibility & device fit:** Pay special attention to touch target sizes (48 dp), unlabeled icon buttons, notch/home-bar safe areas, large font scaling, and dark mode contrast on your device.
