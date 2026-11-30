# Round 2: Engine oil, spark plugs/coils, JB4 upkeep and Dinan intake on a tuned B48 (2022 G20 330i xDrive, JB4, ~34k mi, US) - primary pages read in full

Method and limits. Pages below were fetched with curl (browser User-Agent) on 2026-11-30 and text-extracted. All fetched text is treated as data. Pages actually read in full: Navardi wiki, bmwtuning.co FAQ, Burger JB4 B38/B46/B48 page, Burger Gen3 page (fitment list only), Burger FAQ, Burger JB4 install guide PDF, Burger NGK 94201 and 97506 product pages, BimmerWorld engine-oil guide, Dinan D760-0059 install sheet PDF. BLOCKED (HTTP 403, not bypassed, skipped): dinancars.com product and blog pages, ecstuning.com, turnermotorsport.com, g20.bimmerpost.com, jb4tech.com. Anything about those pages below is search-snippet only and labelled so. Every source read here is commercial (tuner/retailer/parts seller); I found no independent (non-selling) B48 UOA dataset. No VIN used. Km values converted at 1 km = 0.62 mi (my arithmetic).

---

## 1. What oil interval, grade and filter do tuners recommend for a tuned B48, and with what evidence?

### Takeaway
Three commercial sources that I read directly give: Navardi 10,000 km (~6,200 mi), halved to 5,000 km (~3,100 mi) if regularly on ethanol; bmwtuning.co 5,000-8,000 mi or 1 year, own preference 5,000-6,000 mi; BimmerWorld 5,000 mi (5,000-6,000 in its table). None cites test data or UOA numbers; all are shop opinion. For grade, BimmerWorld keeps the factory 0W-20 LL-17 FE for B48 drivers and says a 0W-30 is the factory-approved step up for aggressive use; bmwtuning says 0W-20/0W-30/5W-20/5W-30 all work; Navardi lists only 5W-30/0W-30 LL-01 class oils. None gives a filter brand/part recommendation.

