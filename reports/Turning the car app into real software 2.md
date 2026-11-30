# Harden the PWA, then go native cheaply

**Bottom line.** Keep the vanilla-JS PWA and do not rewrite it. Make your data safe first (Phase 0, $0), then fill the feature gaps (Phase 1, $0). After that, the best "real software" step for one owner on an iPhone and no Mac is a **Capacitor shell around the same code**, built on a cloud Mac, installed through **internal TestFlight**, with **native local notifications** (no server). The verified cost is **$99/year** for the Apple account plus **$0** for builds on Codemagic's free plan (**500 macOS M2 minutes a month**). A free Cloudflare Worker is optional and only becomes necessary if you adopt Smartcar, because exchanging tokens needs a small server. Live odometer data changed since the first report: Smartcar's own public data lists a **US BMW 330 (2014 to 2026, gasoline) with an odometer signal**, so it is a real but untested route, with hard conditions (native iOS SDK, a server, 1 free vehicle, odometer on the free plan unverified, behavior after BMW's September 2025 block untested). Treat it as an optional spike, never a dependency; quick manual entry and an odometer photo are the guaranteed paths. **Single next step:** this week, run the free checks on your own phone (does `navigator.storage.persist()` return true in the Home Screen app, does a JSON restore round-trip, does an imported .ics alarm ring) and, in the same sitting, open a free Smartcar account and read which signals the Free plan includes.

Labels used throughout: **CONFIRMED** means read on an official page in round 2. **Inference** and **Opinion** are my judgment. **UNVERIFIED** means no readable primary source. All hour estimates are opinion.

## What changed from the first report

Round 1 had no page access and relied on search snippets. Round 2 opened the official pages on 2026-11-30. Corrections:

| Round 1 said | Round 2 found |
|---|---|
| Expo Production plan $99 or $199 (conflict) | **$199/month** (Starter $19/month; Free is 15 Android plus 15 iOS builds, so "about 30" meant 30 across both platforms) ([Expo pricing](https://expo.dev/pricing)) |
| Supabase paused projects restorable 1 year or 90 days (conflict) | **Up to 1 year**; warning email about a week before the pause ([Supabase pausing](https://supabase.com/docs/guides/platform/free-project-pausing)) |
| Resend free: 100/day, 3,000/month unconfirmed | **Both are on the official page**: 3,000/month and 100/day ([Resend](https://resend.com/pricing.md)) |
| D1 daily write cap "not found" | **100,000 rows written and 5 million rows read per day**, 5 GB total on Free ([D1 pricing](https://developers.cloudflare.com/d1/platform/pricing/)) |
| Smartcar free-tier size conflicting | **1 connected vehicle**, 3 simulated, "limited vehicle signals"; Build from $1.99 per vehicle per application per month ([Smartcar pricing](https://smartcar.com/pricing)) |
| Ionic Appflow as the no-Mac cloud build | **Discontinued for new customers**; existing users keep access to Dec 31, 2027 ([Ionic](https://ionic.io/blog/important-announcement-the-future-of-ionics-commercial-products)) |
| Capacitor build "needs a Mac or cloud build service (unverified)" | **CONFIRMED**: macOS and Xcode 26.0+ for Capacitor 8; a cloud macOS build works, with free tiers ([Capacitor](https://capacitorjs.com/docs/getting-started/environment-setup)) |
| Home Screen storage: bug-tracker evidence only | Official WebKit posts now cited (section 5); also non-browser apps get a smaller quota |
| "Three pushes then revoke" rule | **UNVERIFIED** on any WebKit page; only "we revoke its push subscription" when a handler shows no notification |
| Postmark free possibly per day (G2) | **100 per month**, never expires ([Postmark](https://postmarkapp.com/pricing)) |
| Live data: "no confirmed automatic path" | Smartcar has a **documented US 330 odometer entry**; still untested on a real car (section 6) |
| Guideline 4.8 assumed to name Sign in with Apple | Live wording no longer names it; the equivalent-login rule still applies to third-party logins ([Guidelines](https://developer.apple.com/app-store/review/guidelines/)) |
| TestFlight "Beta App Review" | Now called **TestFlight App Review**; same rules ([Apple](https://developer.apple.com/help/app-store-connect/test-a-beta-version/invite-external-testers/)) |

Unchanged and confirmed: **$99/year** Apple fee ([Apple](https://developer.apple.com/programs/enroll/)); TestFlight **100 internal testers, 10,000 external, 90-day builds**, six review submissions per 24 hours ([Apple](https://developer.apple.com/help/app-store-connect/test-a-beta-version/add-internal-testers/)); Workers Free 100,000 requests/day and 5 cron triggers ([Cloudflare](https://developers.cloudflare.com/workers/platform/limits/)); R2 10 GB free with no egress fees ([R2](https://developers.cloudflare.com/r2/pricing/)).

## Architecture: four paths, with the no-Mac route priced

Enrolling in the Developer Program works from the iPhone itself through the Apple Developer app, and confirmation can take up to 24 hours ([Apple help](https://developer.apple.com/help/account/membership/program-enrollment/)). A free Apple account cannot do what you need: builds expire after 7 days, 3 apps per device, no push or iCloud, and the free route requires a Mac ([Expo explainer of Apple's rules](https://expo.dev/blog/apple-developer-program-explained-free-vs-paid)).

| Path | What it unlocks | Verified cost | Effort (opinion) | Migration cost (opinion) | Main risk | No-Mac build route, exact numbers |
|---|---|---|---|---|---|---|
| **PWA plus serverless** | Web push, backup upload, email, hosted calendar feed | $0: Workers Free 100,000 req/day, 10 ms CPU, 5 crons; D1 100,000 writes and 5M reads/day | 8 to 15 h | Lowest: code kept | iOS web push is best-effort; you run a server; VAPID signing inside 10 ms CPU is untested | None needed, no native build |
| **Capacitor shell** | Local notifications (no server), native SQLite mirror, camera and OCR, TestFlight, Smartcar iOS SDK | $99/year | 15 to 30 h plus signing friction | Low: web code reused | Guideline 4.2 if released publicly; Capacitor docs call IndexedDB evictable on iOS; Xcode 26+ image needed | $99 plus Codemagic Free: 500 macOS M2 min/month, 1 parallel build, $0.095/min after (M4 $0.114) ([Codemagic](https://codemagic.io/pricing/)) |
| **SwiftUI** | Widgets, Live Activities, Siri, iCloud sync via CloudKit | $99/year | 80 to 150 h | Highest: full Swift rewrite, JSON import | Rewrite cost; hardest to build blind without a Mac | Same cloud runners; Xcode Cloud gives 25 compute hours/month but its workflows are set up in Xcode, so it is not a safe no-Mac pick ([Apple](https://developer.apple.com/xcode-cloud/)) |
| **Expo / React Native** | Native features in JavaScript | $99/year plus EAS: Free $0 (15 iOS builds/month, low-priority queue, no overages), Starter $19/month, **Production $199/month** | 60 to 120 h | High: rewrite from vanilla JS | Framework with no iPhone-only benefit; EAS building a Capacitor project is not shown | EAS Free as above ([Expo plans](https://docs.expo.dev/billing/plans/)) |

Other cloud-Mac numbers, all CONFIRMED: GitHub Actions macOS runners cost $0.062 per minute at 3 or 4 cores, with a $12 monthly credit on the Free plan (about 193 minutes, my arithmetic), and standard runners are free on public repos ([GitHub](https://docs.github.com/en/billing/reference/actions-runner-pricing)). Bitrise Hobby is 500 minutes a month with a 90-minute build timeout ([Bitrise](https://bitrise.io/pricing)). Codemagic can sign without Keychain or Xcode: create an App Store Connect API key in the web UI, then Codemagic generates the certificate and fetches the profile; Apple caps distribution certificates at 3 ([Codemagic signing](https://docs.codemagic.io/yaml-code-signing/signing-ios/)).

**Pick (opinion):** Capacitor on Codemagic. **Inference:** the sequence is enroll from the phone, create the app record and API key on the web, connect the repo to Codemagic, build on an Xcode 26+ image, upload to internal TestFlight, install via the TestFlight app, and re-upload every 60 to 80 days because builds die at 90. The owner as Account Holder is an eligible internal tester ([Apple](https://developer.apple.com/help/app-store-connect/test-a-beta-version/add-internal-testers/)). **UNVERIFIED:** whether `npx cap add ios` runs on Linux, real build duration, which Xcode versions Codemagic images carry, and Codemagic's Capacitor quick-start (the URL tried returned 404). This is why Phase 2 starts with a throwaway "hello world" build.

## Reminders ranked by server need

| Rank | Option | Server | Verified numbers | Verdict |
|---|---|---|---|---|
| 1 | Native local notifications (Capacitor Local Notifications) | None | Fires on-device, offline. The 64-pending cap is **UNVERIFIED on any official page** (Apple engineer forum posts only); design as "reschedule the nearest items on every app open" and check with `getPending()` | **Pick for one user once you have the native build** |
| 2 | Imported or subscribed .ics with alarms (what you have) | None | Alarm behavior and refresh rate for subscribed feeds: no official Apple statement found | **Pick for now, as the free floor.** Test an imported file first |
| 3 | Shortcuts personal automation | None | Scheduled on device ([Apple](https://support.apple.com/guide/shortcuts/apdfbdbd7123/)) | Only a "update your odometer" nudge |
| 4 | Web push from a Cloudflare Worker with cron | One Worker | Cron runs in UTC, changes can take up to 15 minutes to propagate and "scheduled invocations can be missed until propagation completes" ([Cloudflare](https://developers.cloudflare.com/workers/configuration/cron-triggers/)); Free cron CPU cap 10 ms | Pick **only if you refuse the $99** |
| 5 | Email from the same Worker | Same Worker | Resend Free 3,000/month and 100/day; Postmark Free 100/month | Good backup channel; Mail pushes on iPhone |
| 6 | OneSignal, FCM, Supabase | Managed | OneSignal Free "up to 1,000 monthly active users" for mobile push ([OneSignal](https://onesignal.com/pricing)) | Not needed for one user |
| 7 | SMS | API | About $0.0083 per segment plus carrier fees and registration (round 1, not re-verified) | Avoid |

Web push facts, CONFIRMED: Home Screen web apps get push from iOS 16.4, the permission request must follow a direct tap, and no Developer Program membership is needed ([WebKit](https://webkit.org/blog/13878/web-push-for-web-apps-on-ios-and-ipados/)). Declarative Web Push (iOS 18.4) needs no service worker, uses the integer `8030`, and has "no penalty for service workers failing to display a notification" ([WebKit](https://webkit.org/blog/16535/meet-declarative-web-push/)). No 2026 reliability data was found.

**Clear pick, now:** keep your Calendar .ics reminders and prove the alarms ring on your phone. **Clear pick, later (Phase 2):** Capacitor local notifications, with the .ics as backup. **Later still, for a beta:** server-sent push or email from a Worker, because other users' phones cannot be scheduled from your device. Design advice (opinion, no source): store the rule (every N miles or months, whichever first, plus last-done odometer and date), recompute the estimated due date from a 60 to 90 day average on every odometer entry, use stable IDs like `reminderId:stage` so rescheduling replaces rather than duplicates, show due dates as ranges, and nudge when the last odometer is stale.

## Data durability and sync: verified versus unverified

**What the WebKit pages say now (CONFIRMED).** Safari's 7-day rule deletes script-writable storage after seven days of Safari use without interaction, but Home Screen web apps "have their own counter of days of use" and WebKit says "We do not expect the first-party in such a web application to have its website data deleted" ([WebKit 2020](https://webkit.org/blog/10218/full-third-party-cookie-blocking-and-more/)). The 2023 storage policy gives a Home Screen web app the same quota as the browser (origin quota up to 60% of disk), says eviction is least-recently-used and can occur under storage pressure, exempts origins in persistent mode, and grants `persist()` using heuristics "like whether the website is opened as a Home Screen Web App" ([WebKit](https://webkit.org/blog/14403/updates-to-storage-policy/)). **New:** apps that are not browsers, which includes a Capacitor WKWebView app, get an origin quota of up to 15% of disk and 20% overall, still ample for a car log. Capacitor's own guide says IndexedDB is transient on iOS, recommends SQLite plugins as "the most widely supported option," and notes the native Preferences API avoids eviction but only for small data ([Capacitor storage](https://capacitorjs.com/docs/guides/storage)). iOS 26 opens every Home Screen site as a web app by default ([WebKit](https://webkit.org/blog/16993/news-from-wwdc25-web-technology-coming-this-fall-in-safari-26-beta/)).

**Still UNVERIFIED.** Whether `persist()` returns true on your phone (test it); whether iPhone backups include website data; OPFS eviction rules; what happens to on-phone data when a TestFlight build expires after 90 days; push subscription lifetime; the 2024 to 2026 WebKit bug reports (community evidence only); and that deleting the Home Screen icon wipes data (secondary guide only). **Opinion:** IndexedDB is a cache and the JSON backup is the system of record. Call `persist()` on launch, show a red "last backup" banner after 30 days, include compressed receipt photos in the export, and restore by merging on ID and updated-at.

**Sync, only if you want a beta or a second device.** Supabase Free is 500 MB database, 1 GB files, 2 active projects, paused after a week of low activity and restorable for up to a year ([Supabase](https://supabase.com/pricing)). Dexie Cloud Free is 3 production users and 100 MB; paid seats show as EUR 3 per 25 seats on the visible page while the page metadata says USD, so check the checkout currency ([Dexie](https://dexie.org/cloud/pricing)). D1 Free (100,000 writes a day) and R2 (10 GB, no egress fees) are enough for a small beta. Accounts-free multi-device sync on iPhone realistically means SwiftData with CloudKit, a rewrite (round 1, not re-checked). If a third-party login is used, guideline 4.8 requires an equivalent privacy-preserving option; using only your own sign-in is exempt ([Guidelines](https://developer.apple.com/app-store/review/guidelines/)). Keep the VIN out of file names, logs and analytics (inference).

## Live vehicle data: Smartcar is a real but untested route

**Verdict: do not depend on it; run a gated spike.** Smartcar's public Compatibility API, queried without authentication, returned 76 US BMW entries including **`BMW-330-2014-2026-ICE-US`** with a `Traveled Distance | Odometer | read_odometer` signal ([API](https://compatibility.api.smartcar.com/v3/compatible-vehicles?filter[region]=US&filter[make]=BMW)), and the lead researcher confirmed this directly. Smartcar's reliability table, last published October 2026, ranks US BMW data reliability 1 and command reliability 2, and lists US BMW freshness at 5 to 10 minutes for webhook subscribers ([Reliability](https://smartcar.com/docs/help/reliability-and-freshness.md); [Freshness](https://smartcar.com/docs/help/frequencies.md)). That is documentary support, not proof for your car: the dataset is model-level, and Smartcar says it "does not guarantee that a specific vehicle will be compatible" ([Compatible vehicles](https://smartcar.com/docs/api-reference/compatible-vehicles.md)).

**Exact conditions.**

| Condition | Status |
|---|---|
| Login must use the **native Smartcar iOS SDK**: outside the EU "Web-based consent flows are currently unavailable" ([Brand quirks](https://smartcar.com/docs/help/brand-quirks)) | CONFIRMED. A PWA cannot do it, so this needs the Capacitor or native build |
| A **small server** to exchange tokens | Standard OAuth practice and stated by the lead researcher; not quoted from a Smartcar page. A Cloudflare Worker with D1 or KV fits (inference) |
| **1 connected vehicle** on Free, plus "limited vehicle signals" ([pricing](https://smartcar.com/pricing)) | CONFIRMED |
| **Odometer included on the Free plan** | **UNVERIFIED**. If excluded, Build is $1.99 per vehicle per application per month, about $24/year (my arithmetic) |
| Webhook for 5 to 10 minute freshness | Needs a server endpoint. Without a webhook, collection is "roughly once a day" ([Freshness](https://smartcar.com/docs/help/frequencies.md)); **inference:** daily is enough for mileage, so skip the webhook |
| Active ConnectedDrive services | Smartcar returns a subscription error when data is over a month old ([Brand quirks](https://smartcar.com/docs/help/brand-quirks)) |
| Behavior after BMW blocked third parties on Sept 29, 2025 ([Home Assistant alert](https://alerts.home-assistant.io/alerts/bmw_connected_drive/)) | **UNTESTED**. No Smartcar statement about the event and no 2026 user report of a US G20 found |
| Continuity after Smartcar's acquisition (site banner: "acquired by Everyday Electric (formerly Renew Home)") ([Smartcar](https://smartcar.com/product/compatible-vehicles)) | **UNVERIFIED** for the free tier |

**Everything else is weaker.** The unofficial MyBMW route is dead: the library is deprecated and PyPI shows no release after 2026-03-07 ([PyPI](https://pypi.org/pypi/bimmer-connected/json)). BMW CarData is described as "for EU users" by the library maintainers ([README](https://raw.githubusercontent.com/bimmerconnected/bimmer_connected/master/README.rst)), and High Mobility lists European markets only ([High Mobility](https://docs.high-mobility.com/oem-guides/bmw-and-mini.md)). **CarData for the US is UNVERIFIED**: BMW's pages were unreadable. Do not rely on the community "register from another region" trick (may breach terms, inference). DIMO supports 2006+ 3-Series only through an OBD-port device with its own cellular link ([DIMO](https://dimo.org/vehicles/bmw/3-series)), which risks conflicting with a tuner that uses the car's CAN/OBD connection ([Burger JB4](https://www.burgertuning.com/products/bmw-b38-b46-b48-jb4-tuner)); whether BimmerLink or OBDLink can read the G20 odometer is unverified.

**Cheap test, in order (hours are opinion).** First, free and about 15 minutes: create a Smartcar account (no card) and read which signals the Free plan lists (UNVERIFIED that the dashboard shows this); also look for a CarData menu in your US My BMW portal. Second, only once Phase 2's Codemagic "hello world" works: a throwaway test build with the Smartcar iOS SDK and a 30-line Worker for the token exchange, 6 to 12 hours, **$0 beyond the $99 you are already paying**. Pass: the odometer value matches the cluster within a mile on three separate days, including after the car has sat. Kill: login fails, odometer is gated behind a paid plan you do not want, or data is stale; then stop and keep manual entry.

**Comparison.**

| Method | Typing | Needs | Works today | Verdict |
|---|---|---|---|---|
| Quick manual entry (odometer prefilled, one tap) | Seconds | Nothing | Yes | **Default, build in Phase 0** |
| Odometer photo with on-device OCR (VisionKit `DataScannerViewController` or Vision `VNRecognizeTextRequest`) | One tap to confirm | Native build and camera permission ([Apple](https://developer.apple.com/documentation/visionkit/datascannerviewcontroller.md)) | Not in PWA; cluster glare and font accuracy untested; device and OS minimums not read | **Phase 2 option, M** |
| Smartcar | Zero | Native SDK, server, odometer on free plan, post-Sept-2025 test | Unknown | **Optional spike** |

**Opinion:** for one owner, mileage changes slowly, so weekly entry is enough and Smartcar saves little typing. Its main value would be as a beta feature for other G20 owners, where each user is a separate $1.99 per vehicle (inference).

## Ranked features and what not to build

| Rank | Feature | Effort | Note |
|---|---|---|---|
| 1 | Backup, restore and export with a last-backup banner; call `persist()` | S | Data loss is the top complaint in competitor forums (round 1) |
| 2 | Per-item "BMW booklet vs your setting" with source and confidence label | S | The differentiator; already built |
| 3 | Quick log: last odometer prefilled, one-tap | S | Doubles as the odometer fallback |
| 4 | Odometer-aware due dates with date fallback and stale-mileage nudge | M | Fixes the main reminder failure |
| 5 | Receipt photo attach (no OCR), included in export | S | Resale proof |
| 6 | Tune and mod log, registration, insurance, inspection reminders | S | Car-specific; log facts only |
| 7 | Resale-ready PDF history | M | Round 1 found competitors weak here |
| 8 | Native local notifications | M | Phase 2 |
| 9 | Odometer photo OCR | M | Phase 2, native only |
| 10 | Smartcar auto-mileage | L | Gated spike, only after the test passes |
| 11 | Widget or Siri "what is due" | L | Needs Swift extension (round 1) |

**Do not build (opinion):** live OBD dashboards (BimmerLink exists and the tune may conflict), GPS trip logging, scraping My BMW (blocked since Sept 2025, likely against terms), SMS reminders, ads or subscriptions, resale-value estimates without data, community features, a SwiftUI or Expo rewrite, and a backend with accounts before a beta is real.

## Phased roadmap with dollars and hours

| Phase | What | Dollars | Hours (opinion) | Decision point |
|---|---|---|---|---|
| **0. Harden** | `persist()`, backup banner, photo-inclusive export, tested restore, .ics alarm test, Quick log | $0 | 6 to 12 | Does `persist()` return true? Do .ics alarms ring? |
| **1. Fill gaps** | Odometer-aware dates, stale nudge, tune log, renewals, PDF export | $0 | 12 to 25 | Good enough without native reminders? If yes, you may stop here |
| **2a. Native shell** | "Hello world" Capacitor build through Codemagic to internal TestFlight, then port the app, local notifications, SQLite mirror | $99/year plus $0 Codemagic | 15 to 30 | Did the cloud build and signing work without a Mac? If not, fall back to Worker web push ($0) |
| **2b. Live data spike** (optional) | Smartcar iOS SDK test plus token-exchange Worker; OCR as the alternative | $0, or about $24/year if odometer is paid | 6 to 12 (spike), 4 to 8 (Worker) | Pass or kill per the criteria above |
| **3. Beta** (only if wanted) | Accounts, sync, privacy policy, external TestFlight | $99/year plus $0 to $25/month (Supabase Pro $25; Dexie about EUR 3 per 25 seats) | 40 to 100 | Guideline 4.2 risk; the first external build gets a full TestFlight App Review; no review turnaround time is published |

TestFlight external limits: 10,000 testers by email or public link, a beta description is required, and you must create an internal group first ([Apple](https://developer.apple.com/help/app-store-connect/test-a-beta-version/invite-external-testers/)). Guideline 4.2 says an app should "elevate it beyond a repackaged website" ([Guidelines](https://developer.apple.com/app-store/review/guidelines/)); Apple's pages do not say whether it is applied to internal-only builds (inference: unlikely). Dollar totals are cited tiers; hours are mine.

## What only you can decide or do

1. Whether to pay the $99/year (individual; your legal name is the seller name) and enroll, which can be done from your iPhone.
2. Whether you accept a cloud Mac build with the $0 free tiers, since you have no Mac, and whether a public repo for CI is acceptable (it exposes source).
3. Whether a small Worker is acceptable, needed only for Smartcar or non-native push.
4. The on-phone tests: `persist()`, a full restore, a .ics alarm, and later `getPending()` for the notification cap.
5. Signing into your US My BMW portal to look for a CarData menu, and confirming your ConnectedDrive services are active.
6. Creating the Smartcar account and reading the Free plan's signal list; then running the spike if you want it.
7. Whether you want a beta at all, and what you would tell other owners about tuned cars and warranty. Your own warranty and service-plan terms must come from your paperwork.

## Pages verified in round 2 (2026-11-30)

Apple: [enroll](https://developer.apple.com/programs/enroll/), [enrollment help](https://developer.apple.com/help/account/membership/program-enrollment/), [internal testers](https://developer.apple.com/help/app-store-connect/test-a-beta-version/add-internal-testers/), [external testers](https://developer.apple.com/help/app-store-connect/test-a-beta-version/invite-external-testers/), [TestFlight overview](https://developer.apple.com/help/app-store-connect/test-a-beta-version/testflight-overview/), [App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/), [Xcode Cloud](https://developer.apple.com/xcode-cloud/). WebKit: [13878](https://webkit.org/blog/13878/web-push-for-web-apps-on-ios-and-ipados/), [16535](https://webkit.org/blog/16535/meet-declarative-web-push/), [14403](https://webkit.org/blog/14403/updates-to-storage-policy/), [10218](https://webkit.org/blog/10218/full-third-party-cookie-blocking-and-more/), [16993](https://webkit.org/blog/16993/news-from-wwdc25-web-technology-coming-this-fall-in-safari-26-beta/). Cloudflare: [Workers pricing](https://developers.cloudflare.com/workers/platform/pricing/), [limits](https://developers.cloudflare.com/workers/platform/limits/), [cron](https://developers.cloudflare.com/workers/configuration/cron-triggers/), [D1](https://developers.cloudflare.com/d1/platform/pricing/), [R2](https://developers.cloudflare.com/r2/pricing/). Capacitor and builds: [environment setup](https://capacitorjs.com/docs/getting-started/environment-setup), [Local Notifications](https://capacitorjs.com/docs/apis/local-notifications), [storage](https://capacitorjs.com/docs/guides/storage), [Ionic announcement](https://ionic.io/blog/important-announcement-the-future-of-ionics-commercial-products), [Codemagic pricing](https://codemagic.io/pricing/), [Codemagic signing](https://docs.codemagic.io/yaml-code-signing/signing-ios/), [GitHub runners](https://docs.github.com/en/billing/reference/actions-runner-pricing), [Bitrise](https://bitrise.io/pricing), [Expo pricing](https://expo.dev/pricing), [EAS plans](https://docs.expo.dev/billing/plans/). Vendors: [Resend](https://resend.com/pricing.md), [Postmark](https://postmarkapp.com/pricing), [OneSignal](https://onesignal.com/pricing), [Supabase pricing](https://supabase.com/pricing), [Supabase pausing](https://supabase.com/docs/guides/platform/free-project-pausing), [Dexie Cloud](https://dexie.org/cloud/pricing). Live data: [Smartcar pricing](https://smartcar.com/pricing), [Smartcar BMW](https://smartcar.com/brand/bmw), [brand quirks](https://smartcar.com/docs/help/brand-quirks), [freshness](https://smartcar.com/docs/help/frequencies.md), [reliability](https://smartcar.com/docs/help/reliability-and-freshness.md), [odometer signal](https://smartcar.com/docs/api-reference/signals/odometer.md), [compatibility API result](https://compatibility.api.smartcar.com/v3/compatible-vehicles?filter[region]=US&filter[make]=BMW), [Home Assistant alert](https://alerts.home-assistant.io/alerts/bmw_connected_drive/), [bimmer_connected README](https://raw.githubusercontent.com/bimmerconnected/bimmer_connected/master/README.rst), [High Mobility](https://docs.high-mobility.com/oem-guides/bmw-and-mini.md), [DIMO](https://dimo.org/vehicles/bmw/3-series), [Burger JB4](https://www.burgertuning.com/products/bmw-b38-b46-b48-jb4-tuner).

**Still unverified:** BMW CarData for US vehicles (BMW pages unreachable or empty SPAs); odometer on the Smartcar Free plan; Smartcar behavior after Sept 2025 on a real car; Smartcar free-tier continuity after the acquisition; Smartcar's token-exchange requirement from a Smartcar page; the 64-pending-notification cap on an official page; that internal TestFlight builds skip review; TestFlight App Review turnaround; the privacy-policy requirement for external TestFlight on an Apple page; whether `cap add ios` runs on Linux and Codemagic's Xcode versions and build time; whether VAPID signing fits 10 ms CPU; subscribed .ics alarm and refresh behavior; iPhone backup of website data; Dexie billing currency; the "three pushes" revocation rule; whether BimmerLink or OBDLink can read the odometer; Enode, Otonomo, Mojio and Invers.

## Conclusion

The round 2 evidence shifts the plan in two ways. The Mac question is settled in principle: a cloud Mac plus a $99 account is a documented, near-zero-marginal-cost route, so native local notifications are no longer gated on buying hardware, only on a "hello world" build proving the toolchain. And live mileage moved from "dead end" to "one unproven door," but the door only opens from inside the native app, which is one more reason to do the Capacitor step first and to treat Smartcar as a bonus that must earn its place in a seven-day test.

The deeper takeaway is sequencing. Everything that protects your data and your reminders is free and available now, and everything that costs money ($99, a Worker, a possible $1.99 a month) can be deferred until a cheap test says it is worth it. Build the manual odometer flow as if Smartcar will never work, and you lose nothing if it does.
