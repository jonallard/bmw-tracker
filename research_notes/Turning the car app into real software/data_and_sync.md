# Data storage, sync, backup and privacy for a personal car-maintenance app (as of 2026-11-30)

Method note: only WebSearch result text was available (webkit.org fetch failed: host not allowed in session). Many pages were seen only as search snippets. Items marked [UNVERIFIED] were not confirmed on a primary page. Official vs opinion is flagged per bullet.

## 1. How reliable is IndexedDB/OPFS on iOS for installed web apps, and how much data-loss risk remains?

### Takeaway
Installed (Home Screen) web apps are largely shielded from Safari's 7-day inactivity wipe and get large quotas, but I found no Apple guarantee that data is never evicted, and persist() has been reported unreliable. Browser storage should be treated as a cache, not the system of record; the real remaining risks are user/OS actions (deleting the app, storage pressure, device restore without backup) and bugs.

### Cited Findings
- [Official] WebKit's 2020 policy deletes all script-writable storage (IndexedDB, LocalStorage, SessionStorage, service worker registrations, media keys) after 7 days of Safari use without user interaction on the site — summarized in search results of [WebKit Bugzilla 209501](https://auto-bugs.webkit.org/show_bug.cgi?id=209501) and [Ionic write-up](https://ionic.io/blog/is-apple-trying-to-kill-pwas).
- [Official, per WebKit clarification as relayed by secondary source] Home Screen apps are not part of Safari and have their own day-of-use counter that resets on actual use — [OSNews quoting WebKit update](https://www.osnews.com/story/131566/apple-just-killed-offline-web-apps-while-purporting-to-protect-your-privacy/); a WebKit commenter says "Home screen web apps on iOS and iPadOS already have a carveout" — [WebKit Bug 209501](https://auto-bugs.webkit.org/show_bug.cgi?id=209501). Apple forum thread says home screen apps are not subject to the 7-day limit — [Apple Developer Forums](https://developer.apple.com/forums/thread/710157).
- [Official] WebKit "Updates to Storage Policy" (Safari 17 / iOS 17): origin quota for a browser app is up to 60% of total disk; a Home Screen Web App gets the same origin and overall quota; origins with persistent storage mode are exempt from eviction; persist() is granted via heuristics such as whether the site is a Home Screen Web App; Storage API available from Safari 17 / iOS 17 — [WebKit](https://webkit.org/?p=14403) (via search snippet), [MDN](https://developer.mozilla.org/docs/Web/API/Storage_API/Storage_quotas_and_eviction_criteria). MDN notes the quota is computed from total disk size to avoid fingerprinting, so an origin may not actually reach it.
- Home Screen apps have separate storage from Safari tabs (by design, WebKit's Brent Fulgham, 2022) — [WebKit Bug 181849](https://bugs.webkit.org/show_bug.cgi?id=181849). Practical consequence: data entered in Safari is not visible in the installed app.
- [Bug report, status unknown] In March 2024 a reporter said navigator.storage.persist() always returned false on Safari 17 (macOS 14) — [WebKit Bug 271401](https://bugs.webkit.org/show_bug.cgi?id=271401). An Apple forum commenter says persistence must be requested every time the app opens — [Apple Developer Forums](https://developer.apple.com/forums/thread/710157) (single comment, unverified).
- A 2024 WebKit comment states ITP policy applies to all script-writable storage types when ITP is enabled and that the policy will conform to the Storage Standard — [WebKit Bug 237350 thread](https://lists.webkit.org/pipermail/webkit-unassigned/2022-March/1025616.html) [snippet only; date of comment as reported by search tool].
- I found no 2025–2026 widespread report of installed PWAs losing IndexedDB; I did find developer complaints of IndexedDB errors in WebKit apps (Dexie users, iOS 26 transaction bug in an installed PWA) — [Apple Developer Forums 769794](https://developer.apple.com/forums/thread/769794), [WebKit Bugzilla 315804](https://bugs.webkit.org/show_bug.cgi?id=315804). Details not confirmed.
- OPFS-specific iOS eviction rules: not found in results.

### Inferences
- The "installed to Home Screen + standalone display mode" case is the safest browser-only configuration, but safety rests on heuristics and WebKit comments, not a contract. Deleting the Home Screen icon, "Offload/Delete app", low-disk pressure, or a bug can still destroy data, and iCloud device backups may or may not include website data [UNVERIFIED — not researched successfully].
- Receipt photos as data URLs inflate IndexedDB size (base64 is ~33% larger than binary — general knowledge, not sourced here); storing Blobs instead is better.
- Treat the JSON backup as the only real safety net, and make it automatic/prompted.

### Gaps
- Primary WebKit page could not be fetched; whether iOS device backups include PWA IndexedDB is unverified; current (2026) persist() behaviour on iOS 18/26 unverified; OPFS eviction rules unverified.

## 2. Least-effort durability for ONE user, and durable/multi-device without accounts (iCloud, Capacitor, Files patterns)

### Takeaway
Least effort: keep the app as is, request persist(), add a prominent "export backup" reminder (share sheet to Files/iCloud Drive) with receipt photos included, and test restore. Real durable no-account multi-device on iPhone means going native (SwiftData + CloudKit private database), which costs the developer nothing but needs a native app and Apple developer account.

### Cited Findings
- [Official docs, via forum/WWDR statements] CloudKit private-database usage counts against the user's iCloud quota, not the developer's; pricing/quotas apply to the public database — [Apple Developer Forums 80756](https://developer.apple.com/forums/thread/80756), [Forums 665612](https://developer.apple.com/forums/thread/665612); a community comment says developers are never billed for a user's private database — [Forums 748867](https://developer.apple.com/forums/thread/748867) (community, not official).
- SwiftData converts models to Core Data objects and syncs via NSPersistentCloudKitContainer — [Apple Developer Forums 773582](https://developer.apple.com/forums/thread/773582) (search summary).
- CloudKit returns quotaExceeded errors when the user's iCloud is full; app must surface its own UI — same search summary [Apple Developer Forums](https://developer.apple.com/forums/thread/88666).
- Reports of surprising storage growth after enabling CloudKit and of CKShare shared-zone quota failures exist — [Forums 811823](https://developer.apple.com/forums/thread/811823), [Forums 851999](https://developer.apple.com/forums/thread/851999) (community reports, unverified).
- Capacitor: only thin community plugins found: key-value (NSUbiquitousKeyValueStore) plugins such as [@serebano/capacitor-plugin-icloud-kv](https://www.pkgstats.com/pkg:@serebano/capacitor-plugin-icloud-kv) and [capacitor-cloudkit-api](https://github.com/LukasAndreano/capacitor-cloudkit-api) (the latter shown with ~0 weekly downloads per [Socket](https://socket.dev/npm/package/capacitor-cloudkit-api)). Apple KV store limit is 1 MB / 1024 keys — [Apple docs via search snippet](https://developer.apple.com/documentation/cloudkit.md). No Capacitor plugin found covering full CloudKit records; this is not suitable for receipt photos.
- A browser PWA cannot reach CloudKit/iCloud KV (inference stated in search output as general knowledge, not confirmed by a source).
- File System Access API / auto-write-to-Files for Safari PWAs: not researched successfully; no source found. Share-sheet export to Files is the known manual pattern (user's current JSON backup).

### Inferences
- Cheapest "never lose data" for one person: scheduled manual backup habit (monthly reminder in-app) to iCloud Drive, plus keeping the backup file under the user's Apple account. Add a "last backup date" warning banner.
- If the owner wants iCloud multi-device with no accounts, plan a native SwiftUI/SwiftData rewrite; Capacitor+KV is too small for photos. A hybrid: native shell with photos as CloudKit CKAssets (verify).

### Gaps
- No verified Apple pricing page; no sourced details for File System Access on iOS; CloudKit asset size limits not retrieved.

## 3. Backend options and cost at 1 / 10 / 100 users

### Takeaway
At 100 users with modest data, every serious option can run on a free tier except where free tiers pause or cap photos. Boring, cheap choices: Supabase (free works but pauses after inactivity; Pro $25/mo+) or Cloudflare D1 + R2 (~$0–5/mo, but you write more code). Firebase needs billing for some features; Appwrite and PocketBase have trade-offs.

### Cited Findings
- Supabase Free: 500 MB database/project, 1 GB file storage, two active free projects; free projects pause after about a week of inactivity (email warning first; dashboard visit prevents pause); paid projects never pause — [Supabase pricing](https://supabase.com/pricing), [KB](https://supabase.com/kb/faqs/platform/free-project-pausing), [billing docs](https://supabase.com/docs/guides/platform/billing-on-supabase). Pro: $25/mo, 8 GB disk, $10 compute credit (so ~ $25–35 for one project), spend cap on by default, 250 GB egress included — [Supabase billing](https://supabase.com/docs/guides/platform/billing-on-supabase). "100 GB storage included in Pro" appears only in third-party sources — [Schematic](https://schematichq.com/blog/supabase-pricing) [UNVERIFIED on official page].
- Firebase: Spark (free) and Blaze (pay-as-you-go). Cloud Storage free quota 5 GB (English page; a Japanese-locale page shows ~10 GB, conflicting) overage $0.10/GB; Firestore free 1 GiB stored, 50,000 reads and 20,000 writes per day; Cloud Functions need Blaze; a pricing change effective 1 September 2026 was noted on one localized page, product unspecified — [Firebase pricing](https://firebase.google.com/pricing/?hl=en), [pricing plans docs](https://firebase.google.com/docs/projects/billing/firebase-pricing-plans). Whether Cloud Storage still works on Spark in 2026 is [UNVERIFIED].
- Cloudflare R2: 10 GB-month free (Standard class), zero internet egress fees — [R2 pricing](https://developers.cloudflare.com/r2/pricing). D1: free-plan limits are daily read/write limits with queries erroring on exceed; exact numbers not retrieved; Workers free = 100k requests/day — [D1 pricing](https://developers.cloudflare.com/d1/platform/pricing/), [Workers pricing](https://workers.cloudflare.com/pricing/.md).
- Turso: aggregators list Free as 100 databases / 5 GB / 500M rows read / 10M rows written per month; Developer $4.99/mo with 9 GB; older pages said 500 DBs / 9 GB (conflict). The official pricing page now carries a banner that Turso is joining Supabase; limits not confirmed from the official page — [Turso pricing](https://turso.tech/pricing), [CostBench](https://costbench.com/software/database-as-service/turso/free-plan) (third-party).
- Appwrite: Pro $25/mo from 1 Sep 2025 (was $15); Free plan limited to 2 projects per org and projects are never paused; storage figures conflict between pages (2 GB free / 150 GB Pro on an old post; 40 GB on a current page of unclear tier) — [Appwrite pricing update](https://appwrite.io/blog/post/appwrite-pricing-update), [pricing](https://appwrite.io/pricing.md).
- PocketBase (self-hosted, single Go binary + SQLite): built-in scheduled backups with S3 storage option (since v0.16; restore was labelled experimental, UNIX only); the project's own third-party users note breaking changes are possible until v1.0; I did not confirm the current version or whether v1.0 shipped — [PocketBase release notes](https://github.com/pocketbase/pocketbase/releases), [changelog](https://github.com/pocketbase/pocketbase/blob/master/CHANGELOG.md). Self-hosting needs a VPS/volume plus off-box backup (e.g. Litestream to S3: [Railway template](https://railway.com/deploy/pocketbase-litestream-hooks)); hosting cost not researched.

### Inferences (my estimates, not sourced)
- 1 user: any free tier; 10 users: any free tier (a few hundred rows plus receipts, 1 GB photo budget if compressed ~200-500 KB each → ~2,000–5,000 photos across users); 100 users: photos dominate. At 100 users × ~100 photos × 300 KB ≈ 3 GB, which exceeds Supabase Free's 1 GB and Firebase's 5 GB only if heavier; R2's 10 GB free covers it. Rough totals: Supabase ≈ $25–35/mo for no-pause reliability; Cloudflare D1+R2 ≈ $0–5/mo; Firebase ≈ $0 on Blaze with small usage; PocketBase ≈ $5/mo VPS + backups.
- Boring choice for a non-engineer: Supabase (auth + Postgres + storage bundled, good AI-tool familiarity). Cheapest at scale: Cloudflare R2 for photos plus either D1 or Supabase for rows.

### Gaps
- D1 numeric free limits; Turso official numbers; Appwrite current storage; PocketBase v1 status and hosting prices; Firebase Sept 2026 change.

## 4. Local-first sync libraries: maturity and pricing

### Takeaway
For a solo non-engineer, Dexie Cloud is the smallest step (the app already uses IndexedDB), with a 3-user free tier then cheap seats; PowerSync is mature but needs a backend DB; Replicache is in maintenance; Zero is the successor but young. ElectricSQL, Jazz, Automerge were not verified.

### Cited Findings
- Dexie Cloud: free edition = 3 production users, unlimited devices, 100 MB storage, 10 simultaneous connections; paid production seats are sold in packs of 25 at "€3/mo" on one page and "$3/mo" on another (currency conflict), unlimited storage — [Dexie Cloud pricing](https://dexie.org/cloud/pricing), [purchase page](https://dexie.org/cloud/purchase/production). Package dexie-cloud-addon at 4.4.x — [jsDelivr](https://cdn.jsdelivr.net/npm/dexie-cloud-addon@4.4.11/README.md). Photo/blob handling limits not verified.
- PowerSync Cloud: Free $0 (projects deactivated after 1 week inactivity); Pro from $49/mo with 30 GB synced then $1/GB; free-plan connection limit conflicts (docs say 50 peak clients; third-party says 1,000); requires your own source DB (Postgres/MongoDB/MySQL) — [PowerSync pricing](https://powersync.com/pricing.md), [usage docs](https://docs.powersync.com/resources/usage-and-billing).
- Replicache: now in maintenance mode, open-sourced and free; Rocicorp focus moved to Zero — [replicache.dev](https://replicache.dev/). Zero is described as public alpha by a third-party guide, but an InfoQ June 2026 item is titled "zero version 1" — [InfoQ](https://infoq.com/news/2026/06/zero-version-1) (headline only; maturity details unverified); release notes show Zero 1.6 — [Zero docs](https://zero.rocicorp.dev/docs/release-notes/1.6).
- ElectricSQL described as read-path sync engine; PowerSync as broadest platform coverage — [comparison post](https://telemetry-landing.pages.dev/blog/electricsql-vs-powersync-vs-replicache/) (third-party opinion). 2026 status for Electric, Jazz, Automerge: not verified.

### Inferences
- Sync libraries add conceptual complexity; for a single-user-first car log with ~hundreds of rows, a simple "push JSON snapshot + last-write-wins per record" on Supabase/Cloudflare may be adequate. Dexie Cloud is the lowest-effort true sync path; beyond 3 users cost is tiny (~$3 per 25 users) if the pricing page is accurate.

### Gaps
- Jazz, Automerge, ElectricSQL pricing/maturity not researched; Dexie Cloud blob/photo story not confirmed.

## 5. Auth options and App Store rules around Sign in with Apple

### Takeaway
If the app uses a third-party/social login (Google, Facebook) for the primary account it must also offer an equivalent privacy-preserving option, and Sign in with Apple is Apple's explicit example. Email magic link/passkey-only or no accounts avoids the rule's trigger as described in Apple forum answers.

### Cited Findings
- [Official, via Apple news] Guideline introduced Sept 2019: apps using third-party/social login for the primary account must offer Sign in with Apple — [Apple news](https://developer.apple.com/news/?id=09122019b).
- Current guideline 4.8 (as quoted in forums) requires an "equivalent login service" limiting data collection to name and email, allowing private email, and no ad tracking without consent; Apple-affiliated forum answer says Sign in with Apple meets all requirements; developers report reviewers sometimes insist on Apple specifically — [Apple Developer Forums 762647](https://developer.apple.com/forums/thread/762647), [Forums 765145](https://developer.apple.com/forums/thread/765145). I did not retrieve the live guideline text; verify at App Review Guidelines.
- Whether email/password-only or magic-link-only apps are exempt: stated in forum quotes as not triggering 4.8 (only third-party/social logins do) [UNVERIFIED on the live guideline].
- Passkeys specifics (Supabase/Firebase support, Apple platform passkey requirements): not researched.

### Inferences
- Avoid Google/Facebook login: use Sign in with Apple only, or email magic link, to dodge 4.8 complexity.
- Apple also requires in-app account deletion for apps with account creation (general knowledge, Guideline 5.1.1(v)) [not sourced here].

### Gaps
- Passkey support in each backend; live guideline wording.

## 6. Receipt photo storage (costs, compression)

### Takeaway
Compress client-side to ~1600 px JPEG/WebP (~200–400 KB) and store as blobs/files, not data URLs; at that size 100 users fit within R2's 10 GB free tier.

### Cited Findings
- Storage free allowances: R2 10 GB-month, zero egress ([R2](https://developers.cloudflare.com/r2/pricing)); Firebase Storage 5 GB free then $0.10/GB ([Firebase](https://firebase.google.com/pricing/?hl=en)); Supabase 1 GB free ([Supabase](https://supabase.com/docs/guides/platform/billing-on-supabase)).
- Compression recommendations (resolution, quality, format) were not sourced; no search was run on them. The sizes above are my estimates.

### Inferences
- 3 MB iPhone photo → ~300 KB is roughly 10x savings; keeps JSON backup small and sync costs near zero. HEIC/WebP decode support on iOS Safari should be tested.

### Gaps
- No cited compression benchmarks; Dexie Cloud/PowerSync blob handling.

## 7. Privacy and security basics (VINs, receipts, mileage, policy needs)

### Takeaway
A VIN alone is not automatically personal data in the EU, but becomes personal when linked to an identifiable owner (e.g., an account with email) — so once accounts exist, treat VIN, mileage, and receipts as personal data. A privacy policy URL is needed for external TestFlight and App Store.

### Cited Findings
- CJEU C-319/22 (Scania): VIN is not per se personal data but can be for someone with means to identify the owner — [Bird & Bird](https://cm.twobirds.com/en/insights/2023/global/decoding-data-ecjs-verdict-on-vehicle-identification-numbers-as-personal-data), [Matheson](https://www.matheson.com/insights/cjeu-considers-whether-vehicle-identification-numbers-constitute-personal-data). Under CCPA, whether a VIN is personal information is fact-specific per California AG — [Fox Rothschild](https://dataprivacy.foxrothschild.com/2020/06/articles/california-consumer-privacy-act/ccpa-regulations-vin-i-vidi-vici/).
- App Store Connect requires a privacy policy URL for external TestFlight testing and App Store submissions (since Oct 2018); Guideline 5.1.1 requires the link in metadata and within the app — [MacRumors](https://www.macrumors.com/2018/08/31/all-app-store-apps-to-require-privacy-policy/), [iubenda](https://www.iubenda.com/blog/privacy-policy-url-ios-10/). Test Information fields include privacy URL, beta description, feedback email — [Apple Forums 709285](https://developer.apple.com/forums/thread/709285). Apple says testers' crash logs/usage data go to Apple and the developer, governed by the developer's policy — [TestFlight & Privacy](https://www.apple.com/legal/privacy/data/en/test-flight/).
- Encryption at rest: not researched via sources. Supabase/Firebase/Cloudflare encrypt at rest by default is general knowledge [UNVERIFIED here]. iOS file protection is the baseline for local data.

### Inferences
- Simple policy should say: what is collected (email, vehicle details/VIN, mileage, receipts), where stored (provider name/region), no selling/ads/tracking, retention, how to export/delete, contact email. Internal-only TestFlight (up to 100 team members) may skip the external-review policy, but plan one anyway [UNVERIFIED limit/exemption].
- Do not put VIN in file names or analytics; use row-level security (Supabase) so users only read their own rows; consider optional end-to-end encryption only if the owner wants zero-knowledge (adds recovery complexity).

### Gaps
- App Privacy "nutrition label" requirements for TestFlight-only; encryption at rest official statements; GDPR/CCPA obligations for a hobby operator.

## 8. Recommendation summary (opinion, built on above)
- One user, least effort: stay as installed Home Screen PWA, call persist(), include photos in JSON export, add periodic backup reminder; restore-test. (Cost $0.)
- Multi-device without accounts: only native SwiftData + CloudKit private DB (developer cost $0 beyond Apple Developer Program $99/yr [price not researched]); a rewrite.
- Beta users up to ~100 with least rewrite: Supabase (Auth with Sign in with Apple or magic link, Postgres with RLS, Storage for compressed photos) keeping IndexedDB as an offline cache and JSON backup as the escape hatch; upgrade to Pro ($25+) when pausing matters; alternative cheapest: Cloudflare R2 for photos. Dexie Cloud is the lightest true sync option if staying on IndexedDB (verify photo handling).
- Real failure modes: user deleting app/icon, low-disk eviction, Safari-vs-Home-Screen storage split, iOS bugs in IndexedDB transactions, restore overwriting newer data (merge by ID/updatedAt rather than replace), data-URL photos bloating storage/backup, free-tier pausing (Supabase, PowerSync), CloudKit quota/ schema surprises.