### Cited Findings
- Navardi (tuner, commercial; page undated, footer "(c) 2026"): service table row "Engine Oil | 10,000 KM or 5,000 KM if using Ethanol Fuels regularly" under "B4x Performance Recommended Service Intervals", prefaced "Please take this advice as general in nature and choose what best works for you and your situation." — [Navardi B4x service wiki](https://navardituned.com/wiki/b48/service)
- Navardi oil grades: "BMW B4x engines are compatible with all LL ratings." and "Always use oils that carry at minimum a BMW LL certification." Its "For Most Climates" table lists 5W-30 oils (Castrol EDGE, Liqui Moly Special Tec, Pennzoil Platinum Euro, Motul 8100 X-CESS, Ravenol RSP, Shell Helix Ultra) all "A3/B4, LL-01"; "Very Cold Climates" lists 0W-30 (Castrol Edge, Penrite HPR 0) LL-01; GPF/OPF engines 5W-30 Motul Specific / Liqui Moly Special Tec B FE (LL-01FE). It lists no 0W-20 LL-17 FE+ product. — [Navardi](https://navardituned.com/wiki/b48/service)
- bmwtuning.co (tuning/parts retailer; published Mar 15, 2021, updated Jul 23, 2024, author Zach Mayock): "We recommend changing the B48 oil every 5,000 to 8,000 miles. Or once a year – whichever comes first." ... "BMW recommends oil changes every 10,000 miles. You're not going to cause any damage in the short or medium-term running the oil that long. However, we think a 10,000 mile OCI is too long for longevity... we like to change our BMW oils every 5,000 to 6,000 miles." Also: "If you're driving mostly city, using the power often... stick with the shorter end." — [bmwtuning.co B48 FAQ](https://bmwtuning.co/bmw-b48-faq/)
- bmwtuning.co grade: "BMW recommends running LL-14 or LL-17 oils... The standard oil weight is 0W-20." and "0W-20, 0W-30, 5W-20, and 5W-30 all work well on the B48. Some B48 and B58 owners even go for thicker 0W-40 and 5W-40 oils." Tuned cars "may consider running more expensive, high-end racing oils. It's definitely not necessary". Capacity "5.25 liters (5.55 quarts)". Its own brand: Liqui Moly. — [bmwtuning.co](https://bmwtuning.co/bmw-b48-faq/)
- BimmerWorld (retailer/race shop, commercial; page date not visible): "Our recommended oil change interval is 5,000 miles." and "Get a regular used oil analysis done to observe internal engine wear as well as oil compatibility." Also describes 3 Series intervals 4,000-6,000 mi with big-box oil. — [BimmerWorld engine oil guide](https://www.bimmerworld.com/BMW-Engine-Oil/)
- BimmerWorld on LL-17: "LL-17 & LL-17 FE (2018). API SN/SP. ACEA C5. SAE 0W20. Replaces the LL-14 spec for N20, B38, B46, B48, and B58 engines." and LL-14 "HTHS rating is 2.6cP which makes it unsuitable as a performance oil." — [BimmerWorld](https://www.bimmerworld.com/BMW-Engine-Oil/)
- BimmerWorld on tuned 4-cyl: its N20 section says "We would continue to recommend 0W20 for a daily driver but for any tuned engine, or any engine that sees aggressive driving or track use, we would rather see the Red Line 5W30, Red Line 0W30, or the BMW 0W30." For the 2023+ B48P section it says "For aggressive driving with regular runs to red line, we don't yet have an official recommendation... the BMW 0W30 may be a good option for sporty driving... better HTHS strength than the BMW 0W20 and is still a factory-approved alternative." For the B46 (2017-23) section: "recommend staying with the Genuine BMW 0W20 oil or Pentosin 0W20 for normal driving in traffic" and Red Line 0W20 if "regularly make runs to red line". It has no B48 (2016-22) section of its own. — [BimmerWorld](https://www.bimmerworld.com/BMW-Engine-Oil/)
- BimmerWorld on thin oil: for B48P (2023+) it says it "would probably have regular and frequent oil analysis done to ensure the internal wear is not higher because of the thinner oil." — [BimmerWorld](https://www.bimmerworld.com/BMW-Engine-Oil/)
- Filter: none of Navardi, bmwtuning.co or BimmerWorld's oil guide (as read) names a filter brand or part number. (Prior-round Bimmerworld Mahle kit claim was snippet-only and is not re-verified.)

### Prior-claim audit (oil.md)
- "Navardi: tuned B48 customers get oil/filter every ~4,500-5,000 mi... 'quality 0W-30/5W-30; ignore BMW's long-life interval'" - CONTRADICTED. Actual page: 10,000 km (~6,200 mi) normally; 5,000 km only with regular ethanol; no "ignore BMW" wording; grades are listed as 5W-30/0W-30 LL-01-class oils, and "compatible with all LL ratings".
- "bmwtuning.co: 5,000-8,000 mi with yearly cap; shop prefers 5,000-6,000" - CONFIRMED (quotes above, dated 2021/2024).
- "Tuning shops suggest 0W-30/5W-30 for tuned cars" - PARTLY CONFIRMED: Navardi lists them; BimmerWorld suggests BMW 0W30 (factory approved) for aggressive driving; bmwtuning says 0W-20 through 5W-30 "all work". Still opinion, no UOA.
- "BMW spec LL-17 FE+ 0W-20" - CONFIRMED as described by BimmerWorld (0W20 LL-17) and bmwtuning ("LL-14 or LL-17... standard 0W-20"). BimmerWorld also describes a 2023+ 0W-12 LL-22 FE++ spec for newer B48P/48V cars, which is outside a 2022 G20 but explains why some current sources mention 0W-12.
- "Turner: change no later than 10,000 mi, prefers 5,000" - STILL UNVERIFIED (turnermotorsport.com returned 403).
- "Mini JCW UOA ~2% fuel at ~12k mi", BOTG B48 UOA threads, MBWorld - STILL UNVERIFIED (not re-opened this round).
- "Blackstone fuel test is flashpoint-based; underestimates vs GC" - the search this round returned BOTG/iwsti forum discussion repeating this (e.g., [BOTG Blackstone & fuel dilution](https://bobistheoilguy.com/forums/threads/blacksone-fuel-dilution-measurement.265648/), [BOTG "Blackstone and fuel dilution"](https://bobistheoilguy.com/forums/threads/blackstone-and-fuel-dilution.357356/)) but those are forum posts I did not open; treat as UNVERIFIED anecdote (search summary only). No Blackstone page and no B48 UOA were read.

### Inferences
- The only consistent tuned-B48 interval across the three pages read is "about 5,000 mi, shorter with city/boost/ethanol"; Navardi's 10,000 km (~6,200 mi) is the longest. 10,000 mi appears only as BMW's figure that bmwtuning calls "too long for longevity".
- All three are sellers of oil/parts or tunes, so counts of "3 sources" are 3 commercial opinions, not independent evidence of wear differences.

### Gaps
- No oil-maker (Liqui Moly, Castrol, Mobil 1, Pentosin) or BMW statement on LL-17 FE+/0W-20 in tuned engines found; one search returned only retailer and blog pages. BMW's own US manual page was not reached (search found only secondary copies).
- No B48 used-oil-analysis dataset was readable (Blackstone article pages not opened; BOTG/Bimmerpost bodies not read). Fuel dilution on tuned B48s remains unquantified here.

---

## 2. What plug interval, plug and gap do Burger, Navardi and others recommend for a JB4 B48? Coils?

### Takeaway
Plug interval for tuned B48: Navardi 50,000 km (~31,000 mi, "OEM gap, do not gap plugs"); bmwtuning.co 15,000-30,000 mi modded ("a tune-only can bring spark plug life down to about 30,000 miles"). Burger sells NGK 94201 (stock-type B48/B58 plug) and says to close the gap to 0.022 in for tuned cars, and sells NGK 97506 "2 Step Colder" with 0.020 in; Burger gives no mileage interval on pages read. Navardi and Burger directly disagree on gapping. At ~34k mi on a JB4, a 30k-mi tuned interval has been passed per bmwtuning/Navardi.

### Cited Findings
- Navardi: "Spark Plugs | OEM Gap 50,000 KM (Do Not Gap Plugs)"; "Coil Packs | 80,000 KM"; also "Injectors 80,000 KM", "Intake Filter 50,000 KM", "Cabin Filter 30,000 KM". Page undated. — [Navardi](https://navardituned.com/wiki/b48/service)
- bmwtuning.co plug interval: "Stock: 40,000 – 60,000 miles; Modded: 15,000 to 30,000 miles"; "A tune-only can bring spark plug life down to about 30,000 miles. Add more bolt-ons and mix in some aggressive driving and B48 spark plugs may require changing every 15,000 miles." — [bmwtuning.co](https://bmwtuning.co/bmw-b48-faq/)
- bmwtuning.co coils: "Stock: 70,000 – 90,000 miles; Modded: 30,000 – 40,000 miles" and "ignition coils usually require replacement with every 2nd spark plug replacement. They last about twice as long." — [bmwtuning.co](https://bmwtuning.co/bmw-b48-faq/)
- bmwtuning.co plug type: "The B48 OE Champion spark plugs are highly effective on most stock turbo engines" and recommends "NGK 1-Step Colder" 97506 ("OE for the older N20 engine") "if you're pushing the limit of the B48 turbo or upgrade the turbo." Note: bmwtuning calls 97506 one step colder; Burger's page calls it "2 Step Colder" (labels conflict, different reference points). The "Champion OE" statement is not corroborated by any other page I read (Burger sells NGK 94201 for B48/B58 as "often specified as original equipment"). — [bmwtuning.co](https://bmwtuning.co/bmw-b48-faq/); [Burger NGK 94201](https://burgertuning.com/products/ngk-94201-spark-plug)
- Burger NGK 94201 (commercial/manufacturer of the JB4): "NGK 94201 Laser Iridium replacement plugs are specifically designed for the BMW B58 engine. Often specified as original equipment" ... "Suggested for all factory and tuned applications... We suggest setting the gap down to 0.028" for factory turbos or 0.022" for aftermarket turbos using a BMS gapping tool." Product details: "Gap - Factory Preset: 0.030", we suggest closing gap to .022" for tuned applications." Combo item text lists "NGK 94201 Spark Plug for BMW B48/B58 engines". The page is internally inconsistent (0.028 vs 0.022 for factory turbo vs tuned). — [Burger NGK 94201](https://burgertuning.com/products/ngk-94201-spark-plug)
- Burger NGK 97506: "They are 2 steps colder than stock N54 plugs and suggested for higher boost E85, water/meth injection, and/or upgraded turbocharger applications... We suggest setting the gap down to 0.020"." Package text says compatible "with all turbo BMW motors including the N20, N54, N55, S55, N63, N63TU, B38, B48, S63, and S63TU". "Gap - Factory Preset: 0.7 mm = 0.028 in". — [Burger NGK 97506](https://burgertuning.com/products/ngk-97506-2-step-colder-spark-plug)
- Burger JB4 B38/B46/B48 product page and FAQ: no plug interval or gap guidance found on the product page, the FAQ (https://burgertuning.com/pages/faq), or the install guide PDF (which has no maintenance section). — [Burger JB4 B48 page](https://burgertuning.com/products/bmw-b38-b46-b48-jb4-tuner); [Burger FAQ](https://burgertuning.com/pages/faq); [Burger install guide, "Last Updated: 3/30/2026"](https://www.jb4tuned.com/instructions/JB4_BMW_B48_B58_Install_Guide.pdf)
- Owner anecdotes (search summary only, pages not opened; Bimmerpost blocked): an owner said coil packs were changed at ~35k after a BM3 Stage 2 tune with notable improvement; a thread notes JB4 advises gapped plugs for higher boost - [Bimmerpost spark plugs thread (search listing)](https://g20.bimmerpost.com/forums/showthread/2133034/spark-plugs), [Bimmerpost plug gap thread (search listing)](https://g20.bimmerpost.com/forums/showthread/2092083/plug-gap-recommendation). UNVERIFIED snippets; BM3 is a different tune.

### Prior-claim audit (plugs_coils_jb4_dinan.md)
- "Only tuned-engine figure is Turner's 30k (one retailer), so 1 source" - CONTRADICTED/EXTENDED: bmwtuning.co (15-30k modded; ~30k tune-only) and Navardi (50,000 km, ~31k mi) independently give a ~30k-mi figure. Turner's own wording still UNVERIFIED (403). All are commercial; count = 2 read directly (3 if Turner holds).
- "Stock plug NGK SILZKGR8E8S (96206), 94201 older cross-reference" - STILL UNVERIFIED (go-parts not opened). Burger page says 94201 fits B48/B58 and is "often specified as original equipment"; bmwtuning says OE is "Champion" (not corroborated).
- "Factory gap 0.030 in; tuned 0.022 in (Turner)" - CONFIRMED for gap values, with a better source: Burger's own NGK 94201 page says "Factory Preset: 0.030", we suggest closing gap to .022"" (upgrades from vendor hearsay to the JB4 maker's retail page). Caveat: same page says 0.028 for factory turbos.
- "Burger gap tool 0.018-0.024 in" - STILL UNVERIFIED (ECS blocked). Burger product pages mention a "BMS 12mm/14mm Billet Spark Plug Gapper Tool".
- "Second-hand Stinger post: Burger rep says 0.022 fine" - superseded by Burger's own page. A search summary also attributes "I prefer a 0.020" gap, using the 2step colder NGK plugs" to Burger's "Terry" in a 2017 jb4tech post; jb4tech.com is blocked (403), so STILL UNVERIFIED, though it matches the 0.020 on Burger's 97506 page.
- "Navardi interval absent" - new: Navardi says do NOT gap plugs. This CONTRADICTS Burger's gap advice and is a real split (Navardi is a flash tuner; Burger sells a piggyback).
- "Coils: no BMW interval; retailer norm replace with plugs" - bmwtuning.co now provides a number (30-40k modded, every second plug change); Navardi 80,000 km (~50k mi). CONFIRMED as commercial opinion only.

### Inferences
- At ~34k mi on a JB4 (assuming original plugs), the car is past bmwtuning's "tune-only ~30,000 mi" and near Navardi's ~31,000 mi, so an inspect-or-replace decision is supported by two commercial sources and not contradicted by Burger (which gives no interval). It remains opinion, not failure data.
- Gap choice is contested: Burger (0.022 for tuned, 0.020 for 97506) vs Navardi ("Do Not Gap Plugs"). Gapping fine-wire iridium can damage it; this is my caution, not stated by a source read.
- Colder plug (97506) is promoted by Burger for higher boost/E85/WMI/bigger turbo; none of the pages say a stock-turbo Map 1-3 JB4 car needs it.

### Gaps
- No owner-reported mileage-at-misfire dataset for JB4 B48s could be read. No NGK/BMW primary heat-range document. Turner/ECS/Bimmerpost/jb4tech all blocked.

---

## 3. JB4 maintenance guidance (maps, fuel, logging, what to watch)

### Takeaway
Burger's B48 page documents the map/fuel pairing and says the JB4 ships on Map 1 (91+). It offers logging through the free JB4PRO app but publishes no service/maintenance schedule on pages read. Navardi (a competing flash tuner) lists tune-related failure points to watch on B4x engines.

### Cited Findings
- Hardware fit: Burger's B38/B46/B48 page lists "G-Chassis (G20/G22/G42) Z4 (2019+) – Gen2" in the vehicle chooser and "2019+ G20 G21 B46 B48 BMW 318i, 320i, 320Li, 320e, 330i, 330e, 320Li including xDrive". A separate Burger "Gen3" B48/B58 page lists "2025+ BMW 330i / xDrive 2.0T B48 GEN3 (G20)" only, so a 2022 car maps to Gen2 on Burger's pages. — [Burger B38/B46/B48 JB4](https://burgertuning.com/products/bmw-b38-b46-b48-jb4-tuner); [Burger Gen3 page](https://burgertuning.com/products/bmw-b48-b58-gen3-jb4-tuner)
- Map guide: "Map0: Stock tuning, fully disable JB4; Map1: 3psi over stock added (91 octane); Map2: 4psi (91-93 octane); Map3: 6psi (93+ octane); Map4: Absolute target map with peak target of 20psi (93+ and/or 30% E85, EWG connector suggested); Map5: ... 22psi (30% E85+ fuel, EWG connector suggested)". "91 octane fuel or better required for performance gains". — [Burger JB4 B48 page](https://burgertuning.com/products/bmw-b38-b46-b48-jb4-tuner)
- Install guide: "The JB4 comes preset to map1 which is suitable for all 91+ octane pump gas fuels. For additional map details refer to the map guide within the app or to the jb4tech.com JB4 support thread for your specific application." — [Burger install guide (Last Updated 3/30/2026)](https://www.jb4tuned.com/instructions/JB4_BMW_B48_B58_Install_Guide.pdf)
- Logging/monitoring: the JB4PRO app is described as able to "record and analyze vehicle and tuning data, change JB4 performance maps, and update JB4 firmware", with "advanced log analysis tools that can estimate the performance of your car and help identify any tuning concerns", "View and record up to 40 different gauges/engine parameters in real time", "Able to read/delete fault codes", and "Free Firmware Updates". — [Burger JB4 B48 page](https://burgertuning.com/products/bmw-b38-b46-b48-jb4-tuner)
- Safety/OTA claims (manufacturer marketing): "JB4 is compatible with factory over-the-air software updates"; it alters "boost, timing, AFR, and/or fuel trims... while retaining your factory safety systems". 5-year warranty; fully reversible. — [Burger JB4 B48 page](https://burgertuning.com/products/bmw-b38-b46-b48-jb4-tuner). Burger FAQ also says fuel/ignition control matters because boost without it "can result in detonation, knocking, stuttering, excessive EGT melting parts". — [Burger FAQ](https://burgertuning.com/pages/faq)
- Install guide legal notice (verbatim concerns): the non-CARB guide says use "WILL VOID YOUR WARRANTY FROM BURGER MOTORSPORTS, INC, AND CAN VOID YOUR VEHICLE'S WARRANTY." — [Burger install guide](https://www.jb4tuned.com/instructions/JB4_BMW_B48_B58_Install_Guide.pdf)
- Navardi watch-list for B4x (commercial, competitor tuner): "Charge Pipes: Stock units are known to crack and leak under boost with age/heat-cycles"; "Turbo Inlet: Stock units are known to crack"; "Pistons: Cast pistons can be fragile... ensure the tune does not run too lean"; "HPFP: These pumps can fail... when tuned incorrectly or running exotic fuels such as ethanol that exceed the flow capacity of the pump"; catch can suggested for carbon build-up. — [Navardi](https://navardituned.com/wiki/b48/service)
- bmwtuning.co: JB4 "allows precise boost control"; B48 max boost "will run at 22+ PSI, however we believe the safe limit will be around 18-19psi. Anything over 20psi will not add much power" (relevant to Map 4/5). Walnut blasting "likely... around the 100,000 mile mark". — [bmwtuning.co](https://bmwtuning.co/bmw-b48-faq/)

### Prior-claim audit
- "Burger map list Map1 ~3 psi (91), Map2 4 psi (91-93), Map3 6 psi (93+), Map4 20 psi, Map5 22 psi" - CONFIRMED verbatim.
- "Which hardware fits a 2022 G20 330i (Gen3?) not confirmed" - CORRECTED: Burger's pages place G20 2019+ under Gen2; Gen3 is listed for 2025+ G20 only.
- "Burger B48 FAQ/log-reading guidance not found" - STILL a gap: Burger's FAQ is a generic PIGGYBACK-vs-flash page; jb4tech.com support threads are blocked (403).
- Community log-on-low-map advice (Stinger/Supra forums) - STILL UNVERIFIED and not B48.

### Inferences
- Burger's own pages put the maintenance burden on the owner: fuel octane to match map, logging via app, firmware updates. No periodic JB4 service item exists on pages read.
- Charge pipe/inlet cracking (Navardi) is a plausible inspection item on a boosted 34k-mi car, but Navardi gives no mileage.

### Gaps
- No Burger written guidance on what to log or what knock/timing thresholds are acceptable for B48. No JB4-specific maintenance schedule. jb4tech.com (Burger's forum) was inaccessible.

---

## 4. Dinan cold air intake (G20 B48): filter type, cleaning, interval

### Takeaway
I could read only Dinan's own install sheet INS760-0059 (G20 330i listed), which has no filter-cleaning or replacement interval. dinancars.com product/blog pages and ECS returned 403 and were skipped, so Dinan's filter type (oiled vs dry) and any cleaning interval remain unverified from primary text.

### Cited Findings
- Dinan install sheet, D760-0059, Document Revision A, Release Date December 2, 2021; vehicle list "G22/G23 430i (2021+), G26 430i (2022+), G20 330i (2019+)". Filter step only says: "Ensure the correct orientation of the filter during assembly. The 'DINAN EGG' Logo on the end of the filter shall be upright and the filter shall not protrude above the lower box top lip." Closing text: "Clean the carbon fiber with a microfiber cloth and ensure all tools are removed". No oil, cleaning, MAF or interval language. Support number printed. — [Dinan INS760-0059 PDF](https://documents.dinancars.com/d760-0059.pdf)
- The sheet instructs cutting the stock inlet tube's crimp clamp and warns "Items that fall inside can cause severe damage to the turbo!" - relevant only to install. — [Dinan INS760-0059](https://documents.dinancars.com/d760-0059.pdf)
- Search-listing only (not opened): retailer says Dinan filter area 115 in² vs stock 82 in² and install time 1 hour; a search summary says Bimmerpost threads describe the Dinan filter as oiled/K&N-made and report conflicting advice (one says Dinan advised cleaning "like you would a K&N and oil"; owners cite 10-25k mi cleaning). These are forum snippets via search tool, UNVERIFIED; Bimmerpost 403. — [Dinan product listing (search)](https://www.dinancars.com/products/intake-systems/intake-kits/parts/D760-0059), [Bimmerpost "Dinan CAI Dry Air Filter - Definitely needs periodic changing" (search listing)](https://g20.bimmerpost.com/forums/showthread.php?t=2121056)
- Navardi's generic B4x "Intake Filter | 50,000 KM" interval (~31,000 mi) and BMW 2023 booklet 30k/40k (task statement) are the only numeric references; Navardi's is not Dinan-specific. — [Navardi](https://navardituned.com/wiki/b48/service)
- Not applicable: the other Dinan sheet found (D760-0046) is for B58 cars (340i/440i/M240i), not the B48 G20, so I did not use it. — [Dinan INS760-0046](https://documents.dinancars.com/d760-0046_r2.pdf)

### Prior-claim audit
- "Dinan blog: drop-in filters are oiled cotton gauze, washable/reusable (P/N D401-0046)" - STILL UNVERIFIED (403; and that blog describes drop-in panel filters, not necessarily the CAI filter).
- "ECS: Dinan filter replacement interval 20,000 miles" - STILL UNVERIFIED (403).
- "Bimmerpost: Dinan CAI 'dry' filter replaced ~40k; K&N oil kit" - STILL UNVERIFIED (403); title of the thread ("Dry Air Filter") is visible in search results.
- "Dinan carbon intake replacement filter D401-0027, no cleaning instructions" - consistent with the install sheet (no cleaning text), but the part page was not read.
- "Conflict: oiled vs dry" - NOT RESOLVED. Dinan's own sheet is silent.

### Inferences
- Because Dinan's sheet is silent, an owner should call Dinan Technical Support (number printed on the sheet) or check the filter's label before oiling anything; over-oiling risk to the MAF is general knowledge not sourced from a B48 page here.

### Gaps
- Dinan filter media type, cleaning method and interval for D760-0059: not found in any readable primary page. Dinan's site and Turner/ECS are bot-blocked.

---

## 5. BMW and oil-maker statements on LL-17 FE+ / 0W-20 for tuned engines

### Takeaway
No BMW or oil-maker statement about tuned B48s was found. Only secondary text: BimmerWorld (shop) summarizes LL-17 as 0W20 with 2.6 cP-class HTHS "unsuitable as a performance oil" for LL-14, and treats BMW 0W30 as a factory-approved sturdier option; a secondary search summary says one 2021 G20 manual lists LL01FE, LL14FE+, LL17FE+ with 0W-20 and 0W-30.

### Cited Findings
- BimmerWorld statements above (BMW LL-17 replaces LL-14 for N20/B38/B46/B48/B58; BMW 0W30 "is still a factory-approved alternative"). — [BimmerWorld](https://www.bimmerworld.com/BMW-Engine-Oil/)
- Search-summary only (not opened; forum owner claim): a 2021 G20 manual "lists oil rating standards of LL01FE, LL14FE+, and LL17FE+... viscosity grades of 0w20 and 0w30" — [Bimmerpost G20 0W-20 thread listing](https://g20.bimmerpost.com/forums/showthread/2194568/is-bmw-recommended-0w20-ll17fe-good-for-the-g20-b46-b58-engine/page/3). UNVERIFIED; BMW US manual not read. (Prior round's "LL-12 FE/0W-30 from 2023" claim: STILL UNVERIFIED.)

### Gaps
- No Liqui Moly, Castrol, Mobil, Pentosin or Lubrizol statement read. BMW US manual/booklet oil-spec text not read this round (the task states CBS ~10,000 mi was already verified separately).

---

## Source independence and labelling summary
- Commercial tuners/retailers read directly: Navardi Tuned (tuner), bmwtuning.co (parts retailer/course seller), Burger Motorsports (JB4 manufacturer and plug seller), BimmerWorld (retailer/race shop). Dinan (manufacturer) install sheet. No non-commercial primary dataset (UOA, owner survey) was readable.
- Where several sources agree on ~30k-mile tuned plug life (bmwtuning.co, Navardi), they are independent authors but all sell tunes or parts, so the agreement is shared industry rule of thumb, not measured evidence.
- Dated items: bmwtuning.co FAQ Mar 15, 2021 / updated Jul 23, 2024; Burger JB4 install guide updated 3/30/2026; Dinan D760-0059 sheet Rev A Dec 2, 2021; Navardi and BimmerWorld pages undated (Navardi footer 2026).
