# Research candidates, 26 December 2026

The weekly research sweep (rulebook section 5a, docs/RESEARCH_TASK.md). Places to look for the next company, not buy signals: one company is chosen in chat, then the case for, the case against, the debate and Cam's decision. This is a simulation and not financial advice.

**The ASX screen data is still out of date and needs refreshing.** Norgate's whole-market export is as of 30 October 2026, 57 days old today and past the six-week limit since 11 December. The screen's prices, values, 12-month moves and "below high" figures, and so the sweep's scores, still lean on October prices (the sweep shows Fleetwood at A$2.04, for example, against A$1.96 on 24 December). Please refresh the Norgate export (tools/norgate_export.py) before the sweep of 2 January.

Data dates:
- ASX screen: Norgate's export as of 30 October 2026 (stale, see above). NZX screen: stored closes to 3 December 2026 (src/research_screen.py run 26 December NZ time).
- Exchanges' company data fetched again on 26 December NZ time (tools/research_company_data.py: 372 ASX companies and 76 NZX instruments, no refusals; seven ASX entries came back without a header, among them KME and the old SXL code).
- Ranking: reports/research_rank.md (599 on the screen, 251 ranked, 36 special situations). Substantial holder builds: tools/holder_notices.py rerun (167 new notices read, 56 builds, reports/holder_builds.md). Sweep: reports/research_sweep.md, run dated 26 December so this week's announcements count: 248 tagged, 29 software companies left out.
- Prices quoted below: the ASX's own company data (last trade on Thursday 24 December) and NZX last prices of 24 December. The stored closes in data/prices still stop at 16 November because the nightly job has failed its rate test since 17 November, so reports/watch_triggers.md can't see trigger hits; this sweep checked every watch price by hand (research/picks/INDEX.md, note 18).
- Announcements read from the ASX announcements pages, the NZX announcements pages and the NZX API on 26 December 2026 (NZ time).

Two watch-list companies were newly reopened this week: Monash IVF (MVF), by the evening desk on 21 December on a new A$0.80 consortium proposal, and AML3D (AL3), by this sweep, at its A$0.09 trigger with nothing changed. Seven more stay reopened from earlier weeks and none has been re-run, so with OFX they fill the list. Garda's reopen lapses when its distribution goes ex on 30 December.

Left out on the rules or on reading: live deal targets (the deal sleeve's list; Medical Developments, MVP, signed a scheme deed with Aspen APAC at A$0.743 cash on 23 December and is now one, though it isn't yet in config/live_deals.csv), Cam's excluded list (empty, confirmed 8 Nov), software (EROAD's Omegro approach of 23 December is on the NZX software list), and companies deep-dived in the last three months unless reopened or moved 15% or more. The top of the sweep is again explorers, developers and drug companies that have raised money while losing it (Lotus, Peninsula, Recce, True North Copper, Titan, Starpharma, Caspin, Mithril, Proteomics); their bad case is another raising and there's no floor. Aeris (copper and gold) and Cettire (factoring A$23m of its VAT receivable, [21 Dec](https://announcements.asx.com.au/asxpdf/20261221/pdf/07824kxn14zt28.pdf)) are not mispricings a deep dive could check this week.

