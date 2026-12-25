# AnkAstro Android app: research and plan

Research date: 25 December 2026. Status: **proposal, nothing built yet**.

## 1. Goal and recommendation

Ship AnkAstro on Google Play with real 3D experiences, reusing the existing React app.

**Recommended:** wrap the current React + Vite app with **Capacitor**, add 3D with **three.js** (through `@react-three/fiber` v8, which matches React 18), and add native features through Capacitor plugins.

| Option | Reuse of current code | 3D | Verdict |
|---|---|---|---|
| Capacitor + three.js | High: screens, logic, Supabase | WebGL in the system WebView | **Recommended** |
| React Native / Expo | Logic only; every screen rewritten | expo-gl runs GL calls on the JS thread; newer R3F needs React 19 | Only if WebView 3D is too slow |
| Kotlin + Filament | None | Best performance | Too large a rewrite for this product |

**Decision gate:** in Phase 2, build one 3D scene and measure it on a real low-end phone. Under 30 fps after optimisation means revisiting this choice.

## 2. Current state (checked on `main`)

| Check | Result |
|---|---|
| Production build | Passes |
| Frontend tests / Python tests | 47 of 47 / 4 of 4 pass |
| TypeScript check of app code | 20 errors (`npm run typecheck` checks no files) |
| Lint | 425 errors, 27 warnings |
| Phone-width layout (412 px) | No sideways page scroll on the routes tried; the floating chat button covers buttons; the pricing header clips the language switch |
| 3D code or 3D models | None |
| PWA | Basic manifest; service worker caches nothing, so no offline use |

Backend calls to Supabase were blocked in the test environment, so signed-in screens and live data were not exercised.

## 3. Blockers to fix before any app work

### 3.1 Planet positions are wrong
`project/src/lib/vedicAstrologyEngine.ts` uses simplified mean longitudes for the planets and does not convert them to positions as seen from Earth. Compared with the `astronomy-engine` library over 164 charts (1970 to 2010, four dates a year, noon, Delhi):

| Body | Mean error | Charts in the wrong zodiac sign |
|---|---|---|
| Sun | 0.2° | 2% |
| Moon | 0.2° | 1% |
| Mars | 25.4° | 71% |
| Mercury | 76.1° | 86% |
| Jupiter | 7.1° | 16% |
| Venus | 61.9° | 81% |
| Saturn | 7.6° | 27% |

The comparison used an approximate Lahiri ayanamsa (23.853° at J2000 plus precession). That is far too small a difference to explain these errors.

Also in the same file:
- An unrecognised birth city silently becomes New Delhi.
- Time zones are fixed offsets, so daylight saving and historical changes are ignored.
- Retrograde is hardcoded to false for the five planets.

**Fix:** replace the planet maths with `astronomy-engine` (MIT licence), add a Lahiri ayanamsa and a true retrograde test, use a full place search with IANA time zones, and add reference tests against published ephemeris values. Swiss Ephemeris is the other option, but it is AGPL or a paid licence. Also check `astrologyLite.ts`, `panchangEngine.ts`, the Python engine and reports already sold.

### 3.2 Access control and payments
- Rebuild admin access so it is decided only by server-side roles, and review Supabase row-level security on every table.
- Checkout currently reports success without taking payment. Create orders and verify payment on the server; never trust a price sent by the app.

### 3.3 Claims shown to users
Confirm that "India's #1", "4.9/5 from 25,000+ Seekers", "Certified Gemstones" and any discounts are true and provable. Remove those that are not before a store review sees them.

## 4. Research findings that shape the plan

**Play requirements**
- New apps and updates must target Android 16 (API 36) from 31 August 2026 (third-party sources; confirm in Play Console).
- A personal developer account created after 13 November 2023 needs a closed test with at least 12 testers opted in for 14 days in a row before production access. Organisation accounts are reported to be exempt but need a D-U-N-S number.
- Apps with accounts must offer account and data deletion in the app and on the web. No such flow was found in this code.
- Apps with AI-generated content need in-app reporting of offensive output.

