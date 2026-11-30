# Real reminders for a personal car-maintenance app (iPhone, 1 user now, few users later)

Research date: 2026-11-30. Method note: WebFetch could not reach webkit.org, resend.com, developers.cloudflare.com (host not allowed in session), so every finding below comes from WebSearch result text only. Primary-source pages were not opened directly. Items are marked [official] (vendor/Apple/WebKit page surfaced in search), [community] (forums, bug trackers), or [third-party]. Anything unverified is labeled.

## 1. What is the cheapest and most reliable way to get real alerts for one user, and what changes at 10 or 100 users?

### Takeaway
Rank by server need. NO SERVER: native local notifications (Capacitor Local Notifications or SwiftUI UNUserNotificationCenter) plus an optional ICS file/feed; reliable because the OS fires them offline, but needs a native app build and a 64-pending cap. TINY SERVERLESS: Web Push from a Home Screen PWA via a Cloudflare Worker with Cron Trigger (free tier is ample), or a hosted .ics feed. FULL BACKEND: FCM/OneSignal/APNs plus email/SMS, only worth it for many users. For 1 user the cheapest is local notifications (needs a $99/yr Apple account for a lasting install, see below) or Web Push on Cloudflare free (no Apple fee). At 10 or 100 users, free tiers of Cloudflare, Supabase and OneSignal web push still cover it; costs only appear with SMS.

