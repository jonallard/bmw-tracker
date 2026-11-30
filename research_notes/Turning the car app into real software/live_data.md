# Live/automatic mileage data for a 2022 BMW 330i (G20, US owner), as of 2026-11-30

Method note: fetch was blocked for every host tried (bmwgroup, smartcar, high-mobility, home-assistant alerts, dimo: DNS failure, outside allowed network). All findings come from WebSearch result text only. No primary page was read in full. Anything marked UNVERIFIED was not seen in a source. No evidence was found for Otonomo, Mojio, Invers, or Apple CarPlay data (not searched or no results).

## 1. BMW CarData: is it available to US accounts?

### Takeaway
No source found confirms the CarData customer API (REST + MQTT stream) for US accounts. Evidence points to EU/EEA-led availability. The US "CarData" is, per BMW's US press release, a downloadable report in the ConnectedDrive portal, not an API.

### Cited Findings
- BMW's US press release describes a CarData report of data released to third parties, downloadable any time via the ConnectedDrive portal, with condition data (e.g. mileage), usage-based data and event data. It states the data flows through BMW's system "without any direct access by third-party services to BMW vehicles". Search summary of [BMW USA press release](https://www.press.bmwgroup.com/usa/article/detail/T0310166EN_US/bmw-cardata-secure-and-private-control-of-vehicle-data-for-customers).
- The same US release says third-party services such as mileage-based insurance would come "in the near future" (i.e. an expectation, not a live US product) — [BMW USA press release](https://www.press.bmwgroup.com/usa/article/detail/T0310166EN_US/bmw-cardata-secure-and-private-control-of-vehicle-data-for-customers).
- BMW's CarData page says it offers companies based in the EEA the option of using connected BMW/MINI data, and that CarData was also adopted to implement the EU Data Act; it has a "Markets supported by CarData" heading but the list was not visible in results — [BMW Group CarData](https://www.bmwgroup.com/en/innovation/connected-car/cardata.html), [regulations page](https://www.bmwgroup.com/en/general/regulations/cardata.html).
- Customer API terms/FAQ exist on European BMW sites (UK, DE) — [UK T&Cs](https://www.bmw.co.uk/en-gb/mybmw/api/policy/download/CARDATA_TAC), [UK FAQ](https://www.bmw.co.uk/en-gb/utilities/bmw/api/assets/cardata/CarDataFAQ_bmw_gb_en.pdf).
- Community: an openHAB user could not find any CarData API information for the USA; a Home Assistant user says US users must wait for CarData Stream to roll out in the USA "if ever" (opinion) — [openHAB thread](https://community.openhab.org/t/connect-to-new-bmw-cardata-service-through-mqtt/166693/75), [HA thread](https://community.home-assistant.io/t/current-state-of-bmw-integration/959347).
- Community claim, unconfirmed for US: the client ID is account-wide, so one can set up the CarData portal "from a supported region" and use it elsewhere — [BavarianData wiki](https://github.com/JustChr/BavarianData/wiki/Getting-Started-1-BMW-Portal-Setup); a HA user reports the same workaround (US result unconfirmed) — [GitHub discussion](https://github.com/JjyKsi/bmw-cardata-ha/discussions/17).
- Technical details (community/aggregator, not BMW): scopes `cardata:api:read` and `cardata:streaming:read`; MQTT 3.1.1 over TLS at customer.streaming-cardata.bmwgroup.com:9000, GCID as username — [apis.io](https://apis.io/apis/bmw-connecteddrive/bmw-cardata-thirdparty-api/), [BavarianData wiki](https://github.com/JustChr/BavarianData/wiki).
- GitHub discussion ties free private-user API access to the EU Data Act — [bimmer_connected #745](https://github.com/bimmerconnected/bimmer_connected/discussions/745).

### Inferences
- The Gemini claim (EU/EEA only, EU Data Act) is consistent with every source seen, but I did not see BMW's explicit supported-market list, so "US excluded" is strongly suggested, not proven.
- The US CarData report is a manual download (semi-automatic at best); it is not a documented live feed.

### Gaps
- BMW's official market list and whether a US-registered VIN can obtain a client ID: not seen. Quickest test: log in to the US ConnectedDrive portal and look for a CarData/API menu.
- Whether the "register from supported region" workaround works for US vehicles, and whether it complies with BMW terms: unverified.

## 2. Third-party aggregators (BMW US)

### Takeaway
No aggregator's US BMW support was confirmed with supported-vehicle evidence. Smartcar is the most plausible (BMW listed, ConnectedDrive login, odometer/location), but its US BMW status after the Sept 2025 block was not verified.

### Cited Findings
- Smartcar: BMW brand page says customers with compatible BMWs log in with their ConnectedDrive account; it lists managing charging, tracking location, verifying mileage — [Smartcar BMW page](https://smartcar.com/de/brand/bmw). Odometer is a Smartcar signal — [Smartcar odometer](https://smartcar.com/product/api/odometer).
- Smartcar says in the EU it integrates via the BMW Energy API, which is charging-only (no odometer) — [brand quirks](https://smartcar.com/docs/help/brand-quirks). Feb 2025 BMW Group partnership announcement is Europe-focused — [Smartcar blog](https://smartcar.com/blog/bmw-group-partnership). So the US route is presumably the legacy ConnectedDrive-style integration (inference); whether it survived BMW's Sept 2025 block is UNVERIFIED.
- Smartcar pricing (conflicting): free plan exists for developers (French pricing page, 2021 blog); vehicle limit stated variously as 1 connected + 3 simulated vehicles ([freetier.co](https://freetier.co/directory/products/smartcar)), 10 vehicles ([apispine](https://apispine.com/smartcar/pricing)); Build plan from $1.99/vehicle/month per official page; a mirror shows $19.99/month (unreliable) — [Smartcar pricing](https://smartcar.com/pricing), [FR page](https://smartcar.com/fr/pricing). Verify on official page.
- Smartcar subscription: docs say some brands need active connected-services subscriptions (VW Car-Net example); throws a subscription error if data is over a month old — [brand subscriptions](https://smartcar.com/docs/help/brand-subscriptions). BMW-specific US requirement not found.
- High Mobility: BMW/MINI guide lists European markets (US not seen in the snippet, possibly incomplete); requires ConnectedDrive subscription incl. "Remote Services"; data packages include mileage, fuel, location; older page said BMW "yet to be available" — [HM BMW & MINI](https://docs.high-mobility.com/oem-guides/bmw-and-mini), [HM guide](https://docs.high-mobility.com/guides/platform/bmw), [HM BMW API](https://high-mobility.com/car-api/bmw-data-api). US support: not confirmed.
- Enode: capabilities page lists BMW models tagged EU and US "Live", but those appear to be EVs/PHEVs (i3, i4, i5, iX, PHEVs); a 330i (ICE) was not seen. Enode's BMW partnership is framed as European charging — [Enode capabilities](https://docs.enode.io/api/capabilities), [Enode-BMW](https://enode.com/blog/enode-and-bmw-group-partner-to-unlock-smarter-more-connected-charging-for-european-drivers). Enode targets energy/charging use cases (inference).
- DIMO: claims 50+ brands and odometer queries generally; no BMW/US evidence found — [DIMO connected car API](https://dimo.org/connected-car-api). DIMO also uses hardware/OEM links (not verified for BMW).
- Geotab has a BMW/MINI data set including odometer (fleet product, with possible delays) — [Geotab](https://support.geotab.com/oem-integration/doc/bmw-data-set); fleet-oriented, not a personal option (inference).
- Otonomo, Mojio, Invers: no useful results seen (not verified either way).

### Inferences
- A free-tier Smartcar app with the owner's own BMW login is the single thing worth testing; cost likely $0 for one vehicle but plan limits conflict.
- Most aggregators target EU BMW via CarData-style APIs; US ICE BMW support is unproven.

### Gaps
- Smartcar compatible-vehicles page for US 2022 330i, official free-tier limits, and post-Sept-2025 status: not retrieved (host blocked). Test: create a Smartcar dashboard account and try Connect with the owner's My BMW login.
- Pricing/free tiers for HM, Enode, DIMO, Mojio, Invers, Otonomo: not found.

## 3. Unofficial ConnectedDrive API

### Takeaway
Dead for practical purposes since Sept 29, 2025; no 2026 recovery found.

### Cited Findings
- Home Assistant alert: BMW blocked third-party requests on Sept 29, 2025 — [HA alert](https://alerts.home-assistant.io/alerts/bmw_connected_drive/). bimmer_connected docs give the same date — [docs PDF](https://bimmer-connected.readthedocs.io/_/downloads/en/latest/pdf/).
- PyPI marks bimmer_connected deprecated/non-functional, attributing it to added security checks in the MyBMW app — [PyPI](https://pypi.org/project/bimmer-connected).
- Users saw HTTP "489 Blocked" — [HA forum](https://community.home-assistant.io/t/bmw-connected-drive-integration-no-longer-working/808615?page=2). One user said basic connectivity continued but charging features were withdrawn (anecdotal) — [HA forum](https://community.home-assistant.io/t/bmw-integration-no-support-from-september-for-thirtparty-providers-like-ha/916187).
- Community points to CarData as the replacement — [HA forum](https://community.home-assistant.io/t/bmw-connected-drive-integration-no-longer-working/808615/42). A later HA thread "BMW Connected Drive not working anymore" exists — [HA forum](https://community.home-assistant.io/t/bmw-connected-drive-not-working-anymore/937475).

### Gaps
- No official BMW statement found; no 2026 revival evidence seen (absence not proof). Also, scraping MyBMW app endpoints would likely violate BMW terms (inference; terms not read).

## 4. OBD-II dongles, JB4, iOS

### Takeaway
BLE dongles work from a native iOS app in principle, but BMW-specific odometer reading needs a BMW-aware app and manual/foreground use; JB4 compatibility is unresolved for the G20. Safari has no Web Bluetooth.

### Cited Findings
- OBDLink iOS app works only with OBDLink adapters; OBDLink CX is BLE, MX+ is Bluetooth classic; requires iOS 15+. A reviewer noted no BMW OEM add-ons in the app, so odometer (non-standard PID on BMW) is unverified — [OBDLink App Store](https://apps.apple.com/us/app/obdlink/id879636351).
- BimmerLink (BMW-focused) works with supported Bluetooth/Wi-Fi adapters; CX support not confirmed in results — [BimmerLink App Store](https://apps.apple.com/be/app/bimmerlink/id1065360416). BimmerCode/OBDLink CX pairing mentioned by a vendor article of low quality — [AliExpress wiki](https://www.aliexpress.com/s/wiki-ssr/article/bimmercode-obdlink-cx) (unreliable).
- JB4 B48: Burger offers a Bluetooth connect kit (Rev 3.7) for the JB4 app (Bluetooth 4.0 iOS/Android) — [ECS](https://www.ecstuning.com/b-burger-motorsports-parts/jb4-bluetooth-connect-kit/jb4-bt~bum/). It is a separate app that talks to the JB4, not a car-data reader.
- JB4 install: a G20 bimmerpost user unplugged only the JB4's connector at the OBD port under the dash to flash with another adapter, then reconnected — so the JB4 does use the OBD port (the user's premise that it only touches the intake sensor is not supported) — [G20 bimmerpost](https://g20.bimmerpost.com/forums/showthread.php?p=31446148). A G87 reply says plugging another device into OBD causes a CAN conflict and the JB4 switches off; another says JB4 works as Stage 1 without OBD but extra features need it (G87 anecdotes, not G20) — [G87 bimmerpost](https://g87.bimmerpost.com/forums/showthread.php?p=30000054).
- Web Bluetooth in Safari/iOS: not found in results; I believe it is unsupported (own knowledge, UNVERIFIED here). Native apps use CoreBluetooth.

### Inferences
- With a JB4 occupying the OBD port, a dongle would need a splitter or JB4 removed; OBD dongles also commonly cause drain/CAN issues if left plugged in (general, not sourced). A leave-in dongle cannot push data to a server without the phone nearby, so it is semi-automatic.

### Gaps
- Whether the user's JB4 uses the OBD cable on a G20 B48 and whether a Y-splitter is safe: unverified; check Burger's Gen 3 B48 install guide.
- Whether OBDLink CX/BimmerLink can read the G20 odometer: unverified.

## 5. Low-tech: camera OCR, Shortcuts, CarPlay

### Takeaway
Photographing the instrument cluster and reading it with on-device OCR is a legitimate, free, semi-automatic route.

### Cited Findings
- VisionKit `DataScannerViewController` (iOS 16+, A12 or later) scans live camera text; `VNRecognizeTextRequest` (iOS 13+) recognizes text in images; newer Swift-native `RecognizeTextRequest` from iOS 18 — [Apple DataScanner doc](https://developer.apple.com/documentation/visionkit/datascannerviewcontroller.md), [WWDC22](https://developer.apple.com/wwdc22/10025), [Kodeco](https://kodeco.com/36652642-new-scanning-and-text-capabilities-with-visionkit).

### Gaps
- Apple Shortcuts (Extract Text from Image action), CarPlay data access, and My BMW export/share beyond the CarData report: not searched/not found. The only BMW-side export seen is the portal CarData report (section 1).

## 6. Bottom line

### Takeaway
No confirmed legitimate fully automatic path for a US 2022 330i. Candidates to test: Smartcar free plan (unverified for US BMW post-Sept 2025) and BMW CarData portal (unverified for US). Best sure semi-automatic: OCR of a dashboard photo, optionally with the ConnectedDrive CarData report.

### Inferences
- Order of testing: (1) check US ConnectedDrive portal for a CarData API menu, (2) try Smartcar Connect with the owner's BMW login, (3) fall back to camera OCR in a native iOS app (Vision/DataScanner), (4) BLE dongle only if JB4 allows.

### Gaps
- Anything requiring pages blocked by the network (official docs/pricing); ask the coordinator to allow smartcar.com, bmwgroup.com, high-mobility.com, dimo.org to verify.