**Payments**
- Digital goods (reports, AI chat credits, Plus membership) must use Google Play Billing. India also allows an alternative billing system offered beside Play Billing, at a service fee 4% lower, with enrolment and reporting duties. A plain Cashfree button for digital reports is not allowed.
- Physical goods (T-shirts, gemstones, yantras) are exempt, so Cashfree and COD are fine for the shop.
- A court challenge to Play billing rules was before India's Supreme Court in November 2026. Recheck before launch.

**Market**
- Sensor Tower estimates India's astrology app downloads at over 190 million from January to November 2026, up 107%. Astrotalk leads, then AstroSage Kundli. Astrotalk disputes the report.
- AI astrology is a headline feature in half of the top 10.
- The same estimates show low in-store revenue (about $544,000), so downloads alone will not make money. In-store figures likely miss outside payments.

**Positioning:** do not compete on live astrologer calls at launch. Compete on a 3D kundli that explains itself, combined numerology and astrology, and Hindi, Hinglish and English.

## 5. Product scope

### Version 1
| Area | Screens |
|---|---|
| Onboarding | Language, sign-in (phone OTP, Google), birth date, time and place |
| Home | Today's number and panchang, 3D sky, shortcuts |
| Kundli | **3D kundli**, 2D North/South charts, houses, planets, dasha |
| Numbers | Mulank, Bhagyank, Naamank, **3D Lo Shu grid**, compatibility |
| Reports | Catalogue, purchase, in-app reader, save and share PDF |
| AI chat | Personas, free quota, report-a-reply button |
| Profile | Family profiles, orders, notifications, delete account |

### Version 1.1 and later
Shop with 3D product viewer, AR try-on of yantra placement, home-screen widget, live consultations.

The admin panel stays on the web and is left out of the app build.

### Navigation
Five bottom tabs: Home, Kundli, Reports, Chat, Profile. Move the floating chat button into the Chat tab.

## 6. 3D design

| Scene | What it shows | How it is made | Phase |
|---|---|---|---|
| Kundli chakra | 12 houses and 9 grahas; tap for details; rotate and zoom | Code-generated geometry driven by the corrected engine | 2 |
| Live sky | Planets along the zodiac for any date; time slider | Spheres and compressed textures | 4 |
| Lo Shu grid | 3×3 blocks, height shows how often a digit appears | Code-generated | 4 |
| Number reveal | Short animation for Mulank and Bhagyank | Extruded text | 4 |
| Product viewer | T-shirt, gemstone, yantra | Modelled in Blender from real products | 1.1 |

Code-generated scenes need no 3D artist. Product models do, and must match what is shipped. Record the licence of every texture and model in `ASSETS.md`.

**Performance budget** (starting targets to measure, not guarantees)
- 30 fps minimum on a low-end phone, 60 fps on mid-range
- Under 50 draw calls and 100,000 triangles per scene
- glTF with KTX2 textures, at most 1024 px on low-end devices
- 3D code and assets load only when a 3D screen opens; under 5 MB for version 1
- Render only when something changes; pause in the background

**Fallbacks:** every 3D screen has a 2D equivalent, used when WebGL fails, the device is weak, or "reduce motion" is on.

## 7. Architecture

```
project/
  src/features/three/     scenes, loaders, quality settings, 2D fallbacks
  src/platform/           one interface, web and Android implementations:
                          billing, files, share, notifications, auth, links
  android/                generated by Capacitor, committed
supabase/functions/       orders, payment and purchase verification,
                          account deletion, AI report flagging, push
```

- **Packaging:** web assets are bundled in the app, not loaded from the website.
- **Versions:** Capacitor 9 (needs Node 24), target SDK 36; confirm the minimum SDK when the project is created.
- **Data:** Supabase stays the single backend. The PHP and Laravel code are not used by the app; decide separately whether to delete them.

### Things that break when a web app is wrapped
| Problem | Fix |
|---|---|
| `fetch('/api/shop.php')` is a relative path | Move orders to a Supabase function |
| Google sign-in is blocked inside WebViews | Native Google sign-in plugin |
| Email links open the browser | Android App Links |
| PDF download does nothing | Filesystem and Share plugins |
| Edge-to-edge on Android 15 and later | Safe-area insets on header and bottom bar |
| Hardware back button | Map to router history |
| Function CORS rules | Allow the app's origin |