### Cited Findings
- Cloudflare Workers Free: 100,000 requests/day (resets midnight UTC), 10 ms CPU per request, 5 Cron Triggers on Free (250 paid); paid plans start at $5/month [official docs via search] — [Cloudflare Workers pricing](https://developers.cloudflare.com/workers/platform/pricing/), [limits](https://developers.cloudflare.com/workers/platform/limits)
- Cron Triggers run in UTC with no local time zone setting [third-party] — [Activepieces](https://www.activepieces.com/blog/cloudflare-workers-automation-free-vs-paid-limits.md)
- Firebase Cloud Messaging is listed as no-cost; Cloud Functions are not available on Spark (free) and need Blaze (pay-as-you-go; 2M invocations/month free then $0.40/million) [official pricing page via search] — [Firebase pricing](https://firebase.google.com/pricing.md.txt)
- OneSignal Free: mobile push and in-app capped at 1,000 MAU for new orgs from 2026; web push not MAU-capped but free users limited to messaging 10,000 web subscribers per send (older material, repeated in a 2026 comparison); paid add-on rates $0.004/extra web subscriber, $0.012/mobile MAU [third-party, conflicting dates; verify on pricing page] — [OneSignal blog](https://onesignal.com/blog/whats-changing-on-onesignals-free-plan/), [Pushwoosh summary](https://www.pushwoosh.com/blog/onesignal-free-plan-changes.md), [OneSignal billing FAQ](https://documentation.onesignal.com/docs/en/billing-faq)
- Supabase Free: 500,000 Edge Function invocations/month (2M on paid); Free projects pause after about 7 days of low activity, restorable for up to 90 days [official docs via search] — [Supabase billing](https://supabase.com/docs/guides/platform/billing-on-supabase), [project pausing](https://supabase.com/docs/guides/platform/free-project-pausing.md)
- Supabase staff reply (community, not official docs): pg_cron jobs inside the DB count as database activity for the pause check — [GitHub discussion](https://github.com/orgs/supabase/discussions/33121)
- Apple Developer Program is 99 USD per membership year; provisioning profiles expire 7 days after issue on a free account, so sideloaded builds must be rebuilt/reinstalled [official comparison page via search] — [Apple memberships](https://developer.apple.com/support/compare-memberships), [Program page](https://developer.apple.com/programs/whats-included/?product=WM)
- Free-account signing described as 7 days, 3 apps per device [third-party] — [Expo](https://expo.dev/blog/apple-developer-program-explained-free-vs-paid)

### Inferences
- For one user, Web Push on Cloudflare free (a few requests/day against a 100k/day cap, one cron) costs $0 and needs no Apple fee, but iOS web push has reliability quirks (section 2). Local notifications are the most reliable but a native build either costs $99/yr or must be re-signed weekly (inference from the 7-day profile rule).
- At 10 or 100 users, free limits are not binding for Cloudflare (100k req/day), Supabase (500k invocations/month) or OneSignal web push. A per-user daily cron check is a handful of invocations. Real cost would come from SMS or email volume only.
- A hybrid is the most robust: local notifications as primary on-device, plus a weekly email digest or ICS feed as backup.

### Gaps
- Did not verify current Cloudflare KV/D1 free limits (needed to store subscriptions); not surfaced.
- OneSignal current free-plan numbers conflict between sources; official pricing page snippet was incomplete.
- No source confirming whether Supabase scheduled functions via pg_cron + pg_net fit within free limits beyond the staff reply.

## 2. iOS Web Push for Home Screen web apps: requirements, permission flow, reliability, Declarative Web Push, and server pieces

### Takeaway
Web Push works only for web apps added to the Home Screen (iOS/iPadOS 16.4+), and the permission prompt must be triggered by a user tap. Declarative Web Push (iOS/iPadOS 18.4+) removes the need for a service worker to display notifications. Reliability reports from developers are mixed (silent subscription loss, silent delivery failures), so treat push as best-effort.

### Cited Findings
- Web Push for Home Screen web apps shipped in iOS/iPadOS 16.4; permission can only be requested in response to direct user interaction such as tapping a subscribe button; ordinary Safari tabs cannot request it; each web app needs notification permission like native apps; Badging API also added [official WebKit blog via search summary] — [WebKit: Web Push for Web Apps on iOS and iPadOS](https://webkit.org/blog/13878/web-push-for-web-apps-on-ios-and-ipados)
- Per OneSignal docs: on iOS 16.4 through 18 the Home Screen icon opens as a web app only if the manifest sets display standalone or fullscreen; changing the manifest `id` creates a separate web app with its own prompt and subscription; if the user taps Don't Allow, iOS does not show the prompt again for that web app [third-party vendor docs] — [OneSignal: web push for iOS](https://documentation.onesignal.com/docs/en/web-push-for-ios)
- iOS 26: every site added to the Home Screen opens as a web app by default (an "Open as Web App" toggle lets users opt out); push still belongs to Home Screen web apps, not Safari tabs [WebKit via search] — [WebKit: News from WWDC25](https://webkit.org/?p=16993), [iDownloadBlog](https://www.idownloadblog.com/?p=1042117), [heise](https://heise.de/-10749652)
- Declarative Web Push: lets a site request a push subscription and display notifications without an installed service worker; available on iOS/iPadOS 18.4 for Home Screen web apps; Safari 18.5 extended it to macOS [WebKit] — [Meet Declarative Web Push](https://webkit.org/?p=16535), [Safari 18.4 features](https://webkit.org/?p=16574), [Safari 18.5](https://webkit.org/?p=16923)
- Declarative payload: top-level `web_push` key must be the integer 8030 (a nod to RFC 8030); if missing or wrong, the browser falls back to classic Web Push handling; optional `mutable` boolean makes the browser also dispatch a push event to a service worker if one exists; `window.pushManager` exposed so subscribing needs no service worker [W3C spec/WebKit via search] — [W3C Push API](https://www.w3.org/TR/push-api/), [WWDC25 session 235](https://developer.apple.com/videos/play/wwdc2025/235)
- A dev.to article shows `"web_push": "8030"` as a string, which conflicts with the W3C/WebKit integer; prefer the spec — [dev.to](https://dev.to/arshtechpro/wwdc-2025-declarative-web-push-dn4)
- Classic iOS web push requires showing a user-visible notification for each push; WebKit docs (as quoted in a Discourse thread, described for macOS Ventura beta so may not apply to current iOS) say after three pushes where no notification is shown in time, the subscription is revoked and the user must re-grant permission [community] — [Discourse](https://meta.discourse.org/t/ios-notifications-can-lose-permission-to-push-if-the-user-is-currently-active/290225)
- WebKit bug 273063: iOS push subscriptions sometimes become invalid for a few users, and `pushsubscriptionchange` is not supported (bug status NEW at time of the report) [community bug tracker] — [WebKit Bugzilla](https://bugs.webkit.org/show_bug.cgi?id=273063)
- Re-subscribing requires a user gesture even if permission was granted [community] — [XenForo](https://xenforo.com/community/threads/lost-push-subscriptions-for-ios-pwa.215833/page-2)
- Enabling push right after install can fail silently because the service worker does not yet control the page [community] — [Discourse](https://meta.discourse.org/t/push-notification-subscription-in-ios-pwa-silently-failing-because-of-sw-not-controlling-the-app/402645)
- Forum reports of the push service returning HTTP 200 but no push event firing on iPad; one thread resolved by turning off Do Not Disturb [community] — [Apple forums 848080](https://developer.apple.com/forums/thread/848080), [Apple forums 728796](https://developer.apple.com/forums/thread/728796)
- Forum report that toggling notification permission off/on in Settings let subscription succeed (anecdotal) — [Apple forums 727372](https://developer.apple.com/forums/thread/727372)
- Server pieces (general Web Push standard, not separately sourced in these searches): VAPID key pair, per-device subscription (endpoint + keys) stored server-side, and a sender that POSTs encrypted payloads to the endpoint. See the W3C Push API above for the protocol; the specifics of VAPID were not confirmed from a fetched source. Unverified.
- Cheapest host: Cloudflare Worker + Cron Trigger (limits in section 1). Firebase scheduled functions need Blaze (section 1).

### Inferences
- For a personal app, a Cloudflare Worker with a daily cron that reads due reminders and sends Web Push is within free limits. Subscription storage needs KV/D1 or similar (limits not verified).
- Declarative push is attractive for reliability: no service worker means one less point of failure, and the guidance that a failed SW carries no penalty (WebKit) reduces subscription-revocation risk. Verify on-device on the user's iOS version.
- Because denial is sticky and re-subscribe needs a gesture, build an in-app "notifications status / re-enable" screen and a fallback channel (email or ICS).

### Gaps
- WebKit primary pages could not be fetched, so exact wording of requirements and the current subscription-revocation rules for iOS (as opposed to macOS beta) are unverified.
- No 2026 developer write-up confirming real-world delivery reliability of Declarative Web Push on iOS 18.4-26; only a forum thread where an early adopter asked whether anyone had succeeded ([Apple forums 776836](https://developer.apple.com/forums/thread/776836)) with no confirmed answer seen.
- Focus modes / notification summary behavior for web push not found.

## 3. Native local notifications with no server (Capacitor, SwiftUI) and the 64 limit

### Takeaway
Local notifications scheduled by date fire without any server or network. iOS keeps at most 64 pending requests per app (soonest kept); design around it by scheduling only the nearest items and rescheduling on app open.

### Cited Findings
- Apple engineer on forums: limit of 64 simultaneous pending notification requests per app; system limit with no way around it [official engineer reply, forum] — [Apple forums 811171](https://developer.apple.com/forums/thread/811171), [682509](https://developer.apple.com/forums/thread/682509)
- Repeating notifications count as one; a Cordova plugin README lists iOS: 64 [community] — [cordova-plugin-local-notification](https://cdn.jsdelivr.net/npm/cordova-plugin-local-notification@1.2.3/README.md)
- Documentation (quoted by a secondary source) says the soonest 64 are kept and the rest discarded; one Flutter plugin issue reported none firing when exceeding 64, conflicting with that [community] — [flutter_local_notifications #2312](https://www.github.com/MaikuB/flutter_local_notifications/issues/2312)
- Common workaround: reschedule the next batch every time the app opens [community] — [Apple forums 106829](https://developer.apple.com/forums/thread/106829)
- Capacitor Local Notifications plugin exposes scheduling and a getPending method; 64 limit not mentioned in the results seen [official docs via search] — [Capacitor docs](https://capacitorjs.com/docs/apis/local-notifications)
- Scheduled local notifications "mysteriously disappearing" thread exists [community] — [Apple forums 670622](https://developer.apple.com/forums/thread/670622)

### Inferences
- A car app has few items (maybe 10-30 reminders with a couple of lead-time alerts each), so 64 is probably enough; use a calendar-trigger or time-interval trigger per reminder with a stable identifier so replacing is idempotent (design inference).
- Tradeoff: a native/Capacitor build is required; a PWA cannot schedule local notifications at a future time without a server (Notification Triggers API not available in WebKit per general knowledge; unverified here).
- Needs the $99/yr Apple account for builds that last beyond 7 days (section 1).

### Gaps
- Capacitor-specific behavior on the 64 limit and on reschedule-on-open not found.
- Whether TestFlight build expiry (reported elsewhere as 90 days) applies: the search did not confirm any 90-day figure; unverified.

## 4. Email and SMS reminders (Resend, Postmark, SMS cost)

### Takeaway
Email is nearly free at this scale: Resend free is 100/day (3,000/month per third parties, unconfirmed officially); Postmark free is 100/month. SMS costs about 1 to 2 cents per message plus US 10DLC registration, which makes it the worst choice for a hobby app.

### Cited Findings
- Resend free plan capped at 100 emails/day; paid plans have no daily limit [official docs via search] — [Resend pricing](https://resend.com/pricing.md), [Resend KB](https://resend.com/docs/knowledge-base/what-is-resend-pricing)
- 3,000 emails/month on Resend free and Pro $20 for 50,000 listed by third parties, not confirmed officially; guides disagree on paid tiers — [Activepieces](https://www.activepieces.com/blog/resend-pricing-2026-free-tier-plans-and-limits.md), [AutomationAtlas](https://automationatlas.io/answers/resend-free-tier-explained-2026/)
- Postmark free Developer plan: 100 emails/month, no overages, never expires; Basic is $15/month for 10,000, extra at $1.80/1,000; no tier between free and 10,000 [official pricing via search] — [Postmark pricing](https://postmarkapp.com/pricing.txt), [Postmark FAQ](https://postmarkapp.com/support/article/1285-pricing-billing-faq)
- A G2 listing says Postmark free is 100/day, contradicted by official 100/month — [G2](https://www.g2.com/products/postmark/pricing)
- Twilio US SMS: $0.0083 per segment base, plus carrier fees (e.g. AT&T $0.0035, T-Mobile 10DLC raised from $0.0030 to $0.0045 from Jan 19, 2026); failed-message fee $0.001; carrier registration fees apply, amounts not on the page [official Twilio pages via search] — [Twilio US SMS pricing](https://www.twilio.com/en-us/sms/pricing/us), [T-Mobile fee article](https://support.twilio.com/hc/en-us/articles/44609260499995-T-Mobile-Messaging-Carrier-Fee-Changes-January-2026)
- 10DLC brand registration $4.50 one-time and campaign $1.50-$10/month per a third-party post, possibly outdated — [DEV Community](https://dev.to/apilover/twilio-sms-api-cost-complete-pricing-breakdown-for-2026-2ok5)

### Inferences
- One user's reminders (a few emails a month) fit any free tier. Email can be sent from the same Cloudflare cron Worker.
- SMS for 100 users with ~1 message each per month would be about $1-1.50 in message fees plus fixed registration and number fees (inference from the cited per-message rates); not worth it for a personal app.
- Email goes to Mail, which pushes on iPhone, so it is a reasonable reliability backup.

### Gaps
- Did not verify Resend's official monthly free quota, domain verification requirement, or number rules for sending to an arbitrary address.
- Twilio phone number monthly fee and toll-free verification not found.

## 5. Calendar: hosted .ics subscription feed, refresh rate, and Apple Reminders/Shortcuts

### Takeaway
A hosted .ics (webcal) feed can deliver dated reminders with zero push infrastructure, but iOS fetches subscribed calendars on its own schedule, with no official Apple refresh guarantee found. It suits date-based items and fails for fast-changing mileage-based estimates. Shortcuts personal automations can run on a schedule on-device but are weak for per-item reminders.

### Cited Findings
- Sources disagree on iPhone refresh: Apple Community user says Mac has a refresh-interval choice but iPhone/iPad do not; one guide says iPhone uses the global Fetch New Data setting (recommends Hourly or shorter); another says Settings > Calendar > Accounts > (subscribed calendar) > Refresh offers 5 min, 15 min, hourly, daily, weekly; estimated defaults range from hourly to 3-24 hours; a Projector PSA guide says 15 minutes [community/third-party; no official Apple page found] — [Apple Community](https://discussions-kr-prz.apple.com/thread/255785423), [nocal.app](https://nocal.app/help/ics-and-subscriptions/why-subscribed-calendars-dont-update-instantly), [addcal.co](https://addcal.co/blog/what-is-webcal-subscription-calendar-urls), [Projector PSA](https://projectorpsa.atlassian.net/wiki/x/PBvF)
- Feeds can hint polling via X-PUBLISHED-TTL / REFRESH-INTERVAL, but iPhone honoring these is unconfirmed (a Mozilla bug says Lightning ignored them) — [Mozilla bug 735147](https://bugzilla.mozilla.org/show_bug.cgi?id=735147)
- Apple Community report of subscribed calendar not updating for iOS 14 users — [Apple forums 663160](https://developer.apple.com/forums/thread/663160)
- Shortcuts: Personal Automation > Time of Day supports daily/weekly/monthly repeat and can run without a prompt; sunrise/sunset offsets up to 4 hours; sources conflict on whether automations sync across devices [official Apple Shortcuts guide plus third party] — [Apple Shortcuts: add automations](https://support.apple.com/guide/shortcuts/apdfbdbd7123/)
- Exact Reminders-action behavior in Shortcuts not confirmed from search.

### Inferences
- Use the ICS feed as a "shadow calendar" with VALARM alarms for date-based items (service due, inspection, registration). Whether alarms in a subscribed calendar produce notifications on iOS was NOT confirmed in the search (query returned nothing on this). Unverified; test before relying.
- Since refresh is pulled and slow/uncertain, a feed cannot replace push for items that change often; for mileage estimates it would lag by up to the refresh interval.
- A static .ics file with VALARMs, hosted on any static host (e.g. Cloudflare Pages), is "tiny serverless"; a Worker generating the feed from stored data is the next step.

### Gaps
- No official Apple statement on subscribed-calendar refresh frequency or on alarm behavior for subscribed events.
- Whether Reminders can be created from a URL/Shortcut with dates server-driven: not researched in detail.

## 6. Design advice for mileage-based reminders where the due date is an estimate (and pitfalls: permission prompts, quiet hours, duplicates)

### Takeaway
Store the rule (due at odometer X, or every N miles/months, whichever first) and recompute an estimated due date from recent average daily mileage every time the odometer is updated; then cancel-and-replace the scheduled alert by a stable ID. These design points are my own engineering advice built on the cited platform behavior, not sourced findings.

### Cited Findings
- Local notifications: stable identifiers plus pending-request management (getPending in Capacitor) make replace/cancel possible; 64 cap, reschedule on open — [Capacitor docs](https://capacitorjs.com/docs/apis/local-notifications), [Apple forums 106829](https://developer.apple.com/forums/thread/106829)
- Web Push: sticky permission denial, gesture-required subscription, silent subscription loss — see section 2 sources, e.g. [OneSignal docs](https://documentation.onesignal.com/docs/en/web-push-for-ios), [WebKit bug 273063](https://bugs.webkit.org/show_bug.cgi?id=273063)
- Do Not Disturb/Focus can silently suppress notifications (one forum thread resolved this way) — [Apple forums 728796](https://developer.apple.com/forums/thread/728796)
- Cloudflare cron is UTC only — [Activepieces](https://www.activepieces.com/blog/cloudflare-workers-automation-free-vs-paid-limits.md)

### Inferences (design advice)
- Data model: reminder = {id, type: date | mileage | both, interval_miles, interval_months, last_done_odometer, last_done_date, lead_miles, lead_days}. Estimated due date = today + (miles_remaining / avg_miles_per_day), with avg from a rolling window (e.g. last 60-90 days, minimum sample guard).
- Reschedule triggers: every odometer entry, every "service done" entry, and every app open (also satisfies the 64 cap workaround). Use a deterministic notification ID like `reminderId:stage` so rescheduling replaces rather than duplicates.
- Alert in stages (e.g. 500 miles / 30 days before, 100 miles / 7 days before, due) and also a "mileage stale" nudge if no odometer update in N weeks, because the estimate is only as good as the latest odometer.
- Apply quiet hours by clamping the fire time to e.g. 9:00 local; store IANA time zone since Cloudflare cron is UTC, compute local send times in code (or run cron hourly and filter).
- Dedup on the server: keep `last_sent_at` and `stage` per reminder; use the Web Push `Topic`/tag-style collapse key if supported (not verified here) so repeated sends replace each other.
- Send a small number of channels: primary (local or push) plus a weekly email digest fallback; show an in-app "next due" list as the source of truth.
- Always show estimates as ranges ("about early March") and never silently move a due date later than it was without telling the user.

### Gaps
- No published reference found for mileage-estimate scheduling patterns; the above is original reasoning.
- No sources found on iOS Focus filtering behavior for web push vs local notifications.

## Option ranking summary (for the report writer)

| Tier | Option | Server | Cost (cited) | Main caveat |
|---|---|---|---|---|
| No server | Capacitor/SwiftUI local notifications | none | $99/yr Apple account for lasting installs (7-day free signing) | 64 pending cap; native build needed |
| No server | Static .ics with VALARM, or Shortcuts personal automation | static host / none | free | Pull refresh timing unverified; alarm display unverified |
| Tiny serverless | PWA Web Push + Cloudflare Worker cron + KV/D1 | 1 Worker | Free tier: 100k req/day, 5 crons | iOS push quirks, Home Screen install, gesture-only prompt |
| Tiny serverless | Email via Resend/Postmark from the same cron | same Worker | Resend 100/day free; Postmark 100/month free | Email is not a "push", user must read it |
| Full backend | FCM / OneSignal / Supabase | managed | FCM free but functions need Blaze; OneSignal web push free, 10k per send; Supabase 500k invocations free | More moving parts; Supabase free project pause |
| Avoid | SMS (Twilio) | API | ~$0.0083 + carrier fees per segment, plus registration | 10DLC registration overhead |
