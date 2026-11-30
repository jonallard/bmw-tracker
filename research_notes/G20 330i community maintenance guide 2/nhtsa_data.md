# NHTSA public data for the G20 BMW 330i / 330i xDrive (B48), model years 2019-2024

Research date: 2026-11-30. Method: NHTSA public JSON APIs and static.nhtsa.gov PDFs fetched with curl, PDFs converted with pdftotext and read. Complaint and recall counts are as returned on 2026-11-30 and will change. No VIN was used. Complaint texts are unverified owner statements. Complaint VINs in the NHTSA records were not copied; only the 3-character prefix was counted.

## Which model-name spelling NHTSA uses, and what the endpoints return

### Takeaway
Recalls work with model "330i" (case-insensitive: "330I" gives identical results). Complaints do NOT work with "330i" or "330I"; they only work with "3 SERIES" for MY2019-2022 and "3 SERIES SEDAN" for MY2023-2025, and the records inside are labelled product model "330I".

### Cited Findings
- Recalls for "330i"/"330I": MY2019 9, MY2020 11, MY2021 7, MY2022 3, MY2023 2, MY2024 2 campaign records; "3 SERIES" returns recalls only for MY2023 (23V821000). [recalls API, 330i MY2022](https://api.nhtsa.gov/recalls/recallsByVehicle?make=BMW&model=330i&modelYear=2022), [3 SERIES MY2023](https://api.nhtsa.gov/recalls/recallsByVehicle?make=BMW&model=3%20SERIES&modelYear=2023)
- Complaints with model "330i"/"330I" return count 0 for every year 2019-2024. "3 SERIES" returns 42 (MY2019), 54 (2020), 34 (2021), 8 (2022), 0 (2023), 0 (2024). [complaints API, 3 SERIES MY2021](https://api.nhtsa.gov/complaints/complaintsByVehicle?make=BMW&model=3%20SERIES&modelYear=2021)
- For MY2023, 2024, 2025 the complaint query that works is "3 SERIES SEDAN" (14, 13, 6 records). [MY2023](https://api.nhtsa.gov/complaints/complaintsByVehicle?make=BMW&model=3%20SERIES%20SEDAN&modelYear=2023)
- Inside those results the products are mixed: 330I, 330E (plug-in hybrid), and (MY2023-24) 340I/M340I. I kept only products labelled "330I". Counts of 330I complaints: MY2019 42, 2020 54, 2021 30, 2022 6, 2023 4, 2024 7, 2025 6 (149 total). The 330E records (MY2021 4, 2022 2, 2023 7, 2024 4) were excluded. M340i has its own model name "M340I" (B58 engine, excluded). Same sources as above.
- M340i, 430i recall records overlap with 330i campaigns; I only counted campaigns that name 330i in the text.

### Inferences
- MY2022 shows only 6 complaints and MY2023 only 4 versus 54 for MY2020; that reflects fewer years of exposure, mileage and filing habits, not a quality ranking. 2023 count includes one record whose text says "2023 BMW 525i" (ODI 11703295), so it is mislabelled.

### Gaps
- NHTSA's own website vehicle search might aggregate under different names; I did not use the website, only the API.
- Whether "2022 330i xDrive" is separated from "330i" in NHTSA data: it is not; xDrive and rear-drive are the same model name.

## (1) Recalls for G20 330i, MY2019-2024

### Takeaway
There are 17 distinct recall campaigns naming the 330i for MY2019-2024 in the NHTSA API. Only two touch the powertrain mechanically for this car (19V-732 engine counterbalance shaft; 22V-070 transmission mechatronics, plus 23V-821 mechatronics on 2023 xDrive). Two recent starter recalls (25V-636, 26V-056) are the most active and generate most 2025-26 complaints. No recall in this data concerns the water pump, thermostat, oil filter housing, coolant expansion tank, transfer case or charge pipe on the G20 330i. VIN-level applicability must be checked by the owner at NHTSA.

### Cited Findings
Table of every campaign (dates are NHTSA "report received" dates; model-year coverage is as stated in the NHTSA summary; "units" is the campaign-wide population in the API, all models, not 330i only):

| Campaign | Date | Component | Defect and remedy (plain language) | Coverage as stated | Remedy status as stated |
|---|---|---|---|---|---|
| 19V-352 | 2019-05-09 | Air bags, knee | Knee air bags may be badly folded; dealers replace knee air bag modules. | 2019-2020 230i, M240i, 430i, 440i, M4, M2 and "2019 330i xDrive Sportswagon" (only the Sportswagon is named for the 330i; it appears in the 330i API results, so a sedan is probably not covered; check by VIN). | Remedy available (began 2019-07-08). |
| 19V-684 | 2019-09-28 | Rear camera | Camera/display setting can leave rear image invisible (FMVSS 111); software update. | 2018-2020 many models incl. 330i, 330i xDrive, M340i. | Remedy available (began 2019-11-08). |
| 19V-732 | 2019-10-15 | Engine | Counterbalance shaft needle roller bearings may be wrongly installed, shaft may loosen, severe engine damage; dealers replace the engine. 217 units. | "certain 2019-2020 330i, 330i xDrive, and 2019 Z4". | Remedy available (began 2019-12-13). |
| 19V-755 | 2019-10-23 | Trunk lid | Interior trunk release cable may be improperly installed (FMVSS 401); inspect/fix cable. | 2020 330i, 330i xDrive, M340i. | Remedy available (began 2019-12-13). |
| 19V-850 | 2019-11-27 | Headlights | Headlight control units may fail, losing one or both headlights; replace units. | 2020 330i, 330i xDrive, Z4, Supra. | Expected to begin 2020-01-17. |
| 19V-912 | 2019-12-20 | Seat belts, rear | Outboard rear seat belt pretensioners may not lock; replace rear belts. | 2019-2020 330i, 330i xDrive. | Expected to begin 2020-02-10. |
| 20V-164 | 2020-03-19 | Seat belts, front buckle | Buckle sensors may misread belted occupant as unbelted, affecting air bag/pretensioner; inspect/replace buckles. | 2020 330i, 330i xDrive, M340i, X3/X4/8 Series. | Remedy available (began 2020-05-18). |
| 20V-355 | 2020-06-15 | Steering tie rod | Steering gear tie rod may be damaged/fracture in heat and rough roads; replace tie rods. | 2019-2020 330i xDrive, M340i, M340i xDrive, others (text names 330i xDrive, not 330i RWD). | Remedy available (began 2020-08-14). |
| 21V-096 | 2021-02-19 | Rear camera | Rearview image partly obscured or screen not lit (FMVSS 111); software check/update. | 2019-2021 330i, 330i xDrive, M340i and many others. | Remedy available (began 2021-04-16). |
| 21V-298 | 2021-04-28 | Seat belts, front buckle | A bolt securing the seat belt assembly to the frame was not tightened to specification; inspect, replace if needed. | 2021 330i, 330i xDrive, M340i, M3, 330e xDrive. | Letters mailed 2021-06-25. |
| 21V-554 | 2021-07-21 | Seat belts | Passenger seat belt retractor may stop locking early (FMVSS 208); inspect/replace retractors. | 2021 330i, 330i xDrive, M340i and many others. | Letters mailed 2021-09-03. |
| 22V-070 | 2022-02-09 | Automatic transmission | Mechatronics unit inside the transmission may be assembled improperly, internal leak, rollaway risk; replace mechatronics. NHTSA text: "All of the vehicle population for this recall have been repaired." 4 units campaign-wide. | "certain 2022 330i, 530i, X3 xDrive30i, X4 xDrive30i". BMW bulletin SIB 24 01 22: G20 built Aug 3 - Dec 14 2021 (MY2022). | Complete per NHTSA text (all repaired). |
| 23V-118 | 2023-02-23 | Body control module software | Replacement ECU may have wrong programming so automatic door locking does not lock; software update. | 2023 330i, 330i xDrive, M340i, 330e and others. | Letters mailed 2023-04-10. |
| 23V-211 | 2023-03-29 | Seats | Seat frame may not be welded properly to seat rails; replace seat frame and backrest. | 2019-2021 330i, 330i xDrive, M340i xDrive, X3/X4. | Letters mailed 2023-05-22. |
| 23V-584 | 2023-08-16 | Seat belt chime | Audio module software may not produce the seat belt warning chime (FMVSS 208); software update. 144 units. | 2019-2022 330i, 330i xDrive, M340i, 430i etc. | Letters mailed 2023-10-12. |
| 23V-770 | 2023-11-16 | Steering | Steering gear may not have been tightened properly and may loosen; replace steering gear. | 2024 230i, 330i, X3, X4. | Letters mailed 2024-01-11. |
| 23V-821 | 2023-12-06 | Transmission control module | Weld seam of the integrated transmission control unit cover may be faulty; transmission oil can leak into the control unit, seizure/sudden loss of drive power; replace mechatronics module and fluid as necessary. 552 units. | 2023 "3 Series Sedan (330i xDrive, M340i xDrive, M3)" and many others. BMW document: G20 built Jan 23 - Jun 15 2023. | Letters mailed 2024-01-26. |
| 25V-636 | 2025-09-23 | Starter relay | Starter relay may corrode, overheat, short circuit: fire risk. Owners told to park outside away from structures until remedy done; dealers replace starter. 199,674 units campaign-wide. | 2019-2021 330i (and Z4, 530i, X3, X4, 430i, 230i, Supra). BMW document: vehicles built Feb 7 2018 - Sep 7 2021 (G20 listed). | Owner letters mailed 2026-02-06; VINs searchable from 2025-11-14. NHTSA text gives no completion statement. Owner complaints Dec 2025-Apr 2026 say remedy not available (unverified). |
| 26V-056 | 2026-01-31 | Starter | Starter may overheat and catch fire due to wear on an internal solenoid component; dealers replace starter. 87,394 units campaign-wide. | 2021-2024 3 Series (and 2/4/5 Series, X3, X4, Z4, Supra). BMW document: vehicles built Nov 26 2020 - Dec 4 2023. | Letters mailed 2026-07-21; VINs searchable from 2026-03-24. Complaints (2026-04 and 2026-07) say parts unavailable (unverified). |

Sources: recall text from the NHTSA API [330i MY2019](https://api.nhtsa.gov/recalls/recallsByVehicle?make=BMW&model=330i&modelYear=2019), [MY2020](https://api.nhtsa.gov/recalls/recallsByVehicle?make=BMW&model=330i&modelYear=2020), [MY2021](https://api.nhtsa.gov/recalls/recallsByVehicle?make=BMW&model=330i&modelYear=2021), [MY2022](https://api.nhtsa.gov/recalls/recallsByVehicle?make=BMW&model=330i&modelYear=2022), [MY2023](https://api.nhtsa.gov/recalls/recallsByVehicle?make=BMW&model=330i&modelYear=2023), [MY2024](https://api.nhtsa.gov/recalls/recallsByVehicle?make=BMW&model=330i&modelYear=2024), [3 SERIES MY2023](https://api.nhtsa.gov/recalls/recallsByVehicle?make=BMW&model=3%20SERIES&modelYear=2023). Units and per-campaign rows: [25V636000](https://api.nhtsa.gov/recalls/campaignNumber?campaignNumber=25V636000), [26V056000](https://api.nhtsa.gov/recalls/campaignNumber?campaignNumber=26V056000), [19V732000](https://api.nhtsa.gov/recalls/campaignNumber?campaignNumber=19V732000), [22V070000](https://api.nhtsa.gov/recalls/campaignNumber?campaignNumber=22V070000), [23V821000](https://api.nhtsa.gov/recalls/campaignNumber?campaignNumber=23V821000), [23V584000](https://api.nhtsa.gov/recalls/campaignNumber?campaignNumber=23V584000). Build-date windows from BMW bulletins attached to the recalls: [22V070 SIB 24 01 22](https://static.nhtsa.gov/odi/rcl/2022/RCRIT-22V070-1856.pdf), [23V821 SIB](https://static.nhtsa.gov/odi/rcl/2023/RCRIT-23V821-9785.pdf), [25V636 SIB](https://static.nhtsa.gov/odi/rcl/2025/RCRIT-25V636-7824.pdf), [26V056 SIB](https://static.nhtsa.gov/odi/rcl/2026/RCRIT-26V056-1625.pdf).

Which could apply to a 2022 330i xDrive built in Mexico (plant not stated in any NHTSA recall text I read; VIN-level check required at https://www.nhtsa.gov/recalls):
- The NHTSA API lists exactly three campaigns under MY2022 330i: 22V-070 (transmission mechatronics; only G20 built Aug 3 - Dec 14 2021; NHTSA says all repaired), 23V-584 (seat belt chime software) and 26V-056 (starter, built Nov 26 2020 - Dec 4 2023). [330i MY2022](https://api.nhtsa.gov/recalls/recallsByVehicle?make=BMW&model=330i&modelYear=2022)
- 25V-636 lists 330i MY2019-2021 only in the API summary, but the BMW bulletin says the G20 population is built through Sep 7, 2021, and its summary names "2019-2022" for other lines; a 2022-model-year G20 built before Sep 7 2021 could be an edge case; check by VIN. [25V636 summary](https://api.nhtsa.gov/recalls/campaignNumber?campaignNumber=25V636000)
- Complaint records for the 2022-2025 330I show VINs starting "3MW", the BMW Mexico (San Luis Potosi) prefix by my own background knowledge (not sourced in NHTSA text); 2019-2020 records mix "WBA" (Germany) and "3MW". None of the recall texts I read restrict a campaign by plant. [complaints MY2022](https://api.nhtsa.gov/complaints/complaintsByVehicle?make=BMW&model=3%20SERIES&modelYear=2022)
- Recall remedy-complete status is not a field in the public API; only text. The owner must enter the VIN at NHTSA to see "unrepaired recall" status.

### Prior-note items checked in the recall data
- 19V-732: real, matches the note (counterbalance shaft, engine replacement). Covers 2019-2020 330i/330i xDrive only. [API](https://api.nhtsa.gov/recalls/campaignNumber?campaignNumber=19V732000)
- 24V-608: real, but it is a water pump electrical-connector fire recall on 2012-2018 models (X1, Z4, 328i, 528i, 228i, 428i, X3, X4, X5 40e, etc.). The G20 330i does not appear in it and it does not appear in any 330i recall query. Correction: do not apply to G20. [24V608000](https://api.nhtsa.gov/recalls/campaignNumber?campaignNumber=24V608000)

### Inferences
- Because the starter recalls cover most G20 330i built 2018-2023 (25V-636 and 26V-056), many owners get an open-recall letter and a possible long wait; complaint texts show this (below).

### Gaps
- Part 573 reports with full VIN ranges are not in the public text; the API gives no plant or VIN range. Remedy-available date for 25V-636 and 26V-056 is not in NHTSA text I read.
- Recall 24V-104 (integrated braking system) was mentioned by one complaint; it did not appear in the 330i API results, so I did not tabulate it.

## (2) Complaint counts by component, 330I (G20) complaints, MY2019-2025

### Takeaway
149 complaints (MY2019 42, 2020 54, 2021 30, 2022 6, 2023 4, 2024 7, 2025 6). Top components are Electrical System (48), Engine (38), Unknown/Other (29), Air Bags (15), Power Train (9). A complaint can list several components, so counts overlap. Cooling-system, oil-filter-housing and similar leaks are a small minority (roughly 8 mentioning coolant), and most are filed under component "ENGINE" or "POWER TRAIN". Many 2025-26 filings are about the starter recalls.

### Cited Findings
Top 10 components (complaints naming the component; by model year 2019/2020/2021/2022/2023/2024/2025). Source: [3 SERIES MY2019-2022](https://api.nhtsa.gov/complaints/complaintsByVehicle?make=BMW&model=3%20SERIES&modelYear=2020) and [3 SERIES SEDAN MY2023-2025](https://api.nhtsa.gov/complaints/complaintsByVehicle?make=BMW&model=3%20SERIES%20SEDAN&modelYear=2024), counted by me.
1. ELECTRICAL SYSTEM 48: 8/21/13/1/1/3/1
2. ENGINE 38: 9/19/8/0/0/1/1
3. UNKNOWN OR OTHER 29: 10/7/6/1/1/4/0
4. AIR BAGS 15: 4/5/4/0/0/1/1
5. POWER TRAIN 9: 5/1/1/1/0/1/0
6. LANE DEPARTURE 8: 2/3/2/0/0/1/0
7. FORWARD COLLISION AVOIDANCE 7: 2/2/3/0/0/0/0
8. SERVICE BRAKES 6: 2/0/1/0/1/0/2
9. EXTERIOR LIGHTING 5: 3/1/0/0/1/0/0
10. TIRES 5: 0/1/0/3/0/0/1 (the three 2022 tire complaints are from one family of similar texts filed the same day)
Other: ENGINE AND ENGINE COOLING 3 (2019, 2020, 2021), STEERING 4, STRUCTURE 4, SUSPENSION 3.

Flags in the 149 records: crash 13, fire 12, injuries 10 (total number of injuries), deaths 0. Many fire reports are parked-car fires in 2025-26, several tied by the owner to the starter recalls; cause is the owner's or dealer's statement, not verified.

Keyword hits in complaint text (counts of complaints, all years): coolant 8 (MY2019 3, 2020 4, 2021 1); filter housing 6 (2019 3, 2020 3) plus a 2021 "filter/coolant housing assembly"; water pump 1 (word appears in a fire report, not a pump failure); thermostat 1 (2019, "Heat Management Module (Coolant Pump/Thermostat assembly)"); oil leak 2 (2019); transmission 1 (a starter complaint, not a transmission fault); transfer case 1 (2019); shudder 2; misfire 0; spark plug 1 (listed among parts a shop replaced after overheating); charge pipe 0; battery 6 (mostly starter/electrical); brake 10 (mostly crash or unintended acceleration narratives); starter or cannot-start 19; mounts 5; stall/loss of power 14.

Representative quotes (unverified owner reports, NHTSA ODI numbers):
- Oil filter housing / heat management module, MY2019, ODI 11718383, filed 2026-02-17: "I am reporting a premature failure of two critical engine components: the Heat Management Module (Coolant Pump/Thermostat assembly) and the Oil Filter Housing. Despite the vehicle's low mileage (40,000 miles), the Heat Management Module began leaking coolant..."
- MY2020, ODI 11671613, filed 2025-07-07: "The Oil filter housing on my BMW 330i failed randomly while driving causing my vehicle to be depleted off coolant within seconds."
- MY2020, ODI 11639212, filed 2025-01-28: "Engine coolant leaking and took it to BMW dealer. Was advised that the issue was a oil filter housing gasket, heating control module and hose. Was advised by the Dealer that it was a common issue and happens all the time" (dealer remark as relayed by owner).
- MY2020, ODI 11362191, filed 2020-10-01: coolant low warning; dealer said heat management module defective and "COOLANT HAD LEAKED INTO THE OIL FIL[TER HOUSING]" (text cut by the tool; quoted prefix only).
- MY2021, ODI 11727123, filed 2026-03-25: "My check engine light came on stating my engine coolant was low. I took it to a shop and was told I needed to replace my filter/coolant housing assembly."
- MY2019, ODI 11642487, filed 2025-02-13: crack in oil filter housing after coolant leak; owner says BMW told them no recall existed.
- MY2019, ODI 11712263, filed 2026-01-20: recurring coolant leak, heater inoperative, repaired under warranty then recurred.
- MY2020, ODI 11663711, filed 2025-05-29: "the engine overheated and the vehicle stalled... 'Engine Compartment Overheating' was displayed."
- Active grille shutter (cooling-related), MY2020, ODI 11722294 (2026-03-05), 11565049, 11631731, 11575902: owners report failed active grille shutters with check-engine light.
- Transfer case / shudder, MY2019, ODI 11720158, filed 2026-02-24: "Vehicle shudders under acceleration no warning lights or errors. Changed transfer case oil and same problem continues."
- Shudder, MY2020, ODI 11610398 (2024-08-23): shudder with noise, independent mechanic found "the bearing and motor mount" needed replacing; owner linked it to 19V-732.
- Motor mounts, MY2021, ODI 11688864 (2025-09-22): "Motor mounts failed on 2021 G20 that only has 52k miles." Also ODI 11700913 (MY2021, 43,000 miles; quote for 3000 dollars). MY2020 ODI 11652612: "Motor mounts collapse." (5 mount complaints total.)
- Oil filter housing, MY2019, ODI 11671771 (2025-07-07): owner claims "These oil filter housings are known to break after four years or 60,000 miles" (an owner claim, not a measurement).
- Starter recall wait, MY2021, ODI 11736408: "25V-636 This has been unresolved for 6 months with no sign of a fix."
- Starter, MY2020, ODI 11743497 (2026-06-11): starter replaced under 26V056, then "Engine Cannot Start" message the next morning.
- MY2022 (6 complaints): sunroof glass shattered; three similar tire sidewall failures; left rear CV joint/axle failure at 1,645 miles (ODI 11448008); one attachment-only. MY2023 (4): DRL LED failure, 26V056 parts unavailable, iDrive GPS drift, one 525i-labelled crash.

Sources for all quotes: the complaint API URLs above (field "summary", ODI number = "odiNumber").

### Inferences
- Among filed G20 330I complaints, the cooling/oil-filter-housing/heat-management-module cluster is real but small (about 10 to 18 records depending on how counted), and mostly MY2019-2020 cars with 40k miles or more, and was filed mostly in 2025-2026 as these cars aged. Nothing here supports a failure rate.
- No complaint mentions charge pipe, misfire or spark-plug failure as the primary problem; this does not mean those never happen, since people rarely file NHTSA complaints for non-safety items. Several complaints cite "no recall", which shows owners file here to get an official record.
- WMI "3MW" appears in the majority of MY2020-2025 records, "WBA" in about 36 of 42 MY2019 records, consistent with plant mix; I did not tabulate failures by plant.

### Gaps
- Mileage is not in the API record, only sometimes in text. Failure rate cannot be computed: no denominator of cars sold or in service.
- I did not search ODI complaints for 2019 "330I xDrive Sportswagon" or the M340i; those are different cars.

## (3) Investigations (PE, EA, RQ, DP)

### Takeaway
No NHTSA defect investigation open or closed names the G20 330i or the B48 engine. I paged the full NHTSA investigations feed (4,194 records) and text-searched for BMW, B48, 3 Series, 330i.

### Cited Findings
- The investigations API ignores make/model filters (it returns all 4,194 records for every query), so I downloaded the whole set and searched locally. [API](https://api.nhtsa.gov/investigations?max=100&offset=0)
- 48 records mention BMW. Recent ones: EA23-001 (open since 2023-03-17), high pressure fuel pump failure, an FCA/BMW population of CP4 diesel pump recalls (21V-586 was a BMW recall; text says Ram trucks and BMW diesels), not a gasoline B48 issue; PE21-021 (closed) same subject; DP26-009 (opened and closed Sept-Oct 2026) petition about MY2022 BMW 540i rear differential driveshaft connection, closed 2026-10-26; EQ19-002 Takata inflators; PE19-002 / EA19-003 K1600 motorcycles; PE20-002 R1250 motorcycles. None concern the 3 Series G20. Older BMW 3 Series items (DP04-001 2004 xi transmission engagement, DP09-002 2002-2005 3 Series rear lamps) are earlier generations. [EA23-001 and others in the full feed pages](https://api.nhtsa.gov/investigations?max=100&offset=1600)

### Gaps
- The feed search is a text search; an investigation that names only "3 Series" in fields I did not search could be missed. Investigation records dated after the pull could exist.

## (4) BMW bulletins (SIBs/TSBs) I opened that touch the G20, with scope read from the document

### Takeaway
NHTSA hosts BMW SIB PDFs at static.nhtsa.gov/odi/tsbs/YYYY/MC-........-....pdf and they were reachable. There is no TSB search API I could find; I found documents by following the prior-note IDs, by web search results listing static.nhtsa.gov PDFs, and by guessing year folders for known IDs. Of the prior-note IDs, only two apply to a G20 330i (OFH leak, transfer case shudder); the expansion tank IDs do NOT apply to G20 coolant; one is a brake fluid expansion tank.

### Cited Findings
Verified or corrected prior-note items:
- MC-11026946-0001 (VERIFIED, applies to G20): SIB 11 10 25 "Coolant leaking from oil filter housing", dated 2025-12-12. Models: G01, G02, G20 (3 Series Sedan), G22, G23, G26, G29, G30, G45, G60, but only vehicles with B46D, B48P or XB1G (PHEV) four-cylinder engines (engine-code letters as written in the bulletin; I cannot map B48P to a 2022 car's engine code, the owner should check the VIN with a dealer). Cause stated: the oil filter housing seal can exert excessive pressure on the bushing/insert, deforming it and causing an external coolant leak. Correction: replace the gaskets and the redesigned bushing/insert (parts 11 42 8 490 951 bush, 11 42 9 886 567 gasket set); coverage is under the New Vehicle Limited Warranty or CPO as written. It is a repair bulletin, not a recall. [MC-11026946-0001](https://static.nhtsa.gov/odi/tsbs/2026/MC-11026946-0001.pdf)
- MC-11000498-0001 (CORRECTED, not G20): SIB 17 03 24 "Delivery stop: replace the coolant expansion tank", 2024-05-15. Models are F90 M5 and F91/F92/F93 M8 only (production Nov 2017 to Sep 2022); coolant can leak onto fuel injectors on cylinders 5-8 (V8). [MC-11000498-0001](https://static.nhtsa.gov/odi/tsbs/2024/MC-11000498-0001.pdf)
- MC-11026950-0001 (CORRECTED, not a coolant tank): SIB 34 09 25 Rev 1, 2025-12-17, "Service action: replace the brake fluid expansion tank" (integrated brake system). Models include G20 3 Series Sedan, G22, G23, G26, G80, G82, G83, G87. Defect: manufacturing defect, possible internal leakage in the brake fluid expansion tank and fill-level sensor may malfunction over a long period. Remedy: replace the tank. Applicability to a given VIN is by campaign status in the dealer system; the bulletin text gives no build dates. [MC-11026950-0001](https://static.nhtsa.gov/odi/tsbs/2026/MC-11026950-0001.pdf)
- MC-11006766-0001 (VERIFIED, found in 2024 folder) and MC-11016472-0001 (VERIFIED, 2025 folder): SIB 27 02 20, "Jerking or shuddering from the driveline (xDrive transfer case ATX13-X)", Rev 3 dated 2024-08-16 and Rev 4 dated 2025-03-26. Models list includes G20 (3 Series Sedan) (xDrive transfer case cars). Symptom: jerking or shuddering when cornering or accelerating from low speed or at low-medium load, no warning lights. Stated cause: unevenly worn or incorrect tires, or factory-filled transfer case oil not meeting BMW specification. Procedure: check tire size/brand/wear (Rev 4 recommends checking rolling circumference), check faults, deactivate the transfer case clutch via ISTA to see whether the complaint goes away, then change the transfer case oil (DTF-1, about 0.7 liter, part 83 22 2 409 710) and recalibrate; the new oil needs about 125 miles of normal driving to run in. Claim note: stand-alone transfer case oil changes are not claimable under CPO or extended service contract. Repair code 2710003800. [Rev 3, MC-11006766-0001](https://static.nhtsa.gov/odi/tsbs/2024/MC-11006766-0001.pdf), [Rev 4, MC-11016472-0001](https://static.nhtsa.gov/odi/tsbs/2025/MC-11016472-0001.pdf)
- MC-11018561-0001 (CORRECTED, not G20): SIB 01 05 25, 2025-05-19, limited warranty extension to 10 years/120,000 miles for the HT coolant expansion tank breathing line/pipe on G12 740Le and G30 530i/530e only (2017-2020). [MC-11018561-0001](https://static.nhtsa.gov/odi/tsbs/2025/MC-11018561-0001.pdf)
- MC-10218366-9999 (not G20): SIB 17 02 22, leaking coolant expansion tank on F90/F91-93/F95/F96 with the N63/S63 V8. [MC-10218366-9999](https://static.nhtsa.gov/odi/tsbs/2022/MC-10218366-9999.pdf)
- 19V-732 and 24V-608 are recalls, covered above. 24V-608 does not apply to G20.

Other BMW bulletins opened for G20 relevance:
- SIB 11 05 21 "Service action: replace the mechanical coolant pump" (Rev 3 2022-04-11; Rev 1 2022-01-06). Lists G20 among G05, G06, G07, G22, G23, G30, vehicles produced "September 2020 to May 24, 2021"; defect: belt pulley on the mechanical coolant pump may fracture, letting the drive belt come off the pump and alternator; replace the pump. IMPORTANT: the claim section's defect code is "G0x G2x G3x B58C B58D" and the part is a "48V mild hybrid technology" pump, so it targets the B58 six-cylinder (M340i/340i), not the B48 330i. I found no statement that B48 cars are included. [MC-10212784-9999](https://static.nhtsa.gov/odi/tsbs/2022/MC-10212784-9999.pdf), [MC-10208176-9999](https://static.nhtsa.gov/odi/tsbs/2022/MC-10208176-9999.pdf)
- SIB 12 06 24 (Rev 1, 2025-01-29; first version 2024-08-26) "Service action: G0x G12 G20 B58C/B58D starter check, if necessary, replace": bolting fault on starter long bolts; title restricts to B58C/D engines, so not the B48 330i. [MC-11013434-0001](https://static.nhtsa.gov/odi/tsbs/2025/MC-11013434-0001.pdf)
- SIB 24 01 22 (2022-02-15) is the 22V-070 recall bulletin: G20 built from Aug 3 2021, replace the automatic transmission mechatronics. [RCRIT-22V070-1856](https://static.nhtsa.gov/odi/rcl/2022/RCRIT-22V070-1856.pdf)
- SIB 24 04 23 Rev 3 is the 23V-821 recall bulletin: G20 and others built Jan 23 - Jun 15 2023, ITCU weld seam. [RCRIT-23V821-9785](https://static.nhtsa.gov/odi/rcl/2023/RCRIT-23V821-9785.pdf)
- Coolant changeover valve bulletins (SIB 17 01 24, 64 03 24, 64 07 24, 64 11 24, 64 13 24), SIB 17 06 24 coolant line (G45 X3), SIB 17 02 20 low-temperature cooling leak, SIB 64 03 26 coolant pump noise: no mention of G20 in the text (zero "G20" matches). [MC-11014035-0001](https://static.nhtsa.gov/odi/tsbs/2025/MC-11014035-0001.pdf), [MC-11010889-0001](https://static.nhtsa.gov/odi/tsbs/2024/MC-11010889-0001.pdf), [MC-11032742-0001](https://static.nhtsa.gov/odi/tsbs/2026/MC-11032742-0001.pdf)
- SIB 01 02 25 turbocharger wastegate controller: F39/F44 B48E only; no G20. [MC-11018562-0001](https://static.nhtsa.gov/odi/tsbs/2025/MC-11018562-0001.pdf)

### Inferences
- The only official documents I could open that match the owner-complaint cluster (coolant leak at the oil filter housing) are SIB 11 10 25 and the NHTSA owner complaints; the SIB is a repair-correction notice with warranty coverage, not a recall, and comes from late 2025, consistent with cases appearing in 2025-2026 complaints.
- The transfer case shudder SIB attributes the cause to tires or oil, which supports checking tire matching and transfer case oil before replacing parts; it does not say the transfer case itself fails by design.

### Gaps
- No bulletin found or opened covering: G20 B48 thermostat/heat management module, electric or mechanical water pump on the B48, charge pipe, misfire/spark plugs, a coolant expansion tank on the B48 (only V8 and PHEV/G30 versions exist), or B48 transmission (apart from the recalls). A TSB index of G20 bulletins exists at itsanalogue.github.io/bmw-tsb/G20.html (found by search) but the host is not reachable from this session (DNS failure), so I could not use it; it needs to be allowed in network settings.
- Many NHTSA-hosted BMW PDFs exist beyond the ones I guessed; there is no public index API I could use, so the list above is not exhaustive. BMW's own bulletins (TIS) are not reachable. A carcomplaints.com article on an oil filter housing lawsuit naming B46/B48/B58 appeared in search snippets only; I did not open it.
- The B48P engine code and its relation to 2019-2024 G20 engine codes (B48B30 etc.) is not stated in the bulletin.

## What these data cannot show
- Complaints are a small, self-selected sample: 149 complaints over seven model years for a car sold in the hundreds of thousands, most triggered by recalls or fires. They are unverified owner (or dealer-relayed) statements.
- There are no denominators and no mileage fields, so no failure rates, no percent of cars affected and no ranking of problems by likelihood can be derived; cooling-system problems are probably under-reported at NHTSA because they are not always safety issues and are fixed under BMW warranty without a complaint.
- NHTSA recall data gives campaign text, but VIN-level applicability, plant, remedy availability and completion status for an individual car must be checked by the owner at the NHTSA recall lookup using the VIN.
- Absence of a recall, TSB or investigation is not evidence a part never fails.
- I could not read forum threads, BMW TIS, or the itsanalogue TSB index.