### Native features
Push notifications (daily number, order status), biometric lock, share sheet, offline kundli and saved reports, deep links, haptics, in-app review and update. These also make it more than a wrapped website.

## 8. Privacy and security
- Birth details and names are personal data: collect only what is needed, publish a privacy policy, fill in the Data safety form to match, and check duties under India's DPDP Act.
- No secrets in the app bundle; all keys for payments, AI and SMS stay in server functions.
- Rate-limit OTP and AI endpoints.
- Show a clear "for guidance, not medical, legal or financial advice" notice.

## 9. Phases

| Phase | Work | Done when |
|---|---|---|
| 0. Fix the foundation | Planet engine, places and time zones, admin access, row-level security, checkout, type errors, CI | Reference charts match within 0.5°; type check runs clean in CI; unpaid orders cannot be marked paid |
| 1. Android shell | Capacitor project, icons, splash, back button, safe areas, native sign-in, app links, PDF save | Debug APK signs in and opens a report on a real phone |
| 2. 3D proof | Kundli chakra with 2D fallback, performance measurement | Meets the budget on a low-end phone, or the framework choice is revisited |
| 3. Money and compliance | Play Billing with server verification and refunds, account deletion, AI reporting, privacy policy | Test purchases unlock and refunds revoke; deletion removes data |
| 4. Full experience | Remaining 3D scenes, notifications, offline, Hindi and Hinglish review | All version 1 screens pass on test devices |
| 5. Release | Signed AAB, Play App Signing, store listing, closed test, staged rollout | Production access granted; crash-free rate at least 99.5% |

Order matters: Phase 0 comes first. Open the Play developer account during Phase 0 because verification and closed testing take calendar time.

## 10. Testing
- Unit tests for every calculation, with published reference charts
- Playwright tests at phone sizes for the main journeys
- Device matrix: one low-end (3 GB RAM), one mid-range, one recent flagship, across Android 8 or the confirmed minimum up to 16
- Real-device 3D measurements (emulators are not representative)
- Payment tests: success, failure, app closed mid-payment, refund

## 11. Needed from the owner
1. Google Play developer account: personal or organisation?
2. App name (the repo uses both AnkAstro and AnkJyotish) and package ID, which cannot change after release
3. Access to the Supabase project (preferably a staging copy)
4. Cashfree test keys, set as server secrets
5. A Firebase project for push notifications
6. A low-end Android phone for testing, and at least 12 testers
7. Whether version 1 includes the shop
8. Who validates astrology results (a practising jyotishi)

## 12. Sources
- [Play target API level (third party)](https://visualinnovate.com/en/updates/google-play/google-play-target-api-level-requirement/)
- [Closed testing requirement](https://support.google.com/googleplay/android-developer/answer/14151465)
- [Play payments policy](https://support.google.com/googleplay/android-developer/answer/10281818)
- [Billing changes for India](https://support.google.com/googleplay/android-developer/answer/13306652)
- [Supreme Court case](https://www.medianama.com/2026/11/223-google-play-billing-case-supreme-court/)
- [Account deletion](https://support.google.com/googleplay/android-developer/answer/13327111)
- [AI-generated content](https://support.google.com/googleplay/android-developer/answer/13985936)
- [India astrology app market (TechCrunch)](https://techcrunch.com/2026/12/20/in-india-astrology-apps-have-overtaken-dating-apps-with-a-boost-from-ai/)
- [Sensor Tower report](https://sensortower.com/blog/india-astrology-app-market-2026)
- [Capacitor support policy](https://capacitorjs.com/docs/next/main/reference/support-policy)
- [Three.js in React Native](https://threejsresources.com/guides/react-native)
- [Swiss Ephemeris licensing](https://www.astro.com/swisseph/swephinfo_e.htm)
- [Astronomy Engine](https://npmjs.com/package/astronomy-engine)

Not verified by this research: Play's rules on WebView-based or astrology apps specifically, and WebView 3D performance on Android (Phase 2 measures it).
