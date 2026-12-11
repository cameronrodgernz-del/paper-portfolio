# Research candidates, 12 December 2026

The weekly research sweep (rulebook section 5a, docs/RESEARCH_TASK.md). Places to look for the next company, not buy signals: one company is chosen in chat, then the case for, the case against, the debate and Cam's decision. This is a simulation and not financial advice.

**The ASX screen data is out of date and needs refreshing.** Norgate's whole-market export is still as of 30 October 2026, 43 days old today and past the six-week limit (it passed on 11 December). The ASX screen's prices, values, 12-month moves and the ASIC share counts and shorts that come with it are therefore six weeks stale. Please refresh the Norgate export (tools/norgate_export.py) before the sweep of 19 December.

Data dates:
- ASX screen: Norgate's export as of 30 October 2026 (stale, see above). NZX screen: closes to 3 December 2026 (src/research_screen.py rerun 11 December UTC).
- Exchanges' company data fetched again on 12 December NZ time (tools/research_company_data.py: 371 ASX companies and 76 NZX instruments, no refusals, 5 ASX companies with a missing part).
- Ranking: reports/research_rank.md (598 on the screen, 249 ranked, 37 special situations). Sweep: reports/research_sweep.md, run dated 12 December so that this week's announcements count (the script's default date is the screen's latest as-of date, 3 December, which would leave out everything since): 246 tagged, 29 software companies left out. Substantial holder builds are from the last run of tools/holder_notices.py, not refreshed this week.
- Prices quoted below: the ASX's own company data (last trade on Friday 11 December) and NZX closes of 11 December. The stored closes in data/prices still stop at 16 November because the nightly job has failed its rate test since 17 November.
- Announcements read from the ASX announcements pages, the NZX announcements pages and the NZX API on 12 December 2026 (NZ time).

Two watch-list companies reopened this week, both on a price hit with the rest of their file's conditions met: Fleetwood (FWD) at A$1.96, with the Rio Tinto award still pending, and Garda Property (GDF) at A$1.08, before its December special goes ex on 30 December (research/picks/INDEX.md, note 16). Two more hit their prices but don't reopen: Radius Care (RAD, NZ$0.385), because its first-half result missed the "in line" band on net bank debt (NZ$90.5m against NZ$88m or less), and Helloworld (HLO, A$1.25), because Flight Centre is still down 12% since 6 November, so the fall is the sector's.

