# Architecture paths for turning a phone-only PWA into a real iPhone app (as of 2026-11-30)

Method note: built from WebSearch result text plus one successful page fetch (Apple web push doc). webkit.org was unreachable from the session (DNS failure), so WebKit blog posts were NOT read directly. Items marked [UNVERIFIED] came from secondary sources or conflicting snippets. Many search tool outputs were summaries; I cite the URLs they returned. Not covered at all (no sources found): Firebase pricing, Capacitor/Expo native-widget specifics beyond one plugin mention, receipt scanning (VisionKit/camera), BGTaskScheduler, Apple's exact 2026 TestFlight external review wait times.

## 1. What are iOS PWAs limited to in 2026 (storage, Web Push, background, badging)?

### Takeaway
Web Push and app badging work for Home Screen PWAs on iOS 16.4+ and need no paid Apple account, but the user must install to Home Screen and grant permission via a tap, and pushes must always display a visible notification. Storage eviction for Home Screen apps is NOT settled by official sources I could reach; treat IndexedDB as at-risk and keep a server or export backup.

### Cited Findings
- Apple documents web push for Home Screen web apps in iOS 16.4 or later, using the standard Push API, Notifications API, Badging API and Service Workers; "You don't need to join the Apple Developer Program to send web push notifications." — [Apple: Sending web push notifications](https://developer.apple.com/documentation/usernotifications/sending-web-push-notifications-in-web-apps-and-browsers.md)
- Permission must be requested from a user gesture (tap) and subscribe must be called inside that handler. — [Apple](https://developer.apple.com/documentation/usernotifications/sending-web-push-notifications-in-web-apps-and-browsers.md)
- Safari does not support invisible/silent push: you must show a notification immediately on receipt, otherwise Safari revokes the site's push permission. — [Apple](https://developer.apple.com/documentation/usernotifications/sending-web-push-notifications-in-web-apps-and-browsers.md)
- Server needs a VAPID key pair, encrypted payloads per RFC 8030, delivery via *.push.apple.com; payload limit 4 KB; TTL up to ~30 days of storage if device offline; offline storage of notifications is limited. — [Apple](https://developer.apple.com/documentation/usernotifications/sending-web-push-notifications-in-web-apps-and-browsers.md)
- Badging: `navigator.setAppBadge` / `clearAppBadge`; users control badge permission in Notifications settings (iOS 16.4+). — [Apple](https://developer.apple.com/documentation/usernotifications/sending-web-push-notifications-in-web-apps-and-browsers.md)
- Push is therefore remote-only: a server must send the push at the due time. The Notifications API in the PWA gives no scheduled local notification I found documented; I found no source for a "scheduled local notification" API in iOS PWAs (see Gaps).
- Storage: a 2020 WebKit post (quoted in search results) said the 7-day script-writable-storage cap applies to Safari use, and Home Screen web apps have their own days-of-use counter. — [search result summary of WebKit blog, via Apple Dev Forums thread](https://developer.apple.com/forums/thread/710157)
- WebKit engineer John Wilander (2022 bug comment): for Home Screen apps' main domain only JS-created cookies and CNAME-cloaked cookies should be capped at 7 days; server-set cookies and HTML storage (localStorage, IndexedDB) should not be deleted. Developers still reported cookie deletion, bug filed. — [WebKit Bug 237350](https://bugs.webkit.org/show_bug.cgi?id=237350)
- A developer on Apple's forum could not find Apple documentation stating definitively that Home Screen PWAs avoid the time limit. — [Apple Dev Forums](https://developer.apple.com/forums/thread/710157)
- MDN (via search snippet): a Home Screen app uses the same origin quota as the browser (about 60% of disk). — [MDN storage quotas](https://developer.mozilla.org/docs/Web/API/Storage_API/Storage_quotas_and_eviction_criteria)
- Secondary guide says removing the Home Screen icon deletes the web app's data and push subscription. — [MagicBell guide](https://www.magicbell.com/blog/pwa-ios-limitations-safari-support-complete-guide) (secondary source)
- Apple forum thread asks when iOS web push subscriptions expire (no authoritative answer in the snippets). — [Apple Dev Forums](https://developer.apple.com/forums/thread/727372)
- No source found indicating a PWA can build WidgetKit widgets, Live Activities, or App Intents/Siri actions; these are native extension / Swift APIs. — [Apple: Widgets, Live Activities and controls](https://developer.apple.com/documentation/appintents/widgets-live-activities-and-controls.md)

### Inferences
- Because IndexedDB for Home Screen apps is probably, but not provably, safe from the 7-day cap, the owner's real risk is deletion of the icon, low-disk eviction, or iOS bugs; an automatic cloud backup/export is the pragmatic mitigation.
- "Reminder at 8am" in a PWA realistically requires a server (cron + web push) rather than the phone scheduling it.

### Gaps
- Official, current (2026) Apple/WebKit statement on Home Screen storage eviction (webkit.org unreachable; a claim that iOS 17.4 changed the exemption was seen in one snippet and could not be verified, so excluded).
- Background sync / periodic background sync support on iOS: not found.
- Declarative Web Push / newer iOS 18-26 PWA changes: not found in results.

## 2. What does Apple require and charge (developer account, TestFlight, guideline 4.2)?

### Takeaway
$99/year (individual) gets TestFlight, push entitlements, App Store. TestFlight allows 100 internal testers and up to 10,000 external testers; the first build for external testing goes through Beta App Review. A thin web wrapper is a real 4.2 rejection risk, though for personal/TestFlight use it matters far less than for public App Store release.

### Cited Findings
- Apple Developer Program: 99 USD per membership year, local currency shown at enrollment; individuals need an Apple Account with 2FA and legal age of majority; seller name is the individual's legal name. — [Apple enrollment](https://developer.apple.com/programs/enroll/); [Apple help](https://developer.apple.com/help/account/membership/program-enrollment/)
- Enterprise program is 299 USD (not relevant). — [Apple help](https://developer.apple.com/help/account/membership/program-enrollment/)
- External TestFlight: up to 10,000 testers per app; first build of a version goes to App Review (Beta App Review); beta app description and review info required; up to six builds per 24h submitted for TestFlight review. — [App Store Connect Help: invite external testers](https://www.developer.apple.com/help/app-store-connect/test-a-beta-version/invite-external-testers); [TestFlight overview](https://www.developer.apple.com/help/app-store-connect/test-a-beta-version/testflight-overview)
- Internal testing: up to 100 App Store Connect users (roles like Admin, Developer, App Manager). Builds expire 90 days after upload. — [Add internal testers](https://www.developer.apple.com/help/app-store-connect/test-a-beta-version/add-internal-testers); [TestFlight overview](https://developer.apple.com/help/app-store-connect/test-a-beta-version/overview-of-testflight/)
- Forum reports (anecdotal, unresolved) of TestFlight builds expiring early or false "must renew membership" / BETA_CONTRACT_MISSING errors. — [Apple Dev Forums 841920](https://developer.apple.com/forums/thread/841920); [843191](https://developer.apple.com/forums/thread/843191); [848523](https://developer.apple.com/forums/thread/848523)
- Free Apple ID ("Personal Team"): provisioning profiles last 7 days, requiring re-install; Push Notifications, iCloud etc. cannot be provisioned. — [Apple forums](https://developer.apple.com/forums/thread/84760); [Xamarin free provisioning doc](https://learn.microsoft.com/th-th/previous-versions/xamarin/ios/get-started/installation/device-provisioning/free-provisioning) (secondary)
- Guideline 4.2: app should include features, content and UI beyond a repackaged website; 4.2.2 says apps shouldn't primarily be "web clippings ... or a collection of links." — [App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/)
- Forum reports of Capacitor apps rejected under 4.2 as "not sufficiently different from a mobile browsing experience"; one with custom Core Location plugin still rejected; push notifications alone did not persuade the reviewer in one PWA case. Anecdotal. — [Apple Dev Forums 812889](https://developer.apple.com/forums/thread/812889); [806726](https://developer.apple.com/forums/thread/806726); [829592](https://developer.apple.com/forums/thread/829592)
- Commentary: reviewers effectively ask whether the app offers something not available in Safari. — [MobiLoud](https://www.mobiloud.com/blog/app-store-review-guidelines-webview-wrapper) (opinion)
- 5.1.1(v): if app supports account creation it must offer in-app account deletion; apps without significant account features should work without login. — [Apple News](https://developer.apple.com/news/?id=mdkbobfo); [Guidelines](https://developer.apple.com/app-store/review/guidelines/)

### Inferences
- A single-owner TestFlight build (internal testing, you are the account holder) is not App Review gated in the same way as public release; internal builds in TestFlight did not require review in what I saw only implicitly (the sources discuss review for external groups). Verify.
- Later beta users: external TestFlight link up to 10k, needing first-build Beta App Review, so 4.2 scrutiny would apply at that point.

### Gaps
- Whether internal-only TestFlight builds skip review entirely (implied by sources, not stated in snippets I read).
- Current Beta App Review turnaround time.
- Small Business Program/other fees: not relevant, not searched.

## 3. Path-by-path: what each unlocks, costs, risks

### Takeaway
(A) PWA + serverless gives real remote push cheaply with no Apple fee but stays inside iOS PWA limits. (B) Capacitor adds native local/push notifications, native SQLite and plugin-based extras while reusing the web code, at $99/yr and with 4.2 risk if shipped publicly. (C) SwiftUI/SwiftData is the only path with first-class widgets, Live Activities, App Intents, iCloud, but is a full rewrite. (D) Expo/React Native is also a rewrite (from vanilla JS) with weaker fit than B or C.

### Cited Findings
**A. PWA + small serverless backend**
- Cloudflare Workers Free: 100,000 requests/day, 10 ms CPU per request, 50 subrequests; Cron Triggers limit 5 per account on free (10 ms CPU cap ambiguous in snippet). D1 free: 5 GB total, 500 MB/db, 5 million rows read/day (daily write figure not found). — [Workers pricing](https://developers.cloudflare.com/workers/platform/pricing/); [limits](https://developers.cloudflare.com/workers/platform/limits); [D1 pricing](https://developers.cloudflare.com/d1/platform/pricing/)
- Supabase Free: 500 MB DB per project, 2 active projects; free projects pause after about a week of low activity (restore window conflicts: 1 year vs 90 days between doc versions). — [Supabase pricing](https://supabase.com/docs/pricing); [pausing](https://supabase.com/docs/guides/platform/free-plan-pausing)
- Unlocks: remote push reminders, backup/sync, badging. No Apple fee ("You don't need to join the Apple Developer Program to send web push") — [Apple](https://developer.apple.com/documentation/usernotifications/sending-web-push-notifications-in-web-apps-and-browsers.md)
- Does not unlock widgets/Live Activities/Siri (native-only, see Q1 finding).

**B. Capacitor wrap**
- Capacitor has official Local Notifications (device-scheduled, no server) and Push Notifications plugins; iOS push needs the Push Notifications capability enabled in the Xcode project; silent push event does not fire if the app is killed. — [Local notifications](https://capacitorjs.com/docs/apis/local-notifications); [Push notifications](https://capacitorjs.com/docs/next/apis/push-notifications)
- iOS caps pending local notification requests at 64 per app (Apple engineer on forums; workaround: reschedule nearest events when app opens). — [Apple Dev Forums 811171](https://developer.apple.com/forums/thread/811171); [765490](https://developer.apple.com/forums/thread/765490)
- Storage: reports of WKWebView IndexedDB connection loss/data loss in Capacitor apps (iOS 17.6 bug) and recommendations to use native SQLite plugins (capawesome, capacitor-community/sqlite; community-maintained). — [WebKit Bug 277615](https://bugs.webkit.org/show_bug.cgi?id=277615); [capawesome SQLite](https://capawesome.io/docs/sdks/capacitor/sqlite/); [Ionic forum](https://forum.ionicframework.com/t/what-database-solution-to-choose-for-offline-data-storage-complex-data/238856) (anecdotal)
- App Intents via Capacitor plugin exists (@capgo/capacitor-app-intents); widgets still require a native Swift widget extension in Xcode. — [Capgo docs](https://capgo.app/docs/plugins/siri-shortcuts-widgets-and-intents/); [Apple](https://developer.apple.com/documentation/appintents/widgets-live-activities-and-controls.md)
- Needs paid $99 account for push capability and TestFlight; free account gives 7-day installs without push. — see Q2 citations.

**C. Native SwiftUI + SwiftData/CloudKit**
- SwiftData syncs via CloudKit private database only; shared/public database not supported by SwiftData (use NSPersistentCloudKitContainer); CloudKit schema constraints (e.g., no unique constraints, optional relationships). Forum reports of sync stalls and failures when iCloud storage full. — [Apple: syncing model data](https://developer.apple.com/documentation/swiftdata/syncing-model-data-across-a-persons-devices.md); [forum 731334](https://developer.apple.com/forums/thread/731334); [756285](https://developer.apple.com/forums/thread/756285); [769329](https://developer.apple.com/forums/thread/769329); [813340](https://developer.apple.com/forums/thread/813340)
- Widgets, Live Activities, controls via WidgetKit; Siri/Shortcuts via App Intents (Swift). — [Apple](https://developer.apple.com/documentation/appintents/widgets-live-activities-and-controls.md); [WidgetKit](https://developer.apple.com/documentation/widgetkit.md)
- Local notifications: same 64 pending cap applies. — [forum 811171](https://developer.apple.com/forums/thread/811171)

**D. React Native / Expo**
- EAS Free plan: $0, about 30 builds/month (reports say up to 15 iOS), low priority queue, includes EAS Submit; Starter $19/mo; Production price conflicts ($99 vs $199) between snippets. — [Expo pricing](https://expo.dev/pricing.md); [Expo plans docs](https://docs.expo.dev/billing/plans/); [Expo free plan changelog](https://expo.dev/changelog/2023-08-01-eas-free-plan-limits.md)
- Expo still needs the Apple Developer account for TestFlight/App Store. — [Expo blog](https://expo.dev/blog/apple-developer-program-explained-free-vs-paid.md)

### Inferences
- Migration cost (my judgment, not sourced): A = lowest (keep code, add a push endpoint and subscription store); B = low-moderate (add Capacitor project, swap IndexedDB or add a mirror to SQLite, notification scheduling); C and D = rewrite of UI and data layer (C: Swift; D: React/TypeScript from vanilla JS).
- Recommended staging: A first for push without cost; B when widgets/camera/true local reminders or reliable storage are required; C only if the app becomes long-term product; D adds little unless cross-platform (not required: iPhone only).
- Solo owner using Claude Code: Xcode, signing, provisioning and widget extensions are the friction points for B and C; no source on AI-tooling effort, so effort estimates are opinion.

### Gaps
- Capacitor/Expo official pricing for Capacitor itself (open source; not verified in results), Ionic services.
- Camera/receipt scanning APIs (VisionKit/Capacitor camera) and BGTaskScheduler/background limits: no sources found.
- Firebase (FCM/Firestore) pricing: not searched.
- Live Activities specifics (push-to-update, limits) and AlarmKit: only a forum link seen ([AlarmKit thread](https://developer.apple.com/forums/thread/787520)), content not read.
- CloudKit free quota details: not found.
