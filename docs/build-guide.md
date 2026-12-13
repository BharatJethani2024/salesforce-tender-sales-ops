# Build guide

How to rebuild both dashboards in a free Salesforce Developer Edition org. It takes about 4 hours.

The import files are in `data/`. A Developer Edition org has 5 MB of data storage (about 2,500 records), and this set is about 1,850 records.

---

## 1. Org setup

1. Sign up for a free Developer Edition org at developer.salesforce.com.
2. Setup → Company Information → Edit → Currency Locale = **English (India)**.

## 2. Deal stages

Setup → Object Manager → Opportunity → Fields & Relationships → Stage → New:

| Stage | Probability | Forecast Category |
|---|---|---|
| Lead | 10 | Pipeline |
| Qualified | 20 | Pipeline |
| Demo / PoC | 30 | Pipeline |
| Technical Evaluation | 40 | Pipeline |
| Proposal | 50 | Best Case |
| Tender Submitted | 60 | Best Case |
| Commercial Opening | 80 | Commit |

Keep Closed Won and Closed Lost. Deactivate the default stages you don't use.

## 3. Opportunity fields

| Field | Type | Values / settings |
|---|---|---|
| Opp ID | Text (20) | Unique, External ID |
| Region | Text (30) | |
| Product Line | Text (50) | |
| Main Competitor | Text (50) | |
| Opened Date | Date | |
| Last Touch Date | Date | |
| Close Date Pushes | Number (3, 0) | |
| Licence End Date | Date | |
| Forecast Call | Picklist | Commit, Best Case, Pipeline, Closed |
| Segment | Picklist | State Police, Central Agency, Forensic Lab (FSL), Finance & Tax Agency, Defence & Research, Enterprise & Banks |
| Account Manager | Picklist | AM 01 … AM 10 |
| Route | Picklist | Direct, Direct RFP, Tender (GeM), Tender (CPPP), Tender (State portal) |
| Loss Reason | Picklist | Price (not L1), Spec favoured competitor, Incumbent retained, Technical disqualification, Budget cut / cancelled, No decision |
| Deal Type | Picklist | New, Licence Renewal, AMC / Support, Training |
| OEM | Picklist | Pelorus in-house (NSiX), OEM A, OEM B, OEM C, OEM D, OEM E, Multiple OEMs |
| Product | Picklist | NSiX Fund Trail, NSiX SpeakInt, NSiX CryptoScan, NSiX CaseManager, Third-party OEM tool, Services, Turnkey lab build |
| Funding Source | Picklist | Police modernisation scheme, CCPWC / Nirbhaya fund, I4C (cyber crime centre), State budget, Central budget, Defence capex, Own budget |
| OEM Deal Registered | Picklist | Yes, No, Not needed |

Tick "Restrict picklist to the values defined" on every picklist.

**Needs Attention** (Formula, Checkbox):
```
AND( NOT(IsClosed),
     OR( ISBLANK(NextStep),
         Last_Touch_Date__c < TODAY() - 30,
         Close_Date_Pushes__c >= 2 ) )
```

## 4. Import deals

