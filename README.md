# Salesforce Sales Ops and Tender Tracker

> **Start here**
>
> 1. **[Sales process and dashboards deck (PDF, 14 slides)](docs/sales-process-and-dashboards.pdf)**: how I ran the forecast cadence at IBM Middle East & Africa, and how these dashboards support it. Opens in your browser.
> 2. **[Dashboard 1: Weekly Sales Review](#dashboard-1-sales-ops-weekly-review)** and **[Dashboard 2: Tender and Delivery Review](#dashboard-2-tender-and-delivery-review)**: screenshots from Salesforce, further down this page.
> 3. **[The 14 reports behind the dashboards](reports/)**: each one opens as a table.
>
> Built by Bharat Jethani · [linkedin.com/in/bharat-jethani](https://www.linkedin.com/in/bharat-jethani/)

A working Salesforce setup for a company that sells forensics, cyber and surveillance technology to police, government agencies and enterprises, mostly through tenders.

It answers the questions a CEO asks every Monday:

- Are we on track for the quarter?
- Which deals are stale, and who owns them?
- Which bids could we lose this week on paperwork?
- Why do we lose, and what can we fix without a discount?
- How much cash is delivered but not paid?
- Which licence renewals are coming up?

Built by Bharat Jethani in a Salesforce Developer Edition org. **All deals, prices, accounts and results are sample data.** Product lines and in-house product names follow a public Indian forensics vendor's catalogue (pelorus.in) to keep the demo realistic. Third-party OEMs are shown as "OEM A–E".

---

## Dashboard 1: Sales Ops Weekly Review

![Sales Ops Weekly Review](screenshots/dashboard-weekly-review.png)

| Chart | What it shows in the sample data |
|---|---|
| Won this quarter vs ₹28 Cr target | ₹8.8 Cr won, about 31% of target, in the red |
| Forecast call this quarter | Closed ₹8.8 Cr, Commit ₹5.3 Cr, Best Case ₹19.9 Cr, Pipeline ₹22.5 Cr |
| Stale deals | 197 of 265 open deals need attention (no next step, no update in 30 days, or close date pushed twice) |
| Pipeline by stage | ₹101 Cr open over the next two quarters, about half of it still at demo stage or earlier |
| CRM hygiene by account manager | Shows who has the most stale deals, so the review starts there |
| Slipping deals | 49 deals pushed two or more times |
| Win/loss by segment | 34% overall. State Police 41%, Forensic Labs 25% |
| Why we lose | Price (not L1) is first. Technical disqualification is second, and that's mostly paperwork, not price |

## Dashboard 2: Tender and Delivery Review

![Tender and Delivery Review](screenshots/dashboard-tender-delivery.png)

| Chart | What it shows in the sample data |
|---|---|
| Bids at risk | 11 bids due in the next 10 days with the OEM letter (MAF), EMD or documents still pending |
| Delivered, not paid | ₹17.3 Cr across 40 orders, 12 of them on hold because of a query |
| Renewals due in 90 days | ₹15.7 Cr across 22 licences |
| Tender funnel | 256 live tenders. 101 are still at the pre-bid stage |
| Why we get disqualified | 42 bids: past order proof missing, spec mismatch, Make in India declaration, MAF missing, turnover |
| Near misses vs L1 | 89 qualified bids lost within 5% of L1, worth about ₹50 Cr |
| Pipeline by funding source | Shows how much depends on scheme money (police modernisation, I4C, CCPWC / Nirbhaya) that must be used before 31 March |
| Bids at risk (table) | The actual bids, so someone can act today |

---

## How a tender moves

The tender is its own record, linked to the deal, from RFP to payment:

| Stage | What happens |
|---|---|
| Pre-bid Queries | Read eligibility and specs, send queries, ask the OEM for the MAF |
| Bid Preparation | Collect MAF, turnover certificates, past POs, ISO, Make in India declaration. Request EMD from Finance |
| Technical Evaluation | Buyer checks eligibility and specs |
| Commercial Opening / RA | Prices opened. On GeM, often a reverse auction |
| L1 - Awaiting LoA | Lowest bidder, waiting for the letter of award |
| LoA / PO Received | Submit PBG, order from OEM, ship |
| Delivered - Payment Due | Installed, bill submitted, payment followed up |
| Closed | Paid, lost or disqualified |

## What's built in Salesforce

**Deals (Opportunity)**
- Sales stages for a tender-led cycle: Lead, Qualified, Demo / PoC, Technical Evaluation, Proposal, Tender Submitted, Commercial Opening, Closed Won / Lost
- 18 custom fields: segment, route (GeM / CPPP / state portal / direct), forecast call, product line, product, OEM, deal type (new / renewal / AMC / training), funding source, loss reason, licence end date and others
- Dropdowns instead of free text, so reports don't split "Govt" and "Government"
- **Needs Attention** formula that flags stale deals automatically:
  ```
  AND( NOT(IsClosed),
       OR( ISBLANK(NextStep),
           Last_Touch_Date__c < TODAY() - 30,
           Close_Date_Pushes__c >= 2 ) )
  ```
- **Validation rule:** a deal can't move stage without a next step
  ```
  AND( ISCHANGED(StageName), NOT(IsClosed), ISBLANK(NextStep) )
  ```

**Tenders (custom object, linked to the deal)**
- 24 fields: portal, pre-bid and bid due dates, EMD amount and status, MAF status, documents ready %, technical result and disqualification reason, reverse auction, our price, L1 price and bidder, LoA date, PBG, delivery, installation and payment status
- **Gap vs L1 %**: how far our price was from the lowest bid
  ```
  IF( OR( ISBLANK(L1_Price__c), L1_Price__c = 0 ), NULL,
      (Our_Price__c - L1_Price__c) / L1_Price__c )
  ```
- **Bid At Risk**: due within 10 days and something is still missing
  ```
  AND( ISPICKVAL(Result__c, "Not yet submitted"),
       Bid_Due_Date__c >= TODAY(), Bid_Due_Date__c - TODAY() <= 10,
       OR( ISPICKVAL(MAF_Status__c, "Requested from OEM"),
           ISPICKVAL(EMD_Status__c, "Pending"),
           ISPICKVAL(EMD_Status__c, "Requested from Finance"),
           Docs_Ready_Pct__c < 1 ) )
  ```

**Reports and automation**
- 14 reports and 2 dashboards
- Both dashboards are emailed every Monday at 8 am, so nobody builds the weekly pack by hand

## How I'd run this in a real team

1. **Weeks 1–4:** audit the CRM and measure hygiene before changing anything. Map the real tender process with sales, bid and finance teams.
2. **Weeks 5–8:** launch the weekly review on Dashboard 1, deal by deal, with a written action log. Start the tender tracker so no MAF, EMD or deadline is missed.
3. **Weeks 9–12:** first monthly business review using both dashboards. Agree a bid checklist to cut disqualifications, and a renewal calendar for licences and AMCs.

The same design works in Zoho CRM or any CRM with custom objects and reports.

## Files

| Path | What it is |
|---|---|
| `screenshots/` | The two dashboards |
| `data/` | Sample import files: 178 accounts, 914 deals, 694 tenders, 60 action items |
| `reports/` | 14 sample reports behind the dashboards, as CSV tables (forecast, stale deals, win/loss, bids at risk, near misses, delivered not paid, renewals) |
| `docs/sales-process-and-dashboards.pdf` | Short deck: the sales process and forecast cadence I ran at IBM MEA, and how these dashboards support it |
| `docs/build-guide.md` | Step-by-step build guide: stages, fields, formulas, imports, reports, dashboards |