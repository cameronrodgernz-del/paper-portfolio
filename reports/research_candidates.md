# Research candidates, 19 December 2026

The weekly research sweep (rulebook section 5a, docs/RESEARCH_TASK.md). Places to look for the next company, not buy signals: one company is chosen in chat, then the case for, the case against, the debate and Cam's decision. This is a simulation and not financial advice.

**The ASX screen data is still out of date and needs refreshing.** Norgate's whole-market export is as of 30 October 2026, 50 days old today and past the six-week limit since 11 December. The ASX screen's prices, values, 12-month moves and the ASIC share counts and shorts that come with it are seven weeks stale, so the sweep's "below high" figures and scores lean on old prices. Please refresh the Norgate export (tools/norgate_export.py) before the sweep of 26 December.

Data dates:
- ASX screen: Norgate's export as of 30 October 2026 (stale, see above). NZX screen: stored closes to 3 December 2026 (src/research_screen.py run 19 December NZ time).
- Exchanges' company data fetched again on 19 December NZ time (tools/research_company_data.py: 372 ASX companies and 76 NZX instruments, no refusals reported).
- Ranking: reports/research_rank.md (599 on the screen, 250 ranked, 37 special situations). Substantial holder builds: tools/holder_notices.py rerun this week (211 new notices read, 54 builds, reports/holder_builds.md). Sweep: reports/research_sweep.md, run dated 19 December so this week's announcements count: 249 tagged, 29 software companies left out.
- Prices quoted below: the ASX's own company data (last trade on Friday 18 December) and NZX last prices of 18 December. The stored closes in data/prices still stop at 16 November because the nightly job has failed its rate test since 17 November.
- Announcements read from the ASX announcements pages, the NZX announcements pages and the NZX API on 19 December 2026 (NZ time).

