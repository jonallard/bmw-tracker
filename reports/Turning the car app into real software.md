# Harden the PWA first, then add native reminders

**Bottom line.** Keep the current PWA and do not rewrite it. Spend the first phase making your data safe and testing what the phone already does for free (storage persistence, backup, calendar alarms). Then pick one reminder upgrade. The no-server option is a Capacitor-wrapped build of the same code with native local notifications (about $99/year for the Apple account). The alternative is a free Cloudflare Worker that sends web push, which is a small server you have said you are not ready for. My opinion is the Capacitor route is the better fit for one owner, but it has a catch the research could not resolve: building it normally needs Xcode on a Mac, and you use only an iPhone. SwiftUI and Expo are rewrites that buy nothing you need today. Live odometer data is not available through any path I could confirm for a US 2022 330i, so plan on fast manual entry or a photo of the odometer. **Single next step:** this week, test four things on your real iPhone, all free: does `navigator.storage.persist()` return true in your Home Screen app, does a restored JSON backup round-trip cleanly, does a subscribed or imported .ics alarm actually ring, and can you reach a Mac (or accept cloud builds) for Phase 2.

## What this research can and cannot support

The research ran without page fetches. Network blocks stopped every attempt to open primary pages (webkit.org, cloudflare.com docs, resend.com, smartcar.com, bmwgroup.com, high-mobility.com and others), so every claim here comes from search-result snippets. Apple's web push page was the only official page read in full. Several prices and limits conflict across sources and are flagged inline: OneSignal free-plan caps, Smartcar vehicle limits and price, Dexie Cloud currency (EUR vs USD), Expo Production plan ($99 vs $199), Turso and Appwrite limits, Supabase restore window (1 year vs 90 days), and whether Postmark's free tier is per month or per day. Labels used below: **[Official]** means a vendor or Apple page seen in a snippet, **[Community]** means forums and bug trackers, **[Inference]** and **[Opinion]** mean my judgment. Hour estimates are opinion throughout.

Pages to verify before spending money:

