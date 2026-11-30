# Live/automatic mileage for a US 2022 BMW 330i (G20) into a personal app: round 2, primary-page verification (as of 2026-11-30)

Method: pages were fetched with curl (browser User-Agent), saved under /tmp/r2/pages, and text-extracted with python3 -I. Nothing was logged into and no account was created. The public Smartcar Compatibility API needs no authentication, and I queried it once.

Fetch status:
- Read OK: smartcar.com/pricing, smartcar.com/brand/bmw, Smartcar docs (brand-quirks, BMW Energy page, frequencies.md, reliability-and-freshness.md, api-limits.md, signals/odometer.md, compatible-vehicles.md), the Smartcar public compatibility API, the Home Assistant alert, the bimmer_connected README (raw.githubusercontent) and the PyPI JSON, the JjyKsi/bmw-cardata-ha README (raw), High Mobility docs, DIMO pages, the Burger Motorsports JB4 product pages, the BimmerLink page, the OBDLink CX page, and the Apple docs.
- Reached but no usable content: the BMW USA press URL returned only the BMW newsroom home page (the article text is not in the HTML, 0 matches for "cardata"). The BMW CarData customer-portal API documentation is an Angular SPA that returns only the title "CarData Customer Portal". faq.bmwusa.com is a JS app that returns only "Loading".
- Unreachable (connection failed, no HTTP response): bmwgroup.com CarData pages, bmw-cardata main JS bundle, bmwusa.com CarData page. Otonomo returned HTTP 522.
- 403, skipped as instructed: github.com HTML pages and the api.github.com releases endpoint. I did not try to bypass them. The README came from raw.githubusercontent.com (200), and release dates come from PyPI.
- Not fetched or not read: Enode docs (JS app, empty text). Smartcar brand-subscriptions was fetched but not read. The BimmerLink FAQ URL returned 404.

## Key question 1: Can a US owner of this car create a CarData API client today, and what does US "CarData" deliver?

### Takeaway
I could not confirm either way from primary BMW pages. Every BMW-side page that holds the answer (US press release body, CarData API docs, FAQ, bmwgroup.com) was unreadable (SPA, empty, or unreachable). The only primary-adjacent evidence says the CarData API and stream are an EU-user product: the bimmer_connected maintainers say "BMW has released BMW Cardata for EU users", and High Mobility's BMW support list has no US. The prior note's inference (US is a download report, not an API) is therefore still unverified.