One watch-list company was newly reopened this week: Sanford (SAN). The evening desk marked it on 16 December on an inference; the notice of meeting now confirms it: Hiroshi Yahata was nominated by Umios ([notice of meeting, NZX 483861](https://www.nzx.com/announcements/483861)) and elected on 16 December ([NZX 485742](https://www.nzx.com/announcements/485742)), which is the file's second reopen condition word for word. Three more hit their prices but don't reopen (Cash Converters, Zimplats, Fenix; details in research/picks/INDEX.md, note 17), and Auric's Ore Reserve came out with a grade below the file's close line.

Left out on the rules or on reading: live deal targets (the deal sleeve's list), Cam's excluded list (empty, confirmed 8 Nov), software, and companies deep-dived in the last three months unless reopened or moved 15% or more. The top of the sweep is again explorers, developers and drug companies that have raised money while losing it (Lotus, Peninsula, True North Copper, Titan, Recce, Starpharma, Kalamazoo, Caspin); their bad case is another raising and there's no floor. Aeris Resources (ASX:AIS, A$0.34, about A$495m) tops the sweep this week with about A$153m of net cash and about A$20m of restricted cash freed by a new Swiss Re bonding facility ([8 Dec](https://announcements.asx.com.au/asxpdf/20261208/pdf/077m40w6rpb8vq.pdf), [23 Nov](https://announcements.asx.com.au/asxpdf/20261123/pdf/076xqvp4080t27.pdf)), but it is a copper and gold producer whose value moves with metal prices, not a mispricing a deep dive could check; not kept. G8 Education is dropped for room (Majority Capital's exclusivity ends about 24 December; nothing announced since 24 November).

Also seen this week, not kept:
- KMD Brands (NZX:KMD, NZ$2.11; A$1.75 on the ASX): leaves the S&P/NZX 50 before the open on Monday 21 December ([S&P DJI, NZX 485049](https://www.nzx.com/announcements/485049)). New Gravel Pty Ltd lodged another handwritten form 604 on 18 December; read by OCR, so to be checked by hand, it shows a change on 16 December from about 8.26m shares to about 10.2m or more (roughly 14% of 72.0m) ([ASX, 18 Dec](https://announcements.asx.com.au/asxpdf/20261218/pdf/0780sfldcdmrmn.pdf)). FirstCape went back below 5% on 16 December after Harbour sold on market ([17 Dec](https://announcements.asx.com.au/asxpdf/20261217/pdf/077yx3j5tfdmfr.pdf)). Still inside three months of the 8 November deep dive and less than 15% from its price, so not kept, but an unidentified private buyer at about 14% into a forced index sale is the special situation to raise with Cam.
- My Food Bag (NZX:MFB, NZ$0.295): the reopen lapsed on 18 December without a re-run. Co-founder and director Cecilia Robinson's trust bought 87,583 shares on market on 11 to 14 December for NZ$24,975, about 28.5c, taking it to 19.1m shares ([NZX 485552](https://www.nzx.com/announcements/485552)). Back to watching at its NZ$0.265 value-pick price.
- Optiscan Imaging (ASX:OIL): Peters Investments went from 25.71% to 38.11% on a notice of 14 December (reports/holder_builds.md, read by OCR). A loss-making device company; not read further this week.

## 1. NZX:SAN, Sanford (reopened 16 December, confirmed this week)

- Price NZ$7.10 (NZX last, 18 Dec), market value about NZ$664m on 93.5m shares (research/picks/NZ_SAN.md).
- Where found: the watch list. A holder's nominee on the board: Umios (formerly Maruha Nichiro, 15.53%) nominated Hiroshi Yahata, managing director of its New Zealand subsidiary Maruha (N.Z.) and a director of two other Umios subsidiaries, and the board recommended him as a non-independent director ([notice of meeting, 17 Nov, NZX 483861](https://www.nzx.com/announcements/483861)). Holders elected him on 16 December ([results, NZX 485742](https://www.nzx.com/announcements/485742)); his initial disclosure followed on 17 December ([NZX 485808](https://www.nzx.com/announcements/485808)). The deep dive's reopen condition 2 says "a Umios nominee in the notice of meeting ... re-run at once with the good chance raised" (research/picks/NZ_SAN.md).
- Why the price could be wrong: the deep dive put a control proposal at about 10% (about 4% from Umios); a seat on the board is the step Umios took before control in its minority-first record, and the price is up only about 7% since the deep dive's NZ$6.65.
- Hard floor: none in the assets; the deep dive's "nothing happens" value is NZ$6.10 (listed value NZ$5.90 to NZ$6.60), 14% below today's price.
- What Cam might read better: a regulated business (fishing quota, and Fisheries Act consent for any overseas stake of 25% or more) and what ministers would allow.
- The question: with a Umios director now on the board, how much does the chance of a Umios proposal in the next 12 to 18 months rise, given its 12-month top-up promise to Ngāi Tahu, the High Liner deal and the quota consent, and does that clear the special situation bar at NZ$7.10?

## 2. ASX:FWD, Fleetwood (reopened 12 December)

- Price A$1.95, market value about A$173m ([ASX company data](https://asx.api.markitdigital.com/asx-research/1.0/companies/FWD/header)).
- Where found: the watch list, below the deep dive's A$2.00 ordinary-pick trigger with the Rio Tinto award still pending. The only release since last week is plan paperwork ([cessation of securities, 18 Dec](https://announcements.asx.com.au/asxpdf/20261218/pdf/0780t7pmlk850k.pdf)).
- Why the price could be wrong: the market is pricing the Rio Tinto Karratha award at about the file's own chances, so below A$2.00 the expected gain to 30 April 2027 moves just above the minimum; the file says the margin is inside the error of its chances.
- Hard floor: partly. Adjusted net cash of about A$34.3m before the A$20m Red Dog loan (about 36c a share); if Rio Tinto goes elsewhere the file's value is A$1.12 (research/picks/FWD.md).
- What Cam might read better: a contract-driven accommodation business where a council approval (Searipple's land tenure) and one customer decide the value.
- The question: does Rio Tinto award Fleetwood at least about 700 rooms for five years at A$40m a year or more, and does the deep dive's split after an award still hold at A$1.95?

## 3. ASX:GDF, Garda Property Group (reopened 12 December)

- Price A$1.075, market value about A$233m ([ASX company data](https://asx.api.markitdigital.com/asx-research/1.0/companies/GDF/header)).
- Where found: the watch list, at its A$1.08 trigger before the December distribution of 9.42c (3.42c ordinary, 6.0c special) goes ex on 30 December, paid 15 January ([Appendix 3A.1, 4 Dec](https://announcements.asx.com.au/asxpdf/20261204/pdf/077g6xq02gdk2m.pdf)). Only plan paperwork since ([14 Dec](https://announcements.asx.com.au/asxpdf/20261214/pdf/077tc824z1rk9g.pdf)).
- Why the price could be wrong: after the December distribution the price is about 0.7 times a book of cash and loans (A$1.408 fully diluted after both specials, research/picks/GDF.md), while the business pays 12.5c a year in guidance.
- Hard floor: the book is cash and a loan book, but one borrower group has about half the loan limits, so the floor is only as good as that loan (research/picks/GDF.md).
- What Cam might read better: little beyond the property cycle; the question is credit risk in a concentrated construction loan book.
- The question: how good is the loan book, above all the largest borrower group's A$95.9m of limits, and how much cash comes back to holders and when? The red team said a review, not a card. The reopen lapses when the distribution goes ex on 30 December (about A$0.986 after).

## 4. ASX:DSK, Dusk Group (reopened 5 December)

- Price A$0.665, market value about A$41m ([ASX company data](https://asx.api.markitdigital.com/asx-research/1.0/companies/DSK/header)).
- Where found: the watch list, below its A$0.68 trigger; no announcement since the CFO's resignation ([26 Nov](https://announcements.asx.com.au/asxpdf/20261126/pdf/0773tpqw55zkxt.pdf)).
- Why the price could be wrong: the file's outcomes (A$0.48, A$0.75, A$1.02 at 30%, 50%, 20%) give about A$0.72, so below A$0.68 the expected gain clears the minimum with nothing else changing.
- Hard floor: partly. Net cash of about A$17.3m at June 2026, about 28c a share, less an ACCC button battery penalty the file puts at about A$8m with costs (research/picks/DSK.md).
- What Cam might read better: a multi-site specialty retailer in its Christmas half; whether like-for-like growth of 7.2% to mid-October carries through.
- The question: does the Christmas half reach the middling case (about 9% growth in first-half profit), with a penalty near A$8m rather than City Beach's A$14m?

## 5. ASX:ASG, Autosports Group (reopened 21 November)

- Price A$0.79, market value about A$169m ([ASX company data](https://asx.api.markitdigital.com/asx-research/1.0/companies/ASG/header)).
- Where found: the watch list, reopened when the AGM gave H1 FY27 revenue of A$1.70bn to A$1.75bn and no profit figure ([AGM addresses, 20 Nov](https://announcements.asx.com.au/asxpdf/20261120/pdf/076ty2jd0cjwxt.pdf)). Nothing announced since 3 December; down 4% on the week.
- Why the price could be wrong: on the file's cautious chances (40% A$0.60, 45% A$1.23, 15% A$1.88) the expected price is about A$1.08, some 37% above today's before costs, if prestige brands hold up better than Peter Warren's volume brands.
- Hard floor: none, and debt is the risk: each 0.25% on rates costs about A$3m a year in interest (AGM addresses).
- What Cam might read better: a multi-site prestige car dealer network; whether Peter Warren's expected H1 loss from Chinese entrants pricing hard ([PWR, 23 Nov](https://announcements.asx.com.au/asxpdf/20261123/pdf/076xmwpxsn7x5v.pdf)) reaches the prestige end.
- The question: is H1 normalised profit above or below A$20m? Below it, the file's kill condition applies.

## 6. ASX:ATG, Articore Group (reopened 10 November)

- Price A$0.30, market value about A$85m ([ASX company data](https://asx.api.markitdigital.com/asx-research/1.0/companies/ATG/header)).
- Where found: the watch list (closed at its A$0.345 trigger on 10 November). No announcement this week.
- Why the price could be wrong: on the deep dive's outcomes (A$0.22, A$0.39, A$0.55 at 30%, 50%, 20%) the expected price is about A$0.37, some 23% above today's before costs, with no company news behind the fall.
- Hard floor: none. The cash is customer float (research/picks/ATG.md); the bad case is about 27% below today's price, inside the value test's limit but only just.
- What Cam might read better: an online marketplace whose profit comes from cost cuts; whether cutting paid marketing is shrinking the customer base.
- The question: is gross profit after paid marketing holding at -4% to +3% in constant currency through the Christmas quarter?

## 7. ASX:SMG, Seven Media Group, formerly Southern Cross Media (reopened 17 November)

- Price A$0.375, market value about A$182m ([ASX company data](https://asx.api.markitdigital.com/asx-research/1.0/companies/SMG/header)).
- Where found: the watch list (closed A$0.44 on 16 November, at its trigger). Nothing announced since 20 November; down 5% on the week.
- Why the price could be wrong: the deep dive's outcomes (A$0.30, A$0.46, A$0.66 at 30%, 45%, 25%) give about A$0.46, some 23% above today's, with the Stokes group at 23.19% and able to buy another 3% from about 17 February 2027 (research/picks/SXL.md).
- Hard floor: none. Net debt of about A$363m against the market value means each A$10m of EBITDA is worth about 8.4c a share either way.
- What Cam might read better: radio and regional TV under the limits on wagering advertising from 1 January 2027, a rule change in his own field.
- The question: does the cost programme hold first-half EBITDA at A$96m or more against a shrinking TV ad market and the end of Google news payments?

## 8. ASX:PXA, PEXA Group

- Price A$7.19, market value about A$1.22bn ([ASX company data](https://asx.api.markitdigital.com/asx-research/1.0/companies/PXA/header)).
- Where found: a rule change and a forced seller. S&P removes PEXA from the S&P/ASX 200 before the open on Monday 21 December ([S&P DJI, 4 Dec](https://announcements.asx.com.au/asxpdf/20261204/pdf/077h7yjldggg1d.pdf)), after IPART's final report recommended cutting PEXA Exchange's regulated revenue by about 16%, about A$50m a year from FY28, with ARNECC to decide in the second half of FY27 ([PEXA, 18 Nov](https://announcements.asx.com.au/asxpdf/20261118/pdf/076qhyvxz312ml.pdf)). No announcement since 11 December; up 6% on the week, so the index selling may already be absorbed.
- Why the price could be wrong: index funds must sell a regulated near-monopoly (about 90% of Australian property settlements) into Monday after the fee cut is public, while transfer volumes are at a cyclical low (1Q27 transfers down 15.2%, [11 Nov](https://announcements.asx.com.au/asxpdf/20261111/pdf/076gg2t2yjc7wz.pdf)).
- Hard floor: none in assets. FY26 group EBITDA A$151.7m, free cash flow A$93.5m, net debt 1.0 times EBITDA ([FY26 results](https://announcements.asx.com.au/asxpdf/20260828/pdf/073cr30kn9sfbq.pdf)).
- What Cam might read better: a regulated business facing a price review: how ARNECC and the state registrars usually treat an IPART recommendation.
- The question: what does PEXA Exchange earn after ARNECC's decision and a normal year of transfers, and is the A$50m cut the worst case or the starting point?

## 9. ASX:OFX, OFX Group (new this week)

- Price A$0.365, market value about A$81m on 232.8m shares ([ASX company data](https://asx.api.markitdigital.com/asx-research/1.0/companies/OFX/header)).
- Where found: the sweep's special situations list (a failed deal). On 14 December the board ended its strategic review and its talks with Equals (Alakazam Holdings Bidco), having "still not received a funded and binding offer" after due diligence and advanced talks on a scheme deed ([14 Dec](https://announcements.asx.com.au/asxpdf/20261214/pdf/077stfc1nl2cdg.pdf)); the original Equals proposal was A$1.00 cash ([StockWire X](https://stockwirex.com/?p=34207), secondary). Holders who bought for the deal now have no reason to stay. Ryder Capital bought 2.99m shares on market on 18 November at about 41c, taking it to 10.17% ([form 604, 19 Nov](https://announcements.asx.com.au/asxpdf/20261119/pdf/076t9j2sn01w4s.pdf)).
- Why the price could be wrong: a failed takeover sends deal holders out at once, and the price is now about 1.8 times the company's own net available cash, with A$15m a year of cost cuts made and the board guiding to an underlying profit in the second half of FY27 ([14 Dec](https://announcements.asx.com.au/asxpdf/20261214/pdf/077stfc1nl2cdg.pdf)).
- Hard floor: possibly. Unaudited net available cash of A$45.6m at the end of October, about 19.6c a share ([14 Dec](https://announcements.asx.com.au/asxpdf/20261214/pdf/077stfc1nl2cdg.pdf)); a deep dive would have to check how much of it a payments company must hold for regulators and clients.
- What Cam might read better: little directly; a regulated payments business after a cyber incident, where the question is client retention.
- The question: why did Equals fail to fund a deal it had done due diligence on (the business, the cyber incident or Equals' own money), and what does OFX earn on its own once the A$15m of savings land?

## 10. ASX:MCP, McPherson's (carried)

- Price A$0.15, market value about A$22m on 143.9m shares ([ASX company data](https://asx.api.markitdigital.com/asx-research/1.0/companies/MCP/header)).
- Where found: the sweep (substantial holders left). Pinnacle and Spheria sold out between 4 and 8 December at about 16c ([form 605, 8 Dec](https://announcements.asx.com.au/asxpdf/20261208/pdf/077m4jptxcgswk.pdf); [form 605, 10 Dec](https://announcements.asx.com.au/asxpdf/20261210/pdf/077q1jr3nl02zv.pdf)), just before a cyber incident stopped order filling ([10 Dec](https://announcements.asx.com.au/asxpdf/20261210/pdf/077pjg7zpnkhzy.pdf)). New this week: it settled ASIC's continuous disclosure case for a A$3.0m penalty and A$0.3m of costs, paid in three instalments over two years and partly covered by a A$2m provision already in FY26 ([17 Dec](https://announcements.asx.com.au/asxpdf/20261217/pdf/077yy2759z1dwk.pdf)).
- Why the price could be wrong: at least 14% of the register was sold by two funds in a week in a company too small for them to keep, and the market value is well under half of book.
- Hard floor: possibly. Total assets of A$96.9m against liabilities of A$45.1m, about 36c a share of book, and an enterprise value of about A$22.7m ([ASX key statistics](https://asx.api.markitdigital.com/asx-research/1.0/companies/MCP/key-statistics)); but much of the book is likely brands, and it has lost money four years running (FY26 net loss A$20.3m, same source).
- What Cam might read better: an Australian health and beauty brand house (Manicare, Swisspers, Lady Jayne, Dr. LeWinn's) selling through pharmacies and supermarkets; whether those brands keep their shelf space.
- The question: after the write-downs, what is the tangible book and the cash cost of the turnaround, and is a raising avoidable now that only A$1.3m more of the ASIC penalty falls outside the provision?

## Last week's list

None of the ten was chosen for a deep dive this week (no new file in research/picks, research/against, research/debate or research/cards since 12 December). Price moves are from the quotes used on 12 December and 19 December.

- FWD, Fleetwood: reopened, not yet re-run; A$1.96 to A$1.95 (-1%), plan paperwork only. Kept.
- GDF, Garda: reopened, not yet re-run; A$1.08 to A$1.075 (0%), plan paperwork only. Kept.
- DSK, Dusk: reopened, not yet re-run; A$0.68 to A$0.665 (-2%), no news. Kept.
- MFB, My Food Bag: reopened, not re-run; NZ$0.285 to NZ$0.295 (+4%); the reopen lapsed on 18 December. A director bought on market (above). Dropped, back to watching.
- ASG, Autosports: reopened, not yet re-run; A$0.82 to A$0.79 (-4%), no news. Kept.
- ATG, Articore: reopened, not yet re-run; A$0.315 to A$0.30 (-5%), no news. Kept.
- SMG, Seven Media: reopened, not yet re-run; A$0.395 to A$0.375 (-5%), no news. Kept.
- PXA, PEXA: passed over; A$6.78 to A$7.19 (+6%), no news. Kept for Monday's index exit.
- GEM, G8 Education: passed over; A$0.17 to A$0.17 (0%), no news. Dropped for room; exclusivity ends about 24 December.
- MCP, McPherson's: passed over; A$0.15 to A$0.15 (0%); ASIC settlement (above). Kept.

Sources: every link above; research/picks/INDEX.md note 17 for the watch-list check.
