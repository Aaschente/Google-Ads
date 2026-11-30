---
name: google-ads-fintech-lending
description: Google Ads for personal loan and business loan lenders in India (NBFCs, banks and the platforms that work for them). Use with google-ads-core when building or auditing loan campaigns that target Indian users.
---

# Google Ads for loan lenders in India

Starting template. Written while building the website, loan product pages, EMI calculators and a 38-post blog for a fintech lender in Delhi NCR. The account structure below has not run on a live account yet, so treat bids and budgets as a first draft. Load `core/SKILL.md` first.

## Policy and regulator notes

Loans are among the most restricted ads in India. Sort these out before building anything.

### Google

- Financial services verification is required to show financial services ads in India, including ads shown to Indian users who appear to be looking for financial services. The lender gets verified by Google's partner G2 first, then applies to Google with the code G2 sends. Source: [Google, India financial services verification](https://support.google.com/adspolicy/answer/12390640).
- Google's list of accepted Indian regulators was updated on 23 July 2026. It now runs from RBI, SEBI, IRDAI, NHB, NPCI and PFRDA to MCA, ICAI, SIDBI, the GST Council and Udyam. Source: [Relevant regulators and enforcement dates](https://support.google.com/adspolicy/answer/12390454).
- Advertiser identity verification is needed as well. Financial services verification sits on top of it.
- The Personal loans policy applies in every country. The landing page or app must show the minimum and maximum repayment period, the maximum APR (shown separately from the example) and a representative example of the total cost with all fees. Only loans repaid in full over 61 days or longer are allowed. The policy covers direct lenders, lead generators and loan marketplaces. Source: [Personal loans policy](https://support.google.com/adspolicy/answer/15188216).
- If the lender has a loan app, Google Play only allows Indian personal loan apps that are on the RBI's list of digital lending apps deployed by regulated entities. Check the app is on that list before running app campaigns. Source: [Google Play, personal loan apps in India](https://support.google.com/googleplay/android-developer/answer/16604194).

### RBI

- The RBI (Digital Lending) Directions, 2025 (8 May 2025) cover digital lending by banks, NBFCs and the lending service providers that work for them. Source: [RBI Directions](https://www.rbi.org.in/Scripts/BS_ViewMasDirections.aspx?id=12848).
- APR is defined by the RBI's Key Facts Statement circular of 15 April 2024. The APR on the landing page should match what the borrower later sees in the KFS. A low "from" rate in the ad and a much higher APR in the KFS leads to complaints and disapprovals.
- Where a platform shows offers from several lenders, each offer must show the lender's name, amount, tenor, APR, monthly repayment and any penal charges.
- If the advertiser is a platform or DSA working for an NBFC or bank, the ad's landing page must name the lender that actually gives the loan.
- This is not legal advice. Check with the lender's compliance officer.

### Claims to keep out of ads

"Guaranteed approval", "no credit check" (if a bureau check happens), "instant cash" when disbursal takes days, and "lowest rate in India" without proof. All of them are untrue for most lenders and all of them get flagged.

## What converts

| Conversion | Notes |
| --- | --- |
| Completed application (KYC started) | Main conversion |
| Eligibility check submitted | Secondary only. Easy to inflate |
| Phone call over 60 seconds | Strong signal for business loans |
| WhatsApp click | Track it, count it as secondary |
| Loan sanctioned or disbursed | The number that matters. Import it from the loan system or CRM as an offline conversion |

## Campaign structure

| Campaign | Ad groups |
| --- | --- |
| Personal loan | Personal loan, personal loan online, personal loan for salaried, low interest personal loan |
| Business loan | Business loan, MSME loan, working capital loan, loan for self-employed |
| Secured loans | Loan against property, gold loan (only products the lender offers) |
| Calculators | EMI calculator, eligibility calculator. Low bids, mainly to build remarketing lists |
| Brand | Lender name and app name |

Run English and Hindi campaigns separately in Delhi NCR. Hindi and Hinglish searches ("personal loan kaise le") are common, and the landing page should match the ad's language.

Before using age, gender or income audiences, check Google's personalized advertising policy. Credit products carry extra targeting limits in several countries.

## Keyword groups

```
personal loan [city]
personal loan online
apply personal loan
personal loan for salaried
personal loan interest rate
low interest personal loan
business loan [city]
business loan for small business
msme loan
working capital loan
unsecured business loan
loan for self employed
loan against property [city]
gold loan [city]
emi calculator personal loan
personal loan eligibility
```

## Negative keywords

Add to the core universal list:

```
loan app apk
fake loan app
loan app harassment
loan app complaint
banned loan apps
loan waiver
loan settlement
one time settlement
recovery agent
loan agent job
dsa registration
loan officer jobs
bank po
how to close loan
foreclosure letter format
noc letter format
education loan
student loan
home loan
car loan
```

Notes:

- Remove "home loan" and "car loan" if the lender offers them.
- Keep "cibil score" terms out of the negatives at first. People checking their score are often about to borrow. Watch the search terms report and decide after two weeks.

## Ad copy

Headlines (30 characters max):

```headlines
Personal Loans in Delhi NCR
Check Your Eligibility Online
RBI-Registered NBFC Lender
Business Loans for MSMEs
All Fees Shown Upfront
Plan Your EMI Before Applying
Loans for Salaried Staff
Loans for Self-Employed
Apply Online With e-KYC
Talk to a Loan Advisor
Working Capital Loans
Loan Against Property
See Your Rate Before You Apply
Help in Hindi and English
Lender Based in Delhi NCR
```

Descriptions (90 characters max):

```descriptions
Personal and business loans from an RBI-registered NBFC. APR, tenure and fees upfront.
Check eligibility online, then talk to an advisor. Repayment from [X] to [Y] months.
Use the EMI calculator to plan repayments before you apply. Every charge is listed.
Loans for salaried staff, self-employed people and MSMEs. Apply online with e-KYC.
```

Only use "RBI-registered NBFC" if the lender is one. A platform should name its lending partner instead.

## Keyword funnel

See `funnel-and-psychology/SKILL.md` for the method and ROAS math.

| Stage | Example keywords | Landing page | What to expect |
| --- | --- | --- | --- |
| BOFU | personal loan [city], apply personal loan online, msme loan, loan against property [city] | Product page with short form and the required disclosures | Highest application rate. Watch the approval rate, not only form fills |
| MOFU | personal loan interest rate, best personal loan, nbfc vs bank personal loan, personal loan eligibility | Rates and fees page, eligibility checker | Good volume, lower intent. The eligibility tool converts some |
| TOFU | what is cibil score, how emi is calculated, what is foir, how to improve credit score | Blog posts and calculators | Very low direct conversion. Use for remarketing lists and SEO, not for paid budget at the start |

A form fill is a weak signal in lending, because many applicants don't qualify. Judge campaigns on sanctioned loans once there is enough volume to import them.

## Customer biases that work here

Borrowers in India worry about hidden charges, harsh recovery agents and fake loan apps. Trust does more than speed.

| Bias | How to use it here | Watch out |
| --- | --- | --- |
| Authority | RBI registration, NBFC name, years lending | Show the registration number on the page |
| Loss aversion | Money lost to processing fees and charges that weren't explained | Don't name or attack other lenders |
| Anchoring | Show the EMI for a sample amount next to tenure options | Use the same numbers as the representative example |
| Zero-risk bias | Free eligibility check | Say whether checking triggers a credit enquiry |
| Social proof | Loans disbursed, Google reviews | Real figures only |
| Framing | Monthly EMI instead of only total interest | Total cost must still be shown. Google requires it |

```headlines
Every Fee Shown Upfront
Know Your EMI First
Free Eligibility Check
Speak to a Real Advisor
No Surprise Charges Later
```

"No Surprise Charges Later" only works if the fees page lists every charge, including penal and foreclosure charges.

## Assets

- Sitelinks: Personal Loan, Business Loan, EMI Calculator, Check Eligibility, Fees and Charges, Grievance Redressal.
- Callouts: RBI-Registered NBFC, Apply With e-KYC, Fees Shown Upfront, Hindi and English Support.
- Structured snippet "Types": Personal Loan, Business Loan, Loan Against Property, Working Capital.
- Call asset during office hours only.
- Lead form asset: ask city, employment type, monthly income range and loan amount. Show the consent text clearly.

## Landing page checklist

- [ ] Lender's legal name, CIN and RBI registration number. A platform names the NBFC or bank that lends
- [ ] Minimum and maximum repayment period, maximum APR, and a representative example with all fees (Google)
- [ ] Fees table: processing fee, foreclosure or prepayment charges, penal charges
- [ ] EMI calculator under the form, not in place of it
- [ ] Grievance redressal officer and escalation path
- [ ] Privacy policy that says what data is collected and why
- [ ] Short form: name, phone, city, loan type, amount, employment type
- [ ] Page in Hindi if the campaign is in Hindi

## Bidding and budget

- Start on Maximize conversions with completed applications as the only primary conversion. Eligibility checks as primary will teach Google to find people who check but never apply.
- Import sanctioned or disbursed loans with a value (processing fee plus expected interest margin is a simple start). Move to Maximize conversion value, then a ROAS target, once 30 or more come in each month.
- Loan traffic attracts junk leads and click fraud. Check placement reports if Performance Max or Display is running, and exclude bad apps and sites.
- Most searches come from mobile. Test call-focused ads for business loans.

## Common mistakes

1. Running ads before G2 and Google financial services verification are complete.
2. A "from X% p.a." rate in the ad while the maximum APR is hidden on the page.
3. No representative example of the total cost.
4. Promoting a loan app that isn't on the RBI's list of digital lending apps.
5. Counting eligibility checks as the main conversion.
6. A platform advertising without naming the lender behind the loan.