Also seen this week, not kept:
- G8 Education (ASX:GEM, A$0.13, about A$136m, [ASX company data](https://asx.api.markitdigital.com/asx-research/1.0/companies/GEM/header)): Majority Capital's exclusivity ended on 24 December without a scheme deed; the parties "have agreed to continue discussions on a non-exclusive basis", the debt facilities run to 2029 and all covenants are met ([24 Dec](https://announcements.asx.com.au/asxpdf/20261224/pdf/07872zhkk05cmw.pdf)). The shares fell 28% that day from A$0.18 against the A$0.26 proposal. Fresh deal-holder selling, but the deep dive puts debt and debt-like items at about A$201m against the market value and the bad case at A$0.04 (research/picks/GEM.md), so on the balance sheet rule it isn't kept. Its A$0.095 trigger still stands.
- Mach7 Technologies (ASX:M7T, A$0.25, about A$54m): director Eliot Siegel bought 343,647 shares on market on 8 to 11 December for A$85,973 and 121,643 on 15 and 17 December for A$30,807, about 25c ([15 Dec](https://announcements.asx.com.au/asxpdf/20261215/pdf/077vv9bq7n2fn9.pdf), [21 Dec](https://announcements.asx.com.au/asxpdf/20261221/pdf/0782vpfsp1qpyq.pdf)), 62% below the high on the sweep's figures with about A$15m of net cash. The ASX classes it as health care equipment, but it sells imaging software, so it is a borderline case under Cam's software rule: one to raise with him, not assumed.
- Humm Group (ASX:HUM, A$0.50, about A$256m): Rangeley Capital and Jeremy Raper went from 6.44% to 7.52%, buying about 5.5m shares on market from 6 November to 21 December for about A$2.74m, about 49.5c ([23 Dec](https://announcements.asx.com.au/asxpdf/20261223/pdf/0785xhx2bdb5js.pdf)). A value fund building, not a forced seller; on the watch list at A$0.45.
- Helloworld (ASX:HLO, A$1.245): chair Andrew Burnes bought 25,000 shares at A$1.2375 and director Martin Pakula 3,500 at A$1.245 on market on 16 December ([23 Dec](https://announcements.asx.com.au/asxpdf/20261223/pdf/0786hq37nhwrz0.pdf), [21 Dec](https://announcements.asx.com.au/asxpdf/20261221/pdf/0782v6kxwlsynj.pdf)); small next to Burnes's 29m. Below its A$1.30 trigger with note 16's exceptions.
- PEXA (ASX:PXA, A$7.14), dropped from last week: it left the S&P/ASX 200 on 21 December and State Street went from 6.25% to 5.12% that day ([23 Dec](https://announcements.asx.com.au/asxpdf/20261223/pdf/0786h11gdh6ygl.pdf)), but the price barely moved (A$7.19 on 18 December), so the index selling looks absorbed. The ARNECC fee decision in the second half of FY27 is still the question.
- McPherson's (ASX:MCP, A$0.15), dropped for room: no announcement since the ASIC settlement of 17 December.
- KMD Brands (NZX:KMD, NZ$2.21): out of the S&P/NZX 50 since 21 December; New Gravel lodged another substantial holder notice on the NZX on 21 December ([NZX 485919](https://www.nzx.com/announcements/485919)), a scanned form not read this week.

## 1. ASX:MVF, Monash IVF Group (reopened 21 December)

- Price A$0.655, market value about A$257m ([ASX company data](https://asx.api.markitdigital.com/asx-research/1.0/companies/MVF/header)); A$0.575 on 18 December.
- Where found: the watch list. Genesis Capital emailed the board that its consortium with Soul Patts "remains on foot" and proposed terms for due diligence on a scheme at an indicative A$0.80 a share; the board is assessing it with Macquarie Capital and Clayton Utz ([21 Dec](https://announcements.asx.com.au/asxpdf/20261221/pdf/0782gsx3rnz150.pdf)). That is reopen condition 2 of research/picks/MVF.md (a new control proposal at A$0.80 or more).
- Why the price could be wrong: the market prices the proposal at well under even odds (the price sits about 4.5c to 6.5c above the file's A$0.59 to A$0.61 stand-alone value and 14.5c below A$0.80), and the bidders already hold 19.6% and have come back a third time after the board turned down A$0.80 and A$0.90.
- Hard floor: none. Net debt was A$101.2m at 30 June 2026 and the file's "nothing happens" value of A$0.61 came before the 26 November AGM said FY27 underlying profit will be materially below FY26 (research/picks/MVF.md, INDEX note 14).
- What Cam might read better: a multi-site clinic network in a regulated health market, and how a board that has turned down the same bidders twice behaves with earnings now lower.
- The question: after the AGM downgrade, what is Monash worth on its own, and how likely is a binding scheme at A$0.80 or more given the bidders' 19.6%, the board's past refusals and the due diligence still to come?

## 2. ASX:AL3, AML3D (reopened today)

- Price A$0.09, market value about A$52m ([ASX company data](https://asx.api.markitdigital.com/asx-research/1.0/companies/AL3/header)); A$0.094 on 18 December.
- Where found: the watch list, at the deep dive's A$0.09 trigger "with no change" (research/picks/AL3.md). The only release since the AGM besides plan paperwork is a three-year teaming agreement with Defense Maritime Solutions, a US Navy supplier, for a containerised ARCEMY system worth about A$1.37m, consigned for 18 months from commissioning in 4Q 2027 ([21 Dec](https://announcements.asx.com.au/asxpdf/20261221/pdf/0782fchv4qfpt3.pdf)).
- Why the price could be wrong: the price has fallen back to the August low while the A$9.9m Newport News order, about half of FY27's identified revenue, is still due to be commissioned in January to March 2027 on the company's own timing (research/picks/AL3.md).
- Hard floor: partly. A$24.42m of cash and no debt at 30 September 2026, about 4.2c a share, but about A$14.9m of planned spending (Ohio and the UK) and operating losses would use most of it (research/picks/AL3.md).
- What Cam might read better: little directly; a small supplier to the US Navy's submarine supply chain where one customer decides the year.
- The question: are the four Newport News systems commissioned and paid for on time, so the December quarterly (about 27 January) or the half-year shows the revenue, without a raising?

## 3. NZX:SAN, Sanford (reopened 16 December, carried)

- Price NZ$7.00 (NZX last, 24 Dec), market value about NZ$655m on 93.5m shares (research/picks/NZ_SAN.md).
- Where found: the watch list. Umios's nominee Hiroshi Yahata was elected to the board on 16 December ([NZX 485742](https://www.nzx.com/announcements/485742)), reopen condition 2 of the deep dive. New this week: independent director Tony Carter bought 4,000 shares on market on 18 and 21 December for NZ$28,586, about NZ$7.15 ([NZX 486080](https://www.nzx.com/announcements/486080)).
- Why the price could be wrong: the deep dive put a control proposal at about 10% (about 4% from Umios); a seat on the board is the step Umios took before control in its minority-first record, and the price is up only about 5% since the deep dive's NZ$6.65.
- Hard floor: none in the assets; the deep dive's "nothing happens" value is NZ$6.10 (listed value NZ$5.90 to NZ$6.60), 13% below today's price.
- What Cam might read better: a regulated business (fishing quota, and Fisheries Act consent for any overseas stake of 25% or more) and what ministers would allow.
- The question: with a Umios director now on the board, how much does the chance of a Umios proposal in the next 12 to 18 months rise, given its 12-month top-up promise to Ngāi Tahu, the High Liner deal and the quota consent, and does that clear the special situation bar at NZ$7.00?

## 4. ASX:FWD, Fleetwood (reopened 12 December, carried)

- Price A$1.96, market value about A$175m ([ASX company data](https://asx.api.markitdigital.com/asx-research/1.0/companies/FWD/header)).
- Where found: the watch list, below the deep dive's A$2.00 ordinary-pick trigger with the Rio Tinto award still pending. No release this week.
- Why the price could be wrong: the market is pricing the Rio Tinto Karratha award at about the file's own chances, so below A$2.00 the expected gain to 30 April 2027 moves just above the minimum; the file says the margin is inside the error of its chances.
- Hard floor: partly. Adjusted net cash of about A$34.3m before the A$20m Red Dog loan (about 36c a share); if Rio Tinto goes elsewhere the file's value is A$1.12 (research/picks/FWD.md).
- What Cam might read better: a contract-driven accommodation business where a council approval (Searipple's land tenure) and one customer decide the value.
- The question: does Rio Tinto award Fleetwood at least about 700 rooms for five years at A$40m a year or more, and does the deep dive's split after an award still hold at A$1.96?

## 5. ASX:GDF, Garda Property Group (reopened 12 December, lapses 30 December)

- Price A$1.09, market value about A$235m ([ASX company data](https://asx.api.markitdigital.com/asx-research/1.0/companies/GDF/header)).
- Where found: the watch list, at its A$1.08 trigger before the December distribution of 9.42c (3.42c ordinary, 6.0c special) goes ex on 30 December, paid 15 January ([Appendix 3A.1, 4 Dec](https://announcements.asx.com.au/asxpdf/20261204/pdf/077g6xq02gdk2m.pdf)). No release this week.
- Why the price could be wrong: after the December distribution the price is about 0.7 times a book of cash and loans (A$1.408 fully diluted after both specials, research/picks/GDF.md), while the business pays 12.5c a year in guidance.
- Hard floor: the book is cash and a loan book, but one borrower group has about half the loan limits, so the floor is only as good as that loan (research/picks/GDF.md).
- What Cam might read better: little beyond the property cycle; the question is credit risk in a concentrated construction loan book.
- The question: how good is the loan book, above all the largest borrower group's A$95.9m of limits, and how much cash comes back to holders and when? The red team said a review, not a card. With almost no trading days left before the ex-date the reopen will almost certainly lapse (about A$0.99 after).

## 6. ASX:DSK, Dusk Group (reopened 5 December, carried)

- Price A$0.665, market value about A$41m ([ASX company data](https://asx.api.markitdigital.com/asx-research/1.0/companies/DSK/header)).
- Where found: the watch list, below its A$0.68 trigger; no announcement since the CFO's resignation ([26 Nov](https://announcements.asx.com.au/asxpdf/20261126/pdf/0773tpqw55zkxt.pdf)).
- Why the price could be wrong: the file's outcomes (A$0.48, A$0.75, A$1.02 at 30%, 50%, 20%) give about A$0.72, so below A$0.68 the expected gain clears the minimum with nothing else changing.
- Hard floor: partly. Net cash of about A$17.3m at June 2026, about 28c a share, less an ACCC button battery penalty the file puts at about A$8m with costs (research/picks/DSK.md).
- What Cam might read better: a multi-site specialty retailer straight after Christmas; whether like-for-like growth of 7.2% to mid-October carried through the peak weeks.
- The question: does the Christmas half reach the middling case (about 9% growth in first-half profit), with a penalty near A$8m rather than City Beach's A$14m?

## 7. ASX:ASG, Autosports Group (reopened 21 November, carried)

- Price A$0.805, market value about A$176m ([ASX company data](https://asx.api.markitdigital.com/asx-research/1.0/companies/ASG/header)).
- Where found: the watch list, reopened when the AGM gave H1 FY27 revenue of A$1.70bn to A$1.75bn and no profit figure ([AGM addresses, 20 Nov](https://announcements.asx.com.au/asxpdf/20261120/pdf/076ty2jd0cjwxt.pdf)). New this week: the founding Pagent family's trust bought 63,200 shares on market at A$0.79 and A$0.80 on 16 and 17 December ([Appendix 3Y, 21 Dec](https://announcements.asx.com.au/asxpdf/20261221/pdf/07829gpf3mrcxq.pdf)), about A$50k against 105.7m shares already held: a small buy with their own money after the fall.
- Why the price could be wrong: on the file's cautious chances (40% A$0.60, 45% A$1.23, 15% A$1.88) the expected price is about A$1.08, some 34% above today's before costs, if prestige brands hold up better than Peter Warren's volume brands.
- Hard floor: none, and debt is the risk: each 0.25% on rates costs about A$3m a year in interest (AGM addresses).
- What Cam might read better: a multi-site prestige car dealer network; whether Peter Warren's expected H1 loss from Chinese entrants pricing hard ([PWR, 23 Nov](https://announcements.asx.com.au/asxpdf/20261123/pdf/076xmwpxsn7x5v.pdf)) reaches the prestige end.
- The question: is H1 normalised profit above or below A$20m? Below it, the file's kill condition applies.

## 8. ASX:ATG, Articore Group (reopened 10 November, carried)

- Price A$0.29, market value about A$86m ([ASX company data](https://asx.api.markitdigital.com/asx-research/1.0/companies/ATG/header)).
- Where found: the watch list (closed at its A$0.345 trigger on 10 November). No announcement this week.
- Why the price could be wrong: on the deep dive's outcomes (A$0.22, A$0.39, A$0.55 at 30%, 50%, 20%) the expected price is about A$0.37, some 28% above today's before costs, with no company news behind the fall.
- Hard floor: none. The cash is customer float (research/picks/ATG.md); the bad case is about 24% below today's price, inside the value test's limit.
- What Cam might read better: an online marketplace whose profit comes from cost cuts; whether cutting paid marketing is shrinking the customer base.
- The question: is gross profit after paid marketing holding at -4% to +3% in constant currency through the Christmas quarter?

## 9. ASX:SMG, Seven Media Group, formerly Southern Cross Media (reopened 17 November, carried)

- Price A$0.39, market value about A$187m ([ASX company data](https://asx.api.markitdigital.com/asx-research/1.0/companies/SMG/header)).
- Where found: the watch list (closed A$0.44 on 16 November, at its trigger). Nothing announced since 20 November.
- Why the price could be wrong: the deep dive's outcomes (A$0.30, A$0.46, A$0.66 at 30%, 45%, 25%) give about A$0.46, some 18% above today's, with the Stokes group at 23.19% and able to buy another 3% from about 17 February 2027 (research/picks/SXL.md).
- Hard floor: none. Net debt of about A$363m against the market value means each A$10m of EBITDA is worth about 8.4c a share either way.
- What Cam might read better: radio and regional TV under the limits on wagering advertising from 1 January 2027, a rule change in his own field that starts next week.
- The question: does the cost programme hold first-half EBITDA at A$96m or more against a shrinking TV ad market, the end of Google news payments and the loss of wagering ads?

## 10. ASX:OFX, OFX Group (carried)

- Price A$0.355, market value about A$84m ([ASX company data](https://asx.api.markitdigital.com/asx-research/1.0/companies/OFX/header)).
- Where found: the sweep's special situations list (a failed deal). On 14 December the board ended its strategic review and its talks with Equals, having "still not received a funded and binding offer" ([14 Dec](https://announcements.asx.com.au/asxpdf/20261214/pdf/077stfc1nl2cdg.pdf)). Ryder Capital bought on market to 10.17% on 18 November at about 41c ([form 604, 19 Nov](https://announcements.asx.com.au/asxpdf/20261119/pdf/076t9j2sn01w4s.pdf)). No announcement this week; down 3%.
- Why the price could be wrong: holders who bought for the deal have no reason to stay, and the price is about 1.8 times the company's own net available cash, with A$15m a year of cost cuts made and the board guiding to an underlying profit in the second half of FY27 (14 Dec).
- Hard floor: possibly. Unaudited net available cash of A$45.6m at the end of October, about 19.6c a share (14 Dec); a deep dive would have to check how much of it a payments company must hold for regulators and clients.
- What Cam might read better: little directly; a regulated payments business after a cyber incident, where the question is client retention.
- The question: why did Equals fail to fund a deal it had done due diligence on (the business, the cyber incident or Equals' own money), and what does OFX earn on its own once the A$15m of savings land?

## Last week's list

None of the ten was chosen for a deep dive this week (no new file in research/picks, research/against, research/debate or research/cards since 19 December). Price moves are from the quotes used on 19 December and 26 December.

- SAN, Sanford: reopened, not yet re-run; NZ$7.10 to NZ$7.00 (-1%); a director bought 4,000 shares. Kept.
- FWD, Fleetwood: reopened, not yet re-run; A$1.95 to A$1.96 (+1%), no news. Kept.
- GDF, Garda: reopened, not yet re-run; A$1.075 to A$1.09 (+1%), no news; lapses 30 December. Kept.
- DSK, Dusk: reopened, not yet re-run; A$0.665 to A$0.665 (0%), no news. Kept.
- ASG, Autosports: reopened, not yet re-run; A$0.79 to A$0.805 (+2%); the Pagent family bought on market. Kept.
- ATG, Articore: reopened, not yet re-run; A$0.30 to A$0.29 (-3%), no news. Kept.
- SMG, Seven Media: reopened, not yet re-run; A$0.375 to A$0.39 (+4%), no news. Kept.
- PXA, PEXA: passed over; A$7.19 to A$7.14 (-1%); left the S&P/ASX 200 on 21 December, State Street down to 5.12%. Dropped: the index selling looks absorbed.
- OFX, OFX Group: passed over; A$0.365 to A$0.355 (-3%), no news. Kept.
- MCP, McPherson's: passed over; A$0.15 to A$0.15 (0%), no news. Dropped for room.

Sources: every link above; research/picks/INDEX.md note 18 for the watch-list check, with the links for each company's releases this week.