| Verify | Why |
|---|---|
| [Apple Developer Program enrollment](https://developer.apple.com/programs/enroll/) | $99/year, individual eligibility |
| [App Store Connect: invite external testers](https://www.developer.apple.com/help/app-store-connect/test-a-beta-version/invite-external-testers) | Whether internal-only builds skip review, Beta App Review wait |
| [Cloudflare Workers pricing](https://developers.cloudflare.com/workers/platform/pricing/) and [D1 pricing](https://developers.cloudflare.com/d1/platform/pricing/) | Free limits, D1 daily write cap (not found) |
| [Smartcar pricing](https://smartcar.com/pricing) and its compatible-vehicles page | Free tier size, US BMW support after Sept 2025 |
| [BMW Group CarData](https://www.bmwgroup.com/en/innovation/connected-car/cardata.html) | Supported-markets list (not visible in snippets) |
| [Dexie Cloud pricing](https://dexie.org/cloud/pricing) | Currency and photo handling, only if you choose sync later |
| [Expo pricing](https://expo.dev/pricing.md) | Free build quota, only if you consider a cloud build path |
| [WebKit blog, Web Push for Web Apps](https://webkit.org/blog/13878/web-push-for-web-apps-on-ios-and-ipados) | Current push revocation rules on iOS |
| [App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/) | 4.2 (minimum functionality) and 4.8 (login) live wording |

## Architecture: four paths compared

Apple documents web push for Home Screen web apps from iOS 16.4 with no paid developer account, but a server must send each push, and pushes must always show a visible notification ([Apple](https://developer.apple.com/documentation/usernotifications/sending-web-push-notifications-in-web-apps-and-browsers.md)). Widgets, Live Activities and Siri actions are native-only APIs ([Apple](https://developer.apple.com/documentation/appintents/widgets-live-activities-and-controls.md)). The Apple Developer Program is **$99/year** ([Apple](https://developer.apple.com/programs/enroll/)); free-account installs expire after 7 days and cannot use push ([Apple forums](https://developer.apple.com/forums/thread/84760)).

| Path | What it unlocks | Cost | Effort, solo with AI tools [Opinion] | What happens to current code | Main risk |
|---|---|---|---|---|---|
| A. PWA plus small serverless backend | Remote web push, backup upload, optional email, hosted calendar feed | $0 on Cloudflare free (100,000 requests/day, 5 cron triggers) ([Cloudflare](https://developers.cloudflare.com/workers/platform/pricing/)); no Apple fee | 8 to 15 hours | Kept as is, add a Worker and a subscription store | iOS push is best-effort: silent subscription loss and sticky permission denial are reported ([WebKit bug 273063](https://bugs.webkit.org/show_bug.cgi?id=273063)); you must run a server |
| B. Capacitor wrapper | Native local notifications with no server, native SQLite, camera, TestFlight, optional Apple widget later (needs Swift) | $99/year | 15 to 30 hours, plus Xcode and signing friction | Web code reused; storage layer likely mirrored to SQLite | Needs a Mac or cloud build service (unverified); 4.2 rejection risk if released publicly ([Apple forums](https://developer.apple.com/forums/thread/812889)); WKWebView IndexedDB loss reports ([WebKit bug 277615](https://bugs.webkit.org/show_bug.cgi?id=277615)) |
| C. SwiftUI native with SwiftData and CloudKit | Widgets, Live Activities, Siri, iCloud sync with no accounts (private database counts against the user's iCloud quota, not yours) | $99/year | 80 to 150 hours | Full rewrite in Swift; JSON backup imports | Rewrite cost; CloudKit sync stalls reported ([Apple forums](https://developer.apple.com/forums/thread/731334)) |
| D. Expo / React Native | Same native features via JavaScript; EAS cloud builds (Free plan about 30 builds/month, sources conflict) ([Expo](https://expo.dev/pricing.md)) | $99/year, $0 EAS Free | 60 to 120 hours | Rewrite from vanilla JS to React/TypeScript | Adds a framework with no iPhone-only benefit |

[Inference] Path D offers one genuine advantage for you: its cloud builds avoid owning a Mac. That is not enough to justify a rewrite. Staging A before B is possible because both keep the code, so Phase 2 below is a choice, not a commitment. Migration cost ranking, lowest to highest: A, B, C, D [Opinion].

## Reminders: ranked by how much server they need

The recommended one-user option today is a **belt-and-braces pair**: Calendar alarms for date-based items now (no server), then native local notifications once you have a build, which fire offline with no network ([Capacitor](https://capacitorjs.com/docs/apis/local-notifications)). iOS keeps at most **64 pending local notifications per app** ([Apple forums](https://developer.apple.com/forums/thread/811171)); a car with 10 to 30 reminders fits, and rescheduling on every app open is the standard workaround ([Apple forums](https://developer.apple.com/forums/thread/106829)).

| Tier | Option | Verdict for one user now |
|---|---|---|
| No server | Native local notifications (Capacitor or SwiftUI) | Most reliable; needs $99/year and a build. **Recommended target.** |
| No server | Static .ics with alarms, or imported events (what you have) | Free. Whether alarms in a subscribed feed ring on iOS was not confirmed, and iPhone refresh of subscribed calendars is undocumented and conflicting across sources ([Apple Community](https://discussions-kr-prz.apple.com/thread/255785423)). Test an imported file with alarms before trusting it. Weak for mileage-based items that change often. |
| No server | Shortcuts personal automation | Can run on a schedule on device ([Apple](https://support.apple.com/guide/shortcuts/apdfbdbd7123/)); poor for per-item reminders. Useful only as a "update odometer" nudge. |
| Tiny serverless | Web push from Cloudflare Worker with cron | $0, no Apple fee, but you run a server. Cron runs in UTC only ([Activepieces](https://www.activepieces.com/blog/cloudflare-workers-automation-free-vs-paid-limits.md)), so compute local times in code. Declarative Web Push (iOS 18.4 and later) removes the service worker requirement ([WebKit](https://webkit.org/?p=16535)), but no 2026 reliability report was found. |
| Tiny serverless | Email from the same Worker | Resend free is 100/day ([Resend](https://resend.com/pricing.md)); Postmark free is 100/month ([Postmark](https://postmarkapp.com/pricing.txt)). Good backup channel because Mail pushes on iPhone. |
| Full backend | FCM, OneSignal, Supabase | Not needed for one user. Free tiers cover 10 to 100 users except where sources conflict (OneSignal). |
| Avoid | SMS | About $0.0083 per segment plus carrier fees and registration ([Twilio](https://www.twilio.com/en-us/sms/pricing/us)). |

Design advice (all [Opinion], no source found for mileage-estimate patterns): store the rule, not a date (every N miles or months, whichever first, plus last-done odometer and date). Recompute the estimated due date from a rolling 60 to 90 day average every time you enter an odometer reading. Replace alerts by stable ID such as `reminderId:stage` so nothing duplicates. Show due dates as ranges, and send a "your mileage is stale" nudge, because every estimate is only as good as the last odometer entry.

## Data durability and sync: what is verified and what is not

**Verified (official or well-sourced).** WebKit's 2020 policy deletes script-writable storage after 7 days of Safari use without interaction, and Home Screen apps are treated separately with their own counter ([WebKit bug 209501](https://auto-bugs.webkit.org/show_bug.cgi?id=209501)). The Safari 17 storage policy gives Home Screen apps the same quota as the browser (up to 60% of disk) and exempts origins in persistent mode from eviction ([WebKit](https://webkit.org/?p=14403)). Home Screen apps keep storage separate from Safari tabs ([WebKit bug 181849](https://bugs.webkit.org/show_bug.cgi?id=181849)), so data entered in Safari will not appear in the installed app.

**Not verified.** No source I could read states that IndexedDB in a Home Screen app is never evicted. `persist()` was reported always returning false on one Safari 17 build ([WebKit bug 271401](https://bugs.webkit.org/show_bug.cgi?id=271401)), status unknown. Whether iPhone backups include website data, and OPFS eviction rules, were not found. I found no widespread 2025 to 2026 reports of installed PWAs losing data, but that is absence of evidence. Deleting the Home Screen icon removing data and the push subscription comes from a secondary guide only ([MagicBell](https://www.magicbell.com/blog/pwa-ios-limitations-safari-support-complete-guide)).

**Recommendation for one user (opinion).** Treat IndexedDB as a cache and the JSON backup as the system of record. Call `persist()` on every launch, show a "last backup" banner that turns red after 30 days, include receipt photos in the export (compressed to about 1600 px JPEG, my estimate of 200 to 400 KB each), and on restore merge by ID and updated-at rather than replacing. Test a full restore on a spare browser. The competitor research shows data loss on phone change is the top complaint across Simply Auto and Fuelly users ([Bob Is The Oil Guy](https://www.bobistheoilguy.com/forums/threads/replacement-for-simply-auto-mileage-logging-app.353003/)), so durability is also the best trust feature.

**Sync, later.** Accounts-free multi-device sync on iPhone realistically means native SwiftData with CloudKit ([Apple](https://developer.apple.com/documentation/swiftdata/syncing-model-data-across-a-persons-devices.md)), which is a rewrite; Capacitor plugins for CloudKit were thin and the key-value store is capped at 1 MB ([Apple](https://developer.apple.com/documentation/cloudkit.md)). If a beta needs accounts, the lowest-effort options are Dexie Cloud (free for 3 production users, 100 MB; paid seats about 3 per 25 users, currency conflicting) ([Dexie](https://dexie.org/cloud/pricing)) or Supabase Free (500 MB database, 1 GB files, pauses after about a week of inactivity) ([Supabase](https://supabase.com/pricing)). Cloudflare R2 gives 10 GB free photo storage with no egress fees ([Cloudflare](https://developers.cloudflare.com/r2/pricing)). Avoid Google or Facebook login, which triggers Sign in with Apple requirements ([Apple](https://developer.apple.com/news/?id=09122019b)); a privacy policy URL is needed for external TestFlight ([MacRumors](https://www.macrumors.com/2018/08/31/all-app-store-apps-to-require-privacy-policy/)). [Inference] Do not put the VIN in file names, logs or analytics.

## Live vehicle data: verdict for a US 2022 330i

**Verdict: no confirmed automatic path. Plan as if it does not exist.** The unofficial ConnectedDrive route that Home Assistant and bimmer_connected used was blocked by BMW on 29 September 2025 ([Home Assistant alert](https://alerts.home-assistant.io/alerts/bmw_connected_drive/)), and I found no 2026 revival. BMW's official CarData customer API (REST plus MQTT) is described for EEA companies and tied to the EU Data Act ([BMW Group](https://www.bmwgroup.com/en/innovation/connected-car/cardata.html)); BMW's US release describes a downloadable data report in the ConnectedDrive portal, not an API, and "without any direct access by third-party services" ([BMW USA](https://www.press.bmwgroup.com/usa/article/detail/T0310166EN_US/bmw-cardata-secure-and-private-control-of-vehicle-data-for-customers)). Community users say US owners may wait "if ever" ([Home Assistant forum](https://community.home-assistant.io/t/current-state-of-bmw-integration/959347)).

**Unverified, and said plainly:** BMW's official supported-market list was not visible; whether a US VIN can get a CarData client ID is unknown; a community claim that you can register "from a supported region" is unconfirmed for the US and may breach terms. Smartcar lists BMW with ConnectedDrive login and an odometer signal ([Smartcar](https://smartcar.com/de/brand/bmw)), but its EU route is charging-only and US status after the September 2025 block is unknown; its pricing conflicts across sources. High Mobility lists European markets only in the snippet. Enode's US BMW entries appear to be EVs and plug-in hybrids, and DIMO showed no BMW US evidence.

**OBD and OCR.** Safari has no Web Bluetooth (my understanding, unverified here), so a dongle needs a native app, and BMW odometer reads are unconfirmed in OBDLink. A JB4 uses the OBD port per a G20 owner ([Bimmerpost](https://g20.bimmerpost.com/forums/showthread.php?p=31446148)), so a second device is a conflict risk. Camera OCR is the one sure route: Apple's VisionKit and Vision frameworks read text on device ([Apple](https://developer.apple.com/documentation/visionkit/datascannerviewcontroller.md)), but they are native APIs, so this needs the Capacitor path. Cheap tests, in order: look for a CarData or API menu in your US ConnectedDrive portal, try Smartcar's free plan with your My BMW login, then fall back to a photo of the cluster.

## Features ranked by value against effort

| Rank | Feature | Effort | Why |
|---|---|---|---|
| 1 | Reliable backup, restore and export (JSON plus photos), last-backup banner | S | Top competitor complaint is data loss |
| 2 | Per-item schedule showing BMW booklet interval vs your setting, with source and "why" (already built; add a confidence label such as booklet, observed, tuner advice) | S | The real differentiator; no competitor found models BMW service items ([search finding](https://www.acg.aaa.com/connect/blogs/4c/auto/best-car-maintenance-apps), absence only) |
| 3 | Odometer-aware reminders with date fallback and stale-mileage nudge | M | Reminders fail when mileage is stale |
| 4 | "Quick log" flow: last odometer prefilled, recent shops, minimal typing | S | Typing friction is the cause of abandoned logs |
| 5 | Receipt photo attach (no OCR), stored as blobs | S | Proof for resale; OCR is table stakes but not a differentiator |
| 6 | Resale-ready PDF history | M | CARFAX Car Care reportedly lacks export ([unitq](https://unitq.com/unitq-scorecards/carfax)) |
| 7 | Mod and tune log (tune version, dates, revert-to-stock notes before dealer visits, coding backups) | S | Specific to your car; My BMW notes remote software upgrades can erase special coding ([BMW press](https://www.press.bmwgroup.com/global/article/detail/T0407638EN/new-software-for-millions-of-bmw-vehicles-with-the-latest-software-upgrade)). Log facts only, no legal claims |
| 8 | Registration, insurance and inspection reminders; document photos | S | Easy date-based wins |
| 9 | Warranty and Ultimate Care countdown | S to M | Dealer guides cite 3 years/36,000 miles for a 2026 model; your terms must come from your own booklet |
| 10 | On-device odometer or receipt OCR; widget; Siri/Shortcuts "what is due" | M | Native only; worth it after Phase 2 |

**Do not build** (opinion): live OBD dashboards (BimmerLink exists, and hardware conflicts with the tune), GPS trip or business mileage logging, fleet tools, community leaderboards, generic AI chat without sources, resale value estimates without a data source, SMS reminders, ads or subscriptions, and scraping My BMW (blocked and likely against terms). Keep the existing NHTSA recall check but note recalls may be queried by make, model and year rather than VIN ([Apify listing](https://apify.com/automation-lab/nhtsa-vin-decoder), third-party).

## Phased roadmap

| Phase | What you get | Dollars | Hours [Opinion] | Decision point |
|---|---|---|---|---|
| 0. Harden the PWA | `persist()` on launch, backup banner, photo-inclusive export, tested restore, calendar-alarm test, Quick log | $0 | 6 to 12 | Do alarms ring on your phone? Does `persist()` return true? |
| 1. Fill the feature gaps | Odometer-aware due dates, stale-mileage nudge, tune/mod log, documents and renewal reminders, PDF export | $0 | 12 to 25 | Are the reminders good enough without push? If yes, you may stop here |
| 2. Real reminders (choose one) | Option A: Cloudflare Worker push plus email backup. Option B: Capacitor shell with local notifications, native SQLite mirror, TestFlight on your phone | A: $0 to $5/month; B: $99/year | A: 8 to 15; B: 15 to 30 | A or B depends on whether you will allow a small server and whether you have a Mac or accept cloud builds |
| 3. Beta for other G20 owners (only if wanted) | Accounts, sync, privacy policy, external TestFlight (up to 10,000 testers, first build needs Beta App Review) ([Apple](https://www.developer.apple.com/help/app-store-connect/test-a-beta-version/invite-external-testers)) | $99/year plus $0 to $35/month for Supabase or Dexie | 40 to 100 | Native-feel risk under guideline 4.2; consider native rewrite only if many users stay |

TestFlight builds expire after 90 days ([Apple](https://www.developer.apple.com/help/app-store-connect/test-a-beta-version/add-internal-testers)), which means you re-upload roughly quarterly. Cost totals above are mostly my estimates built on the cited free tiers.

## What only you can decide or do

1. Whether you will own or can borrow a Mac, or accept a cloud build service (an Apple Developer account plus Xcode signing are the main friction for Paths B to D).
2. Whether to pay the $99/year Apple Developer fee (individual, legal name shown as seller).
3. Whether a small server (Cloudflare Worker) is acceptable now, given you said not yet. The report's default is no.
4. Testing web push on your own iPhone if you pick Option A: the Home Screen install, the tap-gated permission prompt, and a day of Focus mode.
5. Logging into the US ConnectedDrive portal to see whether a CarData or API menu exists, and trying Smartcar's free plan.
6. Checking your Ultimate Care and warranty terms from your own paperwork.
7. Whether you want a beta at all, and what you would say to other owners about tuned cars and warranty claims.

## Conclusion

The research shows the biggest risk to this app is not missing technology but fragile storage and unproven reminders, and both are fixable without leaving the PWA. The single decision that actually reshapes the plan is not "which framework" but whether you have a Mac, because that determines whether the no-server native path (local notifications, OCR, widgets) is cheap or awkward. Live mileage is a dead end for now: design for fast manual entry and treat any automated feed as a bonus you test, not a dependency.