### Cited Findings
- bimmer_connected README, current master: "BMW has released BMW Cardata for EU users, see these custom integrations which can be used with Home Assistant or via MQTT with other domotica systems." It lists kvanbiesen/bmw-cardata-ha, dj0abr/bmw-mqtt-bridge, sincze/bmw-cardata-ha-mqtt and JoaoPedroBelo/bmw-wallbox-ha. — [README (raw)](https://raw.githubusercontent.com/bimmerconnected/bimmer_connected/master/README.rst)
- High Mobility's BMW & MINI guide lists supported markets for third-party data access: "Austria, Belgium, Bulgaria, Cyprus, Czech Republic, Denmark, Estonia, Finland, France, Germany, Greece, Hungary, Ireland, Italy, Latvia, Lithuania, Luxembourg, Malta, Netherlands, Norway, Poland, Portugal, Romania, Slovakia, Slovenia, Spain, Sweden, Switzerland, and the United Kingdom." The text contains no "United States", "North America" or "US". — [High Mobility BMW & MINI](https://docs.high-mobility.com/oem-guides/bmw-and-mini.md)
- Community CarData-for-HA integration (JjyKsi/bmw-cardata-ha, an AI-assisted hobby project, experimental, tested on a 2022 i4 and a 2016 i3): "The CarData web portal isn't available everywhere (e.g., it's disabled in Finland). You can still enable streaming by logging in by using supported region. It doesn't matter which language you select - all the generated Id and configuration is shared between all of them." Its examples are the UK and DE MyBMW portals only. — [README (raw)](https://raw.githubusercontent.com/JjyKsi/bmw-cardata-ha/main/README.md)
  - It documents how a client ID is made: pick the vehicle, "Choose BMW CarData or Mini CarData", "Generate a client ID", subscribe it to the scopes `cardata:api:read` and `cardata:streaming:read`, then pick data descriptors.
  - Limits stated: "every API call here counts towards your 50/24h quota!", and "Only one BMW stream per GCID".
  - Stream behavior on the i4: data arrives "instantly after locking/closing the car remotely using MyBMW app". The i3 "seems to send the data when it wants to." Mileage/odometer is a supported descriptor ("Mileage/odometer data now uses state_class: total_increasing").
  - It does not mention the USA or any US vehicle.
- Prior-note claim "US press release describes a CarData report downloadable via the ConnectedDrive portal, including mileage": the cited URL (https://www.press.bmwgroup.com/usa/article/detail/T0310166EN_US/bmw-cardata-secure-and-private-control-of-vehicle-data-for-customers) returned only the generic newsroom landing page in my fetch, with no article text. I could not re-read the quoted text. — fetched [BMW USA press URL](https://www.press.bmwgroup.com/usa/article/detail/T0310166EN_US/bmw-cardata-secure-and-private-control-of-vehicle-data-for-customers)
- The CarData customer API documentation URL returned only an SPA shell (page title "CarData Customer Portal"), so no market list, endpoint or quota text could be read. — fetched [CarData API docs](https://bmw-cardata.bmwgroup.com/customer/public/api-documentation)

### Prior-claim status
- CONFIRMED: client scopes `cardata:api:read` and `cardata:streaming:read`. — [bmw-cardata-ha README](https://raw.githubusercontent.com/JjyKsi/bmw-cardata-ha/main/README.md)
- CONFIRMED, with a nuance: CarData is described as EU-oriented. The maintainers' wording is "for EU users", and High Mobility's list is European markets only. — [bimmer_connected README](https://raw.githubusercontent.com/bimmerconnected/bimmer_connected/master/README.rst)
- CONFIRMED (community source): the "register from a supported region" workaround exists, since client configuration is "shared between all of them". This is not confirmed to work for a US VIN. — [bmw-cardata-ha README](https://raw.githubusercontent.com/JjyKsi/bmw-cardata-ha/main/README.md)
- STILL UNVERIFIED: "the US CarData is a downloadable report including mileage", "third-party mileage insurance in the near future", and the "Markets supported by CarData" list. The BMW pages were unreadable or unreachable.
- STILL UNVERIFIED: whether a US-registered account or VIN can obtain a client ID. The BMW pages (US press, bmwgroup.com, bmwusa.com, CarData API docs, faq.bmwusa.com) were not retrievable.

### Inferences
- The evidence leans toward "no native US CarData API", but absence of evidence on unreadable pages is not proof. The decisive test is manual and only the owner can run it: sign in to the US My BMW / ConnectedDrive portal in a browser and look for a CarData menu on the vehicle.
- Even in the EU, the community notes show CarData is event-driven (data pushes at lock/close or when the car decides) with a 50-calls-per-24h API quota. That is better described as "frequent but irregular" than "live".
- Relying on the "log in via UK/DE portal" workaround would likely run into account-region and terms issues for a US-registered car. That is my inference, since BMW's terms were not read.

### Gaps
- BMW's official supported-markets list and the body of the US press release: not retrievable (SPA, no article text, or host unreachable). Retry from a normal browser, or via search snippets of faq.bmwusa.com.
- US CarData report format, frequency, and whether it contains mileage: not verified.

## Key question 2: Does Smartcar (or another aggregator) support a US 2022 330i, and does it still work after BMW's September 2025 block?

### Takeaway
Yes on paper, and the evidence is strong. Smartcar's own public compatibility dataset lists a US `BMW 330 (2014-2026) ICE` entry that includes an Odometer "Traveled Distance" signal (read_odometer permission). Smartcar's reliability and freshness tables, last published in October 2026, still list BMW in the US. This came after the Sept 29, 2025 block, which hit "other companies such as energy providers" too. I could not test a real connection, so "works for my car" is not proven. Smartcar's free plan covers 1 connected vehicle but says only "limited vehicle signals", so odometer on the free plan is unconfirmed.

### Cited Findings
- Smartcar Compatibility API (public, no auth; the docs say the data "updates daily" and comes "from real connections on the Smartcar platform"). The query region=US, make=BMW returned 76 entries (totalCount 76), including `BMW-330-2014-2026-ICE-US` (powertrain ICE, years 2014 to 2026). Its capabilities include `Traveled Distance | Odometer | odometer-traveleddistance | permission read_odometer`, and also VIN, Location, Fuel Level, Amount Remaining (fuel), Range, Is Locked, Doors, Windows, Sunroof, Tires, and commands lock, unlock and "Control navigation". The 330e/330 PHEV variants also list odometer. — [API response](https://compatibility.api.smartcar.com/v3/compatible-vehicles?filter[region]=US&filter[make]=BMW); API description at [Compatibility API overview](https://smartcar.com/docs/api-reference/compatibility-api-intro.md) ("Compatibility API tells you which signals and commands each vehicle supports. The data comes from real connections on the Smartcar platform and updates daily.")
- The compatibility docs also say the dataset reflects activity: "compatibility reflects which vehicles are compatible with specific signals and commands, updated dynamically based on real activity across the Smartcar platform." The API is a model-level matrix, and the older by-VIN endpoint is labeled deprecated and "for reference purposes only ... does not guarantee that a specific vehicle will be compatible." — [Compatible Vehicles](https://smartcar.com/docs/api-reference/compatible-vehicles.md)
- Odometer signal definition: "TraveledDistance ... GET /vehicles/{vehicleId}/signals/odometer-traveleddistance ... The total distance the vehicle has traveled since its initial use", returned as value plus unit (example `78432` km). — [Odometer Signals](https://smartcar.com/docs/api-reference/signals/odometer.md)
- Data freshness table (docs): "BMW | Europe | 1-3" and "BMW | US, Canada | 5-10" minutes. Caveat from the same page: "These frequencies apply to vehicles subscribed to a webhook... A connected vehicle with no webhook subscription is collected on a slower baseline schedule of roughly once a day. Calling the API more often does not change how often Smartcar collects data." Also: "when the vehicle is idle or 'asleep', no updates will be provided since no change has occurred." — [Data Freshness Frequencies](https://smartcar.com/docs/help/frequencies.md)
- Reliability table: United States, "BMW | Data Reliability 1 | Command Reliability 2" (1 is best). Canada and Europe show BMW 1 and 1. Page "Last Published: Tue Oct 06 2026" appears in the HTML of the Smartcar compatibility-page fetch, not in the docs page itself. — [Reliability](https://smartcar.com/docs/help/reliability-and-freshness.md)
- Brand page: "Our platform allows your customers with compatible BMW vehicles to log in with their BMW ConnectedDrive account and connect their car to your app"; the platform covers "39 car brands in North America and Europe"; the API "enable[s] you to manage charging, track location, verify mileage". — [Smartcar BMW page](https://smartcar.com/brand/bmw)
- Brand quirks: "Authentication requirements for BMW/MINI vary by region. Outside the EU: Web-based consent flows are currently unavailable. To authenticate vehicles in these regions, you must use the Smartcar Android, iOS or Flutter SDKs. Inside the EU: Smartcar integrates via the BMW Energy API." Also: "Smartcar API will throw a CONNECTED_SERVICES_ACCOUNT - SUBSCRIPTION when the data we receive from the vehicle is older than a month as this normally indicates a subscription issue." — [Brand Quirks](https://smartcar.com/docs/help/brand-quirks)
- EU BMW integration is EV-only: "ICE vehicles are no longer supported in Europe... Customers attempting to connect ICE vehicles in Europe will be redirected to the BMW Energy API, which does not support ICE vehicles", and "Broader vehicle data (odometer, tire pressure, etc.) is not available through the Energy API." The Energy page's supported markets are the EU/UK/Norway/Switzerland 17-market list, with no US. So the Energy API limitation does not apply to the US per these docs, but the docs do not describe what the US integration uses. — [BMW Energy APIs (Europe)](https://smartcar.com/docs/help/oem-integrations/bmw/energy-integration)
- Pricing (official page): Free plan "$0 No credit card required ... For individuals exploring the Smartcar API ... Includes: 1 connected vehicle, 3 simulated vehicle, 1-day log history, 1 application, 2 integrations, Limited vehicle signals". Build plan: "Starting at $1.99 per vehicle / application / month ... Up to 500 connected vehicles", with "Vehicle signals included will vary between plans. Consuming additional signals may incur overages." — [Smartcar pricing](https://smartcar.com/pricing)
- Rate limits: default app bucket of 120 requests refilling at 2 per minute; per-vehicle limits "cannot be changed". Billing limit named VEHICLE_REQUEST_LIMIT exists per plan (example 500 calls/vehicle/month). — [Smartcar Usage Limits](https://smartcar.com/docs/help/api-limits.md)
- The Smartcar site banner on the fetched pages reads "Smartcar has been acquired by Everyday Electric (formerly Renew Home)". Continuity of the free tier after the acquisition is unverified. — [Smartcar compatible-vehicles page](https://smartcar.com/product/compatible-vehicles)
- Aggregators besides Smartcar:
  - High Mobility: BMW/MINI support lists Europe only (no US), and the guide says a ConnectedDrive "Remote Services" subscription is required. Mileage is a listed data package. — [High Mobility BMW & MINI](https://docs.high-mobility.com/oem-guides/bmw-and-mini.md)
  - DIMO: its BMW 3-Series page says "Model years 2006 and newer connect with a DIMO device (DIMO LTE R1 or AutoPi). Headline signals include odometer, fuel percentage and vehicle speed", and "BMW 3-Series model years 2006 and newer have no OEM cloud connection listed. For these years, a DIMO device ... plugs into the OBD-II port". So DIMO for this car means hardware in the OBD port, not a cloud link. Pricing page text: "The Hobbyist tier is free: all APIs, one AI agent, and vehicles at $1.25/month each." DIMO's ingest sources include providers like Smartcar. — [DIMO BMW 3-Series](https://dimo.org/vehicles/bmw/3-series), [DIMO connected car API](https://dimo.org/connected-car-api)
  - Enode: docs page is a JS app and returned no text, so prior Enode claims remain unverified. Otonomo: HTTP 522, no data.

### Prior-claim status
- CONFIRMED: Smartcar BMW page says ConnectedDrive login and mileage verification. — [BMW page](https://smartcar.com/brand/bmw)
- CONFIRMED: Smartcar EU BMW integration uses the Energy API and has no odometer. — [Energy docs](https://smartcar.com/docs/help/oem-integrations/bmw/energy-integration)
- CONFIRMED: Smartcar subscription error for data older than a month. — [Brand Quirks](https://smartcar.com/docs/help/brand-quirks)
- CONTRADICTED (the vehicle limit): the prior note listed 10 vehicles and 1+3 simulated as variants. The official page says Free = 1 connected vehicle, 3 simulated. Build starts at "$1.99 per vehicle / application / month" (that figure was confirmed; the "$19.99/month" mirror is wrong). — [pricing](https://smartcar.com/pricing)
- CONFIRMED: High Mobility lists European markets, with US not seen. — [HM](https://docs.high-mobility.com/oem-guides/bmw-and-mini.md)
- CONTRADICTED / refined: the prior "DIMO: no BMW/US evidence found". DIMO has a BMW 3-Series page; coverage is via an OBD-port device with odometer. — [DIMO](https://dimo.org/vehicles/bmw/3-series)
- STILL UNVERIFIED: Enode (page not readable) and Otonomo (HTTP 522), plus Mojio and Invers, which were not retried.
- STILL UNVERIFIED: whether Smartcar's US BMW link survived the Sept 2025 block *on a real car*. Evidence is indirect but supportive (US BMW still in the compatibility dataset that updates from live activity, and in reliability and freshness tables; BMW US is "5-10 min" webhook frequency).

### Inferences
- For a US owner of a personal app, Smartcar is the only candidate with documentary support for a US ICE 3-series odometer via cloud login, with no hardware.
- Practical constraints from the docs: (a) BMW outside the EU needs the Smartcar iOS/Android/Flutter SDK for the Connect login, since web consent is "currently unavailable", so the app must be native, not web only. (b) To get fresh data without polling, the plan is to subscribe to a webhook, which needs a server endpoint to receive it. Without a webhook the baseline collection is about once a day. (c) The free plan's "limited vehicle signals" may exclude odometer; the Build plan at about $1.99/month for 1 vehicle is the likely floor if so. (d) The owner's ConnectedDrive services must be active, or Smartcar returns the CONNECTED_SERVICES_ACCOUNT - SUBSCRIPTION error after a month of stale data.
- Because BMW's block was against third-party-app-style access and Smartcar's own docs treat BMW US as reliability-rank 1, Smartcar presumably has an arrangement or maintained path. I did not find a Smartcar statement about the Sept 2025 event, so this is inference.

### Gaps
- Which signals are included in the Free plan: not on the pricing page ("Limited vehicle signals" only).
- Smartcar's BMW US data source (partner API vs app-style login), and any post-Sept-2025 notice: not found.
- Smartcar brand-subscriptions page (US BMW subscription requirement): fetched but not read.
- A real-world user report of a US G20 working with Smartcar in 2026: not found.
- Enode, Otonomo, Mojio, Invers: not verified.

## Key question 3: Community integrations and the Home Assistant BMW alert

### Takeaway
The unofficial MyBMW/ConnectedDrive route is dead and the maintainers say so on the README, PyPI and the HA alert. The replacement is BMW CarData, which they describe as an EU-user feature.

### Cited Findings
- HA alert "BMW APIs blocked", created Oct 3, 2025: "On September 29, 2025, the BMW has blocked third parties (i.e. the BMW Connected Drive integration) from executing requests against BMW servers. BMW enforced additional security checks within the MyBMW app to block third parties (not only Home Assistant, but also other companies such as energy providers). You will see error messages asking you to log in again without any success, and your sensors will not update anymore." — [HA alert](https://alerts.home-assistant.io/alerts/bmw_connected_drive/)
- bimmer_connected README heading: "Library not working anymore due to changes at BMW side"; same Sept 29, 2025 statement. — [README](https://raw.githubusercontent.com/bimmerconnected/bimmer_connected/master/README.rst)
- PyPI: latest version 0.17.4 (uploaded 2026-03-07), project summary "Deprecated/Non-functional - Library to read data from the BMW Connected Drive portal". Release history: 0.17.3 on 2025-09-05, 0.17.4 on 2026-03-07; nothing newer. So no 2026 revival release. — [PyPI JSON](https://pypi.org/pypi/bimmer-connected/json)
- README also warns: "Login to north american and rest of world accounts requires a captcha to be solved", meaning the old library path involved captcha even before the block. — [README](https://raw.githubusercontent.com/bimmerconnected/bimmer_connected/master/README.rst)
- The CarData HA custom integrations are community projects. The JjyKsi one calls itself experimental ("This is experimental") and "generated with the assistance of AI". — [bmw-cardata-ha README](https://raw.githubusercontent.com/JjyKsi/bmw-cardata-ha/main/README.md)
- The GitHub releases page and API returned 403, so release notes for 2026 (beyond PyPI dates) could not be read.

### Prior-claim status
- CONFIRMED: Sept 29, 2025 block, HA alert, PyPI deprecation. — links above
- CONFIRMED: "489 Blocked" / HA forum anecdotes: not re-fetched (forum pages not read), keep as UNVERIFIED here.

### Inferences
- Do not plan on any scraper of the MyBMW app endpoints. It is blocked, deprecated, and likely against BMW terms (terms not read).

### Gaps
- GitHub release notes for 2026 (403 on github.com): not read. PyPI shows no release after 2026-03-07.

## Key question 4: JB4, OBD dongles, and what BimmerLink/OBDLink can read over BLE on iOS

### Takeaway
The JB4 for a 2022 G20 330i uses the car's CANbus/OBDII connection, so a second device on the OBD port is likely to conflict, per community reports. BimmerLink and OBDLink are both diagnostics/coding tools. I found no statement that either reads or exports the odometer, and neither gives hands-off background logging.

### Cited Findings
- Burger JB4 for B38/B46/B48 (G20 listed): "2019+ G20 G21 B46 B48 BMW 318i, 320i, 320Li, 320e, 330i, 330e, 320Li including xDrive". Feature bullet: "CANbus OBDII integration offering unrivaled tuning features and performance". Description: "The JB4 tuner installs between your car's sensors and its DME/ECU (computer)... advanced connection points and processing including CANbus, fuel & spark control, Bluetooth to your smartphone". Bluetooth: "Bluetooth 4.0 compatible iOS or Android device ... record and analyze vehicle and tuning data". — [Burger JB4 B38/B46/B48](https://www.burgertuning.com/products/bmw-b38-b46-b48-jb4-tuner)
- The Burger page text I extracted does not say outright "occupies the OBD port" or "do not plug another OBD device". It names only "CANbus OBDII integration". The Gen3 B48/B58 page (2025+ cars only) states "Does not plug into previous years B48/B58 engines due to different connectors", so a 2022 car uses the other (B38/B46/B48 "Gen2") JB4 page. — [Burger JB4 Gen3](https://www.burgertuning.com/products/bmw-b48-b58-gen3-jb4-tuner)
- Burger also says the JB4 is "compatible with factory over-the-air software updates" and "not VIN-locked ... can quickly be removed and swapped between cars". — [Burger JB4 B38/B46/B48](https://www.burgertuning.com/products/bmw-b38-b46-b48-jb4-tuner)
- OBDLink CX: "Made for BimmerCode and recommended by the BimmerCode team", "Bluetooth 5.1 BLE", platforms iOS and Android, "Free OBDLink App monitor live parameters, perform diagnostics, clear check-engine light", "BatterySaver Technology low power mode", $79.95. — [OBDLink CX](https://www.obdlink.com/products/obdlink-cx/)
- BimmerLink: "With BimmerLink, you have a direct link to your BMW, MINI, or Toyota Supra. Read trouble codes, monitor live sensor data, and even control features like the exhaust flap or Active Sound Design." "All you need is an iOS or Android device and one of the supported OBD adapters." The page text does not mention an odometer or mileage reading, nor background or unattended logging. — [BimmerLink](https://bimmerlink.app/)
- DIMO says a device in the OBD-II port can stream odometer for 2006+ BMW 3-Series (DIMO LTE R1, which has its own cellular link). This is the only "hardware plug-in that uploads by itself" option found, but it needs the OBD port. — [DIMO BMW 3-Series](https://dimo.org/vehicles/bmw/3-series)

### Prior-claim status
- CONFIRMED: JB4 has a Bluetooth 4.0 app (JB4 PRO / JB4 Mobile). — [Burger](https://www.burgertuning.com/products/bmw-b38-b46-b48-jb4-tuner)
- CONFIRMED (partly): JB4 uses OBD/CAN. Burger's own page says "CANbus OBDII integration". The statement that it physically occupies the OBD socket comes from the bimmerpost anecdote (not re-read), so that is STILL UNVERIFIED from a primary source.
- CONFIRMED: OBDLink CX is BLE, works with iOS. — [OBDLink CX](https://www.obdlink.com/products/obdlink-cx/)
- STILL UNVERIFIED: whether OBDLink CX/BimmerLink can read the G20 odometer; neither page says so.
- STILL UNVERIFIED: "Safari has no Web Bluetooth" (not re-checked).

### Inferences
- A leave-in OBD dongle that uploads by itself needs its own cellular modem (DIMO LTE R1 type), because a BLE dongle only talks to a phone that is nearby and running a native app (my reasoning; iOS limits background Bluetooth work, not verified here). With the JB4 using the car's CAN/OBD connection, adding any OBD device is a risk the owner would need to check with Burger's install guide or support.

### Gaps
- Burger's G20 install guide text on how the JB4 harness meets the OBD port: not read (link-only PDFs/videos).
- BimmerLink supported-vehicle/adapter list and any odometer or service-data coverage: only the landing page was read.

## Key question 5: Best legitimate, low-typing way to get mileage into the app (plus on-device OCR)

### Takeaway
Best fully automatic option: Smartcar (native SDK login, 1 vehicle free or about $1.99/month, odometer for US 330i ICE in its dataset), accepting that it needs a native app, probably a webhook server, and that live reliability on this exact car is untested. Best guaranteed fallback: a photo of the instrument cluster read by on-device text recognition (Apple VisionKit `DataScannerViewController` or Vision text recognition), with the user confirming the number.

### Cited Findings
- `DataScannerViewController`: "An object that scans the camera live video for text, data in text, and machine-readable codes." It requires the app to "provide a reason for using the camera (add the key to the information property list), and a person must agree when the system dialog first appears", and to check `isSupported` and `isAvailable` before use. — [DataScannerViewController](https://developer.apple.com/documentation/visionkit/datascannerviewcontroller.md)
- `VNRecognizeTextRequest`: "An image-analysis request that finds and recognizes text in an image." — [VNRecognizeTextRequest](https://developer.apple.com/documentation/vision/vnrecognizetextrequest)
- The device/OS requirement (A12 or later, iOS 16+) quoted in the prior note was not visible in my extracted text, so it remains from the prior note (UNVERIFIED here).
- Smartcar odometer returns last known value with units. — [Odometer Signals](https://smartcar.com/docs/api-reference/signals/odometer.md)

### Prior-claim status
- STILL UNVERIFIED (not visible in fetched text): VisionKit iOS 16+, A12 or later; VNRecognizeTextRequest iOS 13+. Apple's pages confirm the classes exist and their purpose.

### Inferences
- Ranking for "minimum typing, legitimate": (1) Smartcar, if the owner's ConnectedDrive login connects (test via a free-plan app on a native iOS build); (2) an odometer photo with DataScanner/Vision, confirmed by the user, since it needs one tap and no vendor; (3) BMW CarData only if the owner finds it in their US portal; (4) a hardware OBD device (DIMO LTE R1) only after clearing the JB4/CAN question.
- Smartcar's free plan covers one vehicle and "Limited vehicle signals", so verify odometer on the free plan before building around it; budget about $1.99 per month otherwise.
- Rolling the data into the app: Smartcar webhooks give 5-10 minute freshness for US BMW per Smartcar's own table, but the car has to be awake and sending data, and the data for an idle car does not change anyway. For mileage tracking (not live location), a daily or per-trip value is enough.

### Gaps
- Real-world test of the owner's car on Smartcar (free plan signal list, subscription requirement, Sept-2025 impact): untested, would need an owner account, which this research did not create.
- Accuracy of OCR on a BMW digital cluster (glare, font) and Apple's device/OS minimums: not read from Apple docs here.
- Whether the US BMW account exposes a CarData menu: needs a manual check in the owner's browser.