1. **Accounts:** Setup → Data Import Wizard → Accounts and Contacts → Add new records → `data/1_Accounts.csv`.
2. **Deals:** use dataloader.io (the Import Wizard can't load Opportunities). Insert into Opportunity from `data/2_Opportunities.csv`.
   - Opportunity Name → Name
   - Account Name → Account ID, lookup via Account Name
   - Main Competitor → Main_Competitor__c
   - Everything else → the field with the same name
3. Expect 914 rows inserted.

## 5. Deal reports

Report type **Opportunities**, Show Me = All opportunities. Add **Sum of Amount** to each.

| Report | Filters | Group by | Chart |
|---|---|---|---|
| Won This Quarter | Close Date = Current FQ, Stage = Closed Won | Segment | Gauge |
| Pipeline by Stage | Close Date = Current and Next FQ, Status = Open | Stage | Funnel |
| Forecast Call This Quarter | Close Date = Current FQ, Stage ≠ Closed Lost | Forecast Call | Donut |
| Deals Needing Attention | All Time, Status = Open, Needs Attention = True | Account Manager | Bar |
| Slipping Deals | All Time, Status = Open, Close Date Pushes ≥ 2 | Account Manager | Bar |
| Win/Loss by Segment | All Time, Status = Closed | Segment, then Stage (columns) | Stacked bar |
| Why We Lose | All Time, Stage = Closed Lost | Loss Reason | Bar |
| Licences Expiring – 90 Days | All Time, Stage = Closed Won, Licence End Date = NEXT 90 DAYS | Product | Metric |
| Pipeline by Funding Source | Current and Next FQ, Status = Open | Funding Source | Donut |

Win rate summary formula on Win/Loss by Segment: `WON:SUM / CLOSED:SUM`.

## 6. Tender object

Setup → Object Manager → Create → Custom Object → **Tender** (record name: Tender ID, text). Allow Reports.

| Field | Type | Values |
|---|---|---|
| Opportunity | Lookup (Opportunity) | |
| Pre-bid Date, Bid Due Date, LoA Date, Delivery Due Date | Date | |
| EMD Amount, Our Price, L1 Price | Currency (16, 0) | |
| Bidders | Number (3, 0) | |
| Docs Ready Pct | Percent (3, 0) | |
| L1 Bidder | Text (50) | |
| Tender Stage | Picklist | Pre-bid Queries, Bid Preparation, Technical Evaluation, Commercial Opening / RA, L1 - Awaiting LoA, LoA / PO Received, Delivered - Payment Due, Closed - Paid, Closed - Lost, Closed - Disqualified |
| Portal | Picklist | GeM, CPPP, State portal, Direct RFP |
| EMD Status | Picklist | Not required, Pending, Requested from Finance, Submitted |
| MAF Status | Picklist | Not needed, Requested from OEM, Received, Not received |
| Tech Bid Result | Picklist | Pending, Qualified, Disqualified |
| Disqualification Reason | Picklist | OEM MAF missing, Turnover criteria not met, Past order proof missing, Make in India declaration, Technical spec mismatch |
| Reverse Auction | Picklist | Yes, No |
| Result | Picklist | Not yet submitted, Under evaluation, Won, Lost |
| PBG Status | Picklist | Not required yet, Issued |
| Installation Status | Picklist | Not started, Shipped, Installing, Installed - acceptance pending, Installed & accepted |
| Payment Status | Picklist | Bill submitted, On hold - query, Paid |

**Gap vs L1 %** (Formula, Percent):
```
IF( OR( ISBLANK(L1_Price__c), L1_Price__c = 0 ), NULL,
    (Our_Price__c - L1_Price__c) / L1_Price__c )
```

**Bid At Risk** (Formula, Checkbox):
```
AND( ISPICKVAL(Result__c, "Not yet submitted"),
     Bid_Due_Date__c >= TODAY(), Bid_Due_Date__c - TODAY() <= 10,
     OR( ISPICKVAL(MAF_Status__c, "Requested from OEM"),
         ISPICKVAL(EMD_Status__c, "Pending"),
         ISPICKVAL(EMD_Status__c, "Requested from Finance"),
         Docs_Ready_Pct__c < 1 ) )
```

Import `data/3_Tenders.csv` with dataloader.io into Tender. Map Opp ID → Opportunity, lookup via Opp ID. Leave Segment unmapped. Expect 694 rows.

## 7. Tender reports

Report type **Tenders**, Show Me = All, Created Date = All Time.

| Report | Filters | Group by | Chart |
|---|---|---|---|
| Bids at Risk | Bid At Risk = True | MAF Status | Metric + table |
| Tender Funnel | Tender Stage not Closed | Tender Stage | Bar |
| Why We Get Disqualified | Tech Bid Result = Disqualified | Disqualification Reason | Bar |
| Near Misses vs L1 | Result = Lost, Tech Bid Result = Qualified, Gap vs L1 % ≤ 5 | Portal | Column |
| Delivered, Not Paid | Tender Stage = Delivered - Payment Due | Payment Status | Metric |

## 8. Dashboards

- **Sales Ops: Weekly Review:** won vs target gauge, stale deals metric, forecast donut, pipeline funnel, hygiene by AM, slipping deals, win/loss by segment, why we lose.
- **Tender & Delivery Review:** bids at risk, delivered not paid, renewals due, tender funnel, why we get disqualified, near misses vs L1, pipeline by funding source, bids at risk table.

## 9. Make it run itself

- Validation rule on Opportunity, **Next_Step_Required**:
  ```
  AND( ISCHANGED(StageName), NOT(IsClosed), ISBLANK(NextStep) )
  ```
  Error message: "Add a next step before moving the stage."
- Subscribe to both dashboards: weekly, Monday 8 am.

## Optional

Import `data/4_Actions.csv` into Task (Subject, Due Date → Activity Date, Status) for the weekly review action log.