Left out on the rules or on reading: live deal targets (the deal sleeve's list), Cam's excluded list (empty, confirmed 8 Nov), software, and companies deep-dived since early September unless reopened or moved 15% or more. The top of the sweep is again mostly explorers, developers and drug companies that have raised money while losing it (Lotus, Peninsula, True North Copper, Recce, Starpharma, Kalamazoo, Proteomics); their bad case is another raising and there's no floor. Director notices on the new names were token buys: two Brookside Energy directors bought 30,000 shares each for about A$9,300 and A$7,800 ([Prentice, 27 Nov](https://announcements.asx.com.au/asxpdf/20261201/pdf/077b0rt98nk9v1.pdf), [Fry, 25 Nov](https://announcements.asx.com.au/asxpdf/20261127/pdf/07757dhgzvv3l7.pdf)). Cettire, The Warehouse and Metro Mining are dropped for room this week, not on a reading.

Also seen this week, not kept:
- KMD Brands (NZX:KMD, NZ$2.12): the Bluestar talks ended in late November, but an unidentified holder is building. New Gravel Pty Ltd, about 6.2% in September, lodged a handwritten change notice on 10 December which, read by OCR and so to be checked by hand, shows about 2.05m more shares bought between 25 November and 10 December for about 3.59m (about 1.75 each, in A$ on the earlier form's pattern), taking it to roughly 11% to 12% ([NZX 485383](https://www.nzx.com/announcements/485383)). FirstCape also went back above 5% on 9 December ([NZX 485356](https://www.nzx.com/announcements/485356)). Index funds sell before the open on 21 December, when KMD leaves the S&P/NZX 50. Not kept because the deep dive (8 Nov, at NZ$2.10) is inside three months and the price hasn't moved 15%; but if Cam wants a special situation, this holder build into a forced index sale is the one to look at.
- MGX Resources (ASX:MGX, A$0.285): on 10 December it made a non-binding cash-or-scrip proposal for its Central Tanami partner Tanami Gold at 8c cash or one MGX share for 3.5 ([MGX release](https://announcements.asx.com.au/asxpdf/20261210/pdf/077p44j2vx4t7y.pdf)). That is a purchase inside Central Tanami, which the watch condition allows, but the price is above the A$0.255 trigger. Not reopened.
- Zip's proposed split of its Australian and US businesses ([2 Dec](https://www.marketindex.com.au/asx/zip/announcements/proposed-demerger-and-2q27-trading-update-2A1714335)) and Westgold's planned spin-out of non-core assets are large-company demergers with no date yet; noted for when the documents arrive.

## 1. ASX:FWD, Fleetwood (reopened this week)

- Price A$1.96, market value about A$177m ([ASX company data](https://asx.api.markitdigital.com/asx-research/1.0/companies/FWD/header)).
- Where found: the watch list. The last trade, A$1.96, is below the deep dive's A$2.00 ordinary-pick trigger (research/picks/FWD.md, written at A$2.04 on 8 Nov), and nothing has been announced since the AGM except UBS's substantial holding coming and going ([form 605, 19 Nov](https://announcements.asx.com.au/asxpdf/20261119/pdf/076tlphcqlpxnx.pdf)). Rio Tinto's Karratha award is still pending.
- Why the price could be wrong: the market is pricing the Rio Tinto award at about the file's own chances, so at A$1.96 the expected gain to 30 April 2027 moves from just short of the minimum to just above it, with nothing else changed; the file says the margin is inside the error of its chances.
- Hard floor: partly. Adjusted net cash of about A$34.3m before the A$20m Red Dog loan (about 36c a share), and if Rio Tinto goes elsewhere the file's middling value is A$1.12 (research/picks/FWD.md, from the FY26 accounts and the Camec sale).
- What Cam might read better: a regulated, contract-driven accommodation business where a council approval (Searipple's land tenure) and one customer decide the value.
- The question: does Rio Tinto award Fleetwood at least about 700 rooms for five years at A$40m a year or more, and does the deep dive's 20/45/35 split after an award still hold at A$1.96?

## 2. ASX:GDF, Garda Property Group (reopened this week)

- Price A$1.08, market value about A$240m ([ASX company data](https://asx.api.markitdigital.com/asx-research/1.0/companies/GDF/header)).
- Where found: the watch list. The last trade is at the A$1.08 trigger, before the December distribution goes ex on 30 December. That distribution is 9.42c: 3.42c ordinary and a 6.0c special, paid 15 January 2027 ([Appendix 3A.1, 4 Dec](https://announcements.asx.com.au/asxpdf/20261204/pdf/077g6xq02gdk2m.pdf)). The file assumed a 7.3c December special, so 1.3c of the 10c total has moved to a later quarter. The AGM brought no buyback ([chair's address, 26 Nov](https://announcements.asx.com.au/asxpdf/20261126/pdf/0773fm1pthr0xl.pdf)).
- Why the price could be wrong: after the December distribution the price is about 0.7 times a book of cash and loans (A$1.408 fully diluted after both specials, research/picks/GDF.md), while the business pays 12.5c a year in guidance.
- Hard floor: the book is cash and a loan book (pro forma cash A$176.6m and loans A$140.1m before the specials, from the asset sale presentation, research/picks/GDF.md), but one borrower group has about half the loan limits, so the floor is only as good as that loan.
- What Cam might read better: little beyond the property cycle; the question is credit risk in a concentrated construction loan book.
- The question: how good is the loan book, above all the largest borrower group's A$95.9m of limits, and how much cash comes back to holders and when? The red team said a review, not a card.

## 3. ASX:DSK, Dusk Group (reopened 5 December)

- Price A$0.68, market value about A$42m ([ASX company data](https://asx.api.markitdigital.com/asx-research/1.0/companies/DSK/header)).
- Where found: the watch list. Reopened last week at its A$0.68 trigger; unchanged this week with no announcement since the CFO's resignation ([26 Nov](https://announcements.asx.com.au/asxpdf/20261126/pdf/0773tpqw55zkxt.pdf)).
- Why the price could be wrong: the file's outcomes (A$0.48, A$0.75, A$1.02 at 30%, 50%, 20%) give about A$0.72, so at A$0.68 the expected gain clears the minimum with nothing else changing.
- Hard floor: partly. Net cash of about A$17.3m at June 2026 after the final dividend, about 28c a share, less an ACCC button battery penalty the file puts at about A$8m with costs (research/picks/DSK.md, from the FY26 accounts).
- What Cam might read better: a multi-site specialty retailer in its Christmas half; whether like-for-like growth of 7.2% to mid-October carries through.
- The question: does the Christmas half reach the middling case (about 9% growth in first-half profit), with a penalty near A$8m rather than City Beach's A$14m?

## 4. NZX:MFB, My Food Bag (reopened 5 December)

- Price NZ$0.285, market value about NZ$73m on 254.5m shares (NZX close of 11 December).
- Where found: the watch list. Reopened last week at NZ$0.29 inside the month after an in-line 1H27 result ([NZX 483956, 19 Nov](https://www.nzx.com/announcements/483956)); a little lower this week with no announcement. The month after the result ends about 18 December, so the reopen lapses unless it is taken up by then.
- Why the price could be wrong: the deep dive's middling value was NZ$0.305 plus dividends (research/picks/NZ_MFB.md), and the half that followed was at the top of the middling case on cash (free cash flow NZ$5.8m, all bank debt repaid).
- Hard floor: none in the assets; no bank debt and NZ$1.0m of cash at 30 September ([NZX 483956](https://www.nzx.com/announcements/483956)).
- What Cam might read better: a New Zealand consumer subscription business; how far supermarket meal ranges reach into it as household budgets stay tight.
- The question: at 28.5c, does the business on its first-half run rate clear the value test, and would a 2027 capital return come from cash or from new borrowing?

## 5. ASX:ASG, Autosports Group (reopened 21 November)

- Price A$0.82, market value about A$177m ([ASX company data](https://asx.api.markitdigital.com/asx-research/1.0/companies/ASG/header)).
- Where found: the watch list, reopened on 21 November when the AGM gave H1 FY27 revenue of A$1.70bn to A$1.75bn and no profit figure ([AGM addresses, 20 Nov](https://announcements.asx.com.au/asxpdf/20261120/pdf/076ty2jd0cjwxt.pdf)). Nothing announced since the CEO's plan rights on 3 December. Tops the value ranking this week (7.5 times earnings, 0.33 times book, reports/research_rank.md).
- Why the price could be wrong: on the file's cautious chances (40% A$0.60, 45% A$1.23, 15% A$1.88) the expected price is about A$1.08, some 31% above today's before costs, if prestige brands hold up better than Peter Warren's volume brands.
- Hard floor: none, and debt is the risk: each 0.25% on rates costs about A$3m a year in interest (AGM addresses).
- What Cam might read better: a multi-site prestige car dealer network; whether Peter Warren's expected H1 loss from Chinese entrants pricing hard ([PWR, 23 Nov](https://announcements.asx.com.au/asxpdf/20261123/pdf/076xmwpxsn7x5v.pdf)) reaches the prestige end.
- The question: is H1 normalised profit above or below A$20m? Below it, the file's kill condition applies.

## 6. ASX:ATG, Articore Group (reopened 10 November)

- Price A$0.315, market value about A$94m ([ASX company data](https://asx.api.markitdigital.com/asx-research/1.0/companies/ATG/header)).
- Where found: the watch list (closed at its A$0.345 trigger on 10 November). The only releases this week are a director's restricted stock units converting in lieu of fees ([Appendix 3Y, 7 Dec](https://announcements.asx.com.au/asxpdf/20261207/pdf/077kd57zghsxh9.pdf)) and plan paperwork; down 6% on the week.
- Why the price could be wrong: on the deep dive's outcomes (A$0.22, A$0.39, A$0.55 at 30%, 50%, 20%) the expected price is about A$0.37, some 18% above today's before costs, with no company news behind the fall.
- Hard floor: none. The cash is customer float (research/picks/ATG.md); the bad case is about 30% below today's price, on the edge of the value test.
- What Cam might read better: an online marketplace whose profit comes from cost cuts; whether cutting paid marketing is shrinking the customer base.
- The question: is gross profit after paid marketing holding at -4% to +3% in constant currency through the Christmas quarter?

## 7. ASX:SMG, Seven Media Group, formerly Southern Cross Media (reopened 17 November)

- Price A$0.395, market value about A$189m ([ASX company data](https://asx.api.markitdigital.com/asx-research/1.0/companies/SMG/header)).
- Where found: the watch list (closed A$0.44 on 16 November, at its trigger). Nothing announced since the plan paperwork of 20 November ([Appendix 3Y](https://announcements.asx.com.au/asxpdf/20261120/pdf/076vwsc9ndzv0l.pdf)); down 4% on the week.
- Why the price could be wrong: the deep dive's outcomes (A$0.30, A$0.46, A$0.66 at 30%, 45%, 25%) give about A$0.46, some 17% above today's, with the Stokes group at 23.19% and able to buy another 3% from about 17 February 2027 (research/picks/SXL.md).
- Hard floor: none. Net debt of about A$363m against the market value means each A$10m of EBITDA is worth about 8.4c a share either way.
- What Cam might read better: radio and regional TV under the limits on wagering advertising from 1 January 2027, a rule change in his own field.
- The question: does the cost programme hold first-half EBITDA at A$96m or more against a shrinking TV ad market and the end of Google news payments?

## 8. ASX:PXA, PEXA Group

- Price A$6.78, market value about A$1.21bn ([ASX company data](https://asx.api.markitdigital.com/asx-research/1.0/companies/PXA/header)).
- Where found: a rule change and a forced seller, both still ahead. S&P removes PEXA from the S&P/ASX 200 before the open on 21 December ([S&P DJI, 4 Dec](https://announcements.asx.com.au/asxpdf/20261204/pdf/077h7yjldggg1d.pdf)), after IPART's final report recommended cutting PEXA Exchange's regulated revenue by about 16%, about A$50m a year from FY28, with ARNECC to decide in the second half of FY27 ([PEXA, 18 Nov](https://announcements.asx.com.au/asxpdf/20261118/pdf/076qhyvxz312ml.pdf)). This week's releases are plan paperwork only. Up 4% on the week.
- Why the price could be wrong: index funds must sell a regulated monopoly (about 90% of Australian property settlements) into 21 December after the fee cut is public and smaller than the draft, while transfer volumes are at a cyclical low (1Q27 transfers down 15.2%, [11 Nov](https://announcements.asx.com.au/asxpdf/20261111/pdf/076gg2t2yjc7wz.pdf)).
- Hard floor: none in assets. FY26 group EBITDA A$151.7m, free cash flow A$93.5m, net debt 1.0 times EBITDA ([FY26 results](https://announcements.asx.com.au/asxpdf/20260828/pdf/073cr30kn9sfbq.pdf)).
- What Cam might read better: a regulated business facing a price review: how ARNECC and the state registrars usually treat an IPART recommendation.
- The question: what does PEXA Exchange earn after ARNECC's decision and a normal year of transfers, and is the A$50m cut the worst case or the starting point?

## 9. ASX:GEM, G8 Education (a special situation)

- Price A$0.17, market value about A$129m ([ASX company data](https://asx.api.markitdigital.com/asx-research/1.0/companies/GEM/header)).
- Where found: the 12 November non-binding A$0.26 cash scheme proposal from Majority Capital Partners, with up to six weeks' exclusivity and the directors intending to recommend a binding deal ([process deed](https://announcements.asx.com.au/asxpdf/20261112/pdf/076j2yjqrjg2r6.pdf)), backed by Allan Gray, manager of 19.59% ([13 Nov](https://announcements.asx.com.au/asxpdf/20261113/pdf/076kwhtf32hxfv.pdf)). Nothing announced since apart from a buy-back paperwork update on 24 November. Exclusivity runs to about 24 December.
- Why the price could be wrong: at A$0.17 against A$0.26 the market prices a little under a 50% chance of a binding deal (taking the deep dive's middling A$0.09 as "nothing happens"), with the board and the largest holder on side.
- Hard floor: none in the assets (A$0.04 to A$0.20 on its own, research/picks/GEM.md). The deep dive was written at A$0.10, so the price has moved far more than 15% since.
- What Cam might read better: a regulated childcare network under a Fair Work Ombudsman case and covenant waivers; what a buyer's due diligence will find.
- The question: what are the odds Majority Capital signs at or near A$0.26 by the end of exclusivity, and where does G8 trade if it walks?

## 10. ASX:MCP, McPherson's (new this week)

- Price A$0.15, market value about A$22m on 143.9m shares ([ASX company data](https://asx.api.markitdigital.com/asx-research/1.0/companies/MCP/header)).
- Where found: the sweep (a substantial holder left, 10 December). Two fund managers sold out of a tiny company in a week: Pinnacle sold 5.27m shares on market on 4 December for A$841,130, about 16c ([form 605, 8 Dec](https://announcements.asx.com.au/asxpdf/20261208/pdf/077m4jptxcgswk.pdf)), and Spheria, which held 10.47%, cut to 5.04% by 4 December ([form 604, 8 Dec](https://announcements.asx.com.au/asxpdf/20261208/pdf/077m4b4f3dm6sp.pdf)) and sold the last 7.25m on 8 December for A$1,155,154, about 15.9c ([form 605, 10 Dec](https://announcements.asx.com.au/asxpdf/20261210/pdf/077q1jr3nl02zv.pdf)). Then, on 9 December, a cyber incident stopped the company filling orders; it was contained by 10 December and systems are being restored, with the financial impact not yet known ([10 Dec](https://announcements.asx.com.au/asxpdf/20261210/pdf/077pjg7zpnkhzy.pdf)).
- Why the price could be wrong: at least 14% of the register was sold by two funds in a week, all of it before the cyber news, in a company too small for them to keep, and the market value is well under half of book.
- Hard floor: possibly. The ASX's key statistics show total assets of A$96.9m against liabilities of A$45.1m (about 36c a share of book) and an enterprise value of about A$22.7m, so little net debt ([ASX key statistics](https://asx.api.markitdigital.com/asx-research/1.0/companies/MCP/key-statistics)); but much of the book is likely brands, and the company has lost money four years running (FY26 revenue A$118.3m, net loss A$20.3m, same source). The deep dive would have to strip out the intangibles.
- What Cam might read better: an Australian health and beauty brand house (Manicare, Swisspers, Lady Jayne, Dr. LeWinn's) selling through pharmacies and supermarkets; whether those brands keep their shelf space.
- The question: after the write-downs, what is the tangible book and the cash cost of the turnaround, and is a raising (the usual bad case for a loss-maker this size) avoidable?

## Last week's list

None of the ten was chosen for a deep dive this week (no new file in research/picks, research/against, research/debate or research/cards since 5 December). Price moves are from the quotes used on 5 December and 12 December.

- DSK, Dusk Group: reopened, not yet re-run; A$0.68 to A$0.68 (0%), no news. Kept.
- MFB, My Food Bag: reopened, not yet re-run; NZ$0.29 to NZ$0.285 (-2%), no news; the reopen lapses about 18 December. Kept.
- ATG, Articore: reopened, not yet re-run; A$0.335 to A$0.315 (-6%), plan paperwork only. Kept.
- ASG, Autosports: reopened, not yet re-run; A$0.825 to A$0.82 (-1%), no news. Kept.
- SMG, Seven Media: reopened, not yet re-run; A$0.41 to A$0.395 (-4%), no news. Kept.
- PXA, PEXA: passed over; A$6.51 to A$6.78 (+4%), plan paperwork only. Kept.
- GEM, G8 Education: passed over; A$0.175 to A$0.17 (-3%), no news. Kept.
- CTT, Cettire: passed over; A$0.26 to A$0.28 (+8%); the only new notice is the founder's 30.5m performance rights approved at the AGM ([Appendix 3Y, 27 Nov](https://announcements.asx.com.au/asxpdf/20261127/pdf/077611tncg58wx.pdf)), not a purchase. Dropped for room.
- WHS, The Warehouse: passed over; NZ$0.72 to NZ$0.735 (+2%); a director bought 5,000 shares for NZ$3,700 on 3 December ([NZX 485275](https://www.nzx.com/announcements/485275)). Dropped for room.
- MMI, Metro Mining: passed over; A$0.955 to A$0.95 (-1%), no news since the November shipping update. Dropped for room.
