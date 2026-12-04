# Research candidates, 5 December 2026

The weekly research sweep (rulebook section 5a, docs/RESEARCH_TASK.md). Places to look for the next company, not buy signals: one company is chosen in chat, then the case for, the case against, the debate and Cam's decision. This is a simulation and not financial advice.

Data dates:
- ASX screen: Norgate's whole-market export as of 30 October 2026 (36 days old, inside the six-week limit today). It passes six weeks on 11 December, so it needs refreshing before the sweep of 12 December. ASIC share counts and shorts come with it.
- NZX screen: closes to 13 November 2026. The exchanges' company data was fetched again on 5 December (tools/research_company_data.py, 371 ASX companies and 76 NZX instruments, no refusals).
- Prices quoted below: the ASX's own company data (last trade on 4 December) and NZX closes of 4 December. The stored closes in data/prices still stop at 16 November because the nightly job has failed its rate test since 17 November.
- Sweep: reports/research_sweep.md, 598 on the screen, 239 tagged, 29 software companies left out. Ranking: reports/research_rank.md (251 ranked, 35 special situations). Substantial holder builds are from the last run of tools/holder_notices.py, not refreshed this week.
- Announcements read from the ASX announcements pages, the NZX announcements pages and the NZX API on 5 December 2026 (NZ time).

Two watch-list companies reopened this week, both on a price hit with the rest of their file's conditions met: Dusk Group (DSK) at A$0.68 and My Food Bag (MFB) at NZ$0.29 (research/picks/INDEX.md, note 15). Two more hit their prices but don't reopen: Helloworld (HLO, A$1.27) because Flight Centre is down 12% since 6 November, so the fall is the sector's; and Oceania (OCA, NZ$0.53) because the fall followed the hung election count, which the file says needs a re-run first.

Left out on the rules or on reading: live deal targets (the deal sleeve's list), Cam's excluded list (empty, confirmed 8 Nov), software, and companies deep-dived since early September unless reopened or moved 15% or more. Most of the top 30 are again explorers, developers and drug companies that have raised money while losing it (Peninsula, Lotus, True North Copper, Recce, Starpharma, Kalamazoo, Caspin, Proteomics); their bad case is another raising and there's no floor. Director notices in the top 50 this week were mostly plan issues: SomnoMed's four were options approved at the AGM ([Borg](https://announcements.asx.com.au/asxpdf/20261204/pdf/077h73byv8xhrf.pdf), [Gisz](https://announcements.asx.com.au/asxpdf/20261204/pdf/077h6pdgnd37fc.pdf)), Oneview's were RSU vestings ([Asaria](https://announcements.asx.com.au/asxpdf/20261201/pdf/077brq9y9xck0w.pdf)), Forrestania's were performance rights ([Geraghty](https://announcements.asx.com.au/asxpdf/20261201/pdf/077bmf1t5k3y0g.pdf)), Caspin's the same ([Tremain](https://announcements.asx.com.au/asxpdf/20261203/pdf/077fh547p8kydc.pdf)). The exception is Vysarn (VYS, A$0.62, about A$376m): two directors bought about A$143,000 on market at about A$0.613 after the 27 November AGM ([Hutchinson](https://announcements.asx.com.au/asxpdf/20261130/pdf/07775yk6stt52t.pdf), [Dropulich](https://announcements.asx.com.au/asxpdf/20261130/pdf/0777vt2c77gqt2.pdf)), but at about 25 times FY26 profit of A$15.1m ([FY26 results](https://announcements.asx.com.au/asxpdf/20260826/pdf/0736tcs4t7tqhg.pdf)) the buying is the only signal and there's no floor, so it's noted, not kept. Aeris (AIS, A$0.325), NTAW (NTD, A$0.18) and Duxton Farms (DBF, A$0.30) drop off to make room for the two reopened names and PEXA; none had news this week.

Also seen this week: Ramsay Santé CDIs (RGS) began trading on the ASX on 1 December ([ASX notice, 30 Nov](https://announcements.asx.com.au/asxpdf/20261130/pdf/07783x6bmyl01c.pdf)) and last traded A$3.00. Australian holders handed a French hospital group are natural sellers, but last week's reason still stands: net financial debt of about €3.7bn against a small equity value means no floor. Not kept.

## 1. ASX:DSK, Dusk Group (reopened this week)

- Price A$0.68, market value about A$42m on 62.3m shares ([ASX company data](https://asx.api.markitdigital.com/asx-research/1.0/companies/DSK/header)).
- Where found: the watch list. The last trade on 4 December, A$0.68, is at the deep dive's trigger (research/picks/DSK.md, written at A$0.72 on 8 Nov), and nothing worse has been announced: a new director with retail finance experience ([16 Nov](https://announcements.asx.com.au/asxpdf/20261116/pdf/076n23h98v8r98.pdf)) and the CFO's resignation, effective 22 January 2027, with the senior finance manager stepping up as interim CFO ([26 Nov](https://announcements.asx.com.au/asxpdf/20261126/pdf/0773tpqw55zkxt.pdf)). Nothing on the ACCC case.
- Why the price could be wrong: the file's own outcomes (A$0.48, A$0.75, A$1.02 at 30%, 50%, 20%) give about A$0.72, so at A$0.68 the expected gain clears the minimum with nothing else changing; the selling has come with no trading news.
- Hard floor: partly. Net cash of about A$17.3m at June 2026 after the final dividend, about 28c a share, less the ACCC button battery penalty, which the file puts at about A$8m with costs (A$4m to A$14m), each A$1m being 1.6c a share (research/picks/DSK.md, from the FY26 accounts).
- What Cam might read better: a multi-site specialty retailer going into its Christmas half; whether like-for-like growth of 7.2% to mid-October carries through, and how much a CFO leaving a month after Christmas says about the half.
- The question: does the Christmas half come in at the middling case or better (about 9% growth in first-half profit), with a penalty near A$8m rather than City Beach's A$14m?

## 2. NZX:MFB, My Food Bag (reopened this week)

- Price NZ$0.29, market value about NZ$74m on 254.5m shares (NZX close of 4 December).
- Where found: the watch list. The close of NZ$0.29 on 4 December is at the trigger, inside the month after an in-line 1H27 result: revenue NZ$89.0m (+4.3%), EBITDA NZ$8.0m (+11.4%), NPAT NZ$3.0m, free cash flow NZ$5.8m, all bank debt repaid with NZ$1.0m cash at 30 September ([1H27 release, 19 Nov](https://www.nzx.com/announcements/483956)). The 0.9c interim went ex on 30 November, which explains part of the fall from 32c. No announcement since.
- Why the price could be wrong: the deep dive's middling value was NZ$0.305 plus dividends (research/picks/NZ_MFB.md), and the half that followed it was at the top of the middling case on cash, so the price has moved down while the business did what the file needed.
- Hard floor: none in the assets; no bank debt and NZ$1.0m of cash at 30 September. The old chair and the new chair bought at 25c to 26c in November 2025 (research/picks/NZ_MFB.md).
- What Cam might read better: a New Zealand consumer subscription business; whether customer numbers and order values hold as household budgets stay tight, and how far price competition from supermarkets' own meal ranges reaches.
- The question: at 29c, does the business on its first-half run rate (free cash flow of NZ$5.8m in the half) clear the value test, and would a capital return in 2027 be paid from cash or from new borrowing?

## 3. ASX:ATG, Articore Group (reopened 10 November)

- Price A$0.335, market value about A$100m ([ASX company data](https://asx.api.markitdigital.com/asx-research/1.0/companies/ATG/header)).
- Where found: the watch list. It closed at its A$0.345 trigger on 10 November and the evening desk marked it reopened (research/picks/INDEX.md). Still no announcement since 14 November; the price is up 2% on the week and below the trigger.
- Why the price could be wrong: on the deep dive's own outcomes (A$0.22, A$0.39, A$0.55 at 30%, 50%, 20%) the expected price is about A$0.37, some 10% above today's before costs, with no company news behind the fall.
- Hard floor: none. The A$40.5m of cash is all float (free cash about minus A$5.2m at June 2026, research/picks/ATG.md). The bad case is about 34% below the price, still just outside the value test.
- What Cam might read better: an online marketplace (Redbubble, TeePublic) whose profit comes from cost cuts rather than sales; whether cutting paid marketing is shrinking the customer base.
- The question: is gross profit after paid marketing holding at -4% to +3% in constant currency through the Christmas quarter? The reopen means the deep dive is re-run against today's price; it is not re-run here.

## 4. ASX:ASG, Autosports Group (reopened 21 November)

- Price A$0.825, market value about A$179m ([ASX company data](https://asx.api.markitdigital.com/asx-research/1.0/companies/ASG/header)).
- Where found: the watch list, reopened on 21 November when the AGM gave H1 FY27 revenue of A$1.70bn to A$1.75bn and no profit figure ([AGM addresses, 20 Nov](https://announcements.asx.com.au/asxpdf/20261120/pdf/076ty2jd0cjwxt.pdf)). Down another 6% this week. The only releases were the CEO's performance rights from the AGM ([Appendix 3Y, 3 Dec](https://announcements.asx.com.au/asxpdf/20261203/pdf/077fmchhgv2h3r.pdf)) and a 5.24% holding that came to Channel Capital through its merger with Fidante, not a purchase ([form 603, 2 Dec](https://announcements.asx.com.au/asxpdf/20261202/pdf/077dd3mvknpk8z.pdf)). The Pagent family's 105.6m shares (about half the company) are unchanged.
- Why the price could be wrong: on the file's cautious chances (40% A$0.60, 45% A$1.23, 15% A$1.88) the expected price is about A$1.08, some 31% above today's before costs, if prestige brands hold up better than the volume dealers Peter Warren mostly sells.
- Hard floor: none, and debt is the risk: each 0.25% on rates costs about A$3m a year in interest (the AGM addresses).
- What Cam might read better: a multi-site prestige car dealership network, his own ground: whether Peter Warren's problem (an expected H1 loss before tax of A$9.5m to A$11.5m from Chinese entrants pricing hard and stock building up, [PWR, 23 Nov](https://announcements.asx.com.au/asxpdf/20261123/pdf/076xmwpxsn7x5v.pdf)) reaches the prestige end.
- The question: is H1 normalised profit above or below A$20m? Below it, the file's kill condition applies.

## 5. ASX:SMG, Seven Media Group, formerly Southern Cross Media (reopened 17 November)

- Price A$0.41, market value about A$201m ([ASX company data](https://asx.api.markitdigital.com/asx-research/1.0/companies/SMG/header)).
- Where found: the watch list. It closed A$0.44 on 16 November, at its trigger, and the evening desk marked it reopened on 17 November (research/desk_log.md). Nothing has been announced since the plan paperwork of 20 November ([Appendix 3Y](https://announcements.asx.com.au/asxpdf/20261120/pdf/076vwsc9ndzv0l.pdf)).
- Why the price could be wrong: the deep dive's outcomes (A$0.30, A$0.46, A$0.66 at 30%, 45%, 25%) give about A$0.46, some 12% above today's before costs, with the Stokes group at 23.19% and able to buy another 3% from about 17 February 2027 (research/picks/SXL.md).
- Hard floor: none. Net debt is about A$363m against the market value, so each A$10m of EBITDA is worth about 8.4c a share either way.
- What Cam might read better: radio and regional TV under the limits on wagering advertising from 1 January 2027, a rule change in his own field.
- The question: does the cost programme hold first-half EBITDA at A$96m or more against a shrinking TV ad market and the end of Google news payments?

## 6. ASX:PXA, PEXA Group (new this week)

- Price A$6.51, market value about A$1.14bn on 175.9m shares ([ASX company data](https://asx.api.markitdigital.com/asx-research/1.0/companies/PXA/header)); 59% below its 52-week high of A$16.05.
- Where found: two of the places at once. A rule change: IPART's final report on electronic lodgement fees recommends cutting PEXA Exchange's regulated revenue by about 16%, about A$50m a year from FY28, moderated from the draft's 20% (A$70m); ARNECC decides in the second half of FY27 ([PEXA, 18 Nov](https://announcements.asx.com.au/asxpdf/20261118/pdf/076qhyvxz312ml.pdf)). And a forced seller: S&P removes PEXA from the S&P/ASX 200 before the open on 21 December ([S&P DJI, 4 Dec](https://announcements.asx.com.au/asxpdf/20261204/pdf/077h7yjldggg1d.pdf)). On the other side, First Sentier became a substantial holder with 5.22% on 18 November, the day the report came out ([form 603](https://announcements.asx.com.au/asxpdf/20261120/pdf/076w72vcsr68xk.pdf)). The CEO's only notice this week is performance rights ([2 Dec](https://announcements.asx.com.au/asxpdf/20261202/pdf/077c6xjn2s9dg9.pdf)). It sits inside the S&P/ASX 300, so the screen doesn't see it.
- Why the price could be wrong: index funds must sell a regulated monopoly (90% of Australian property settlements) into 21 December after the fee cut is already public and smaller than the draft, while transfer volumes are at a cyclical low (1Q27 transfers down 15.2%, [trading update, 11 Nov](https://announcements.asx.com.au/asxpdf/20261111/pdf/076gg2t2yjc7wz.pdf)).
- Hard floor: none in assets. FY26 group EBITDA was A$151.7m, free cash flow A$93.5m, net debt 1.0 times EBITDA ([FY26 results](https://announcements.asx.com.au/asxpdf/20260828/pdf/073cr30kn9sfbq.pdf)), so the market value is about 12 times last year's free cash before the fee cut.
- What Cam might read better: a regulated business facing a price review, his own ground: how ARNECC and the state registrars usually treat an IPART recommendation, and whether PEXA's argument against a building-block method for a digital platform gets anywhere.
- The question: what does PEXA Exchange earn after ARNECC's decision and a normal year of transfers, and is the A$50m cut the worst case or the starting point?

## 7. ASX:GEM, G8 Education (a special situation)

- Price A$0.175, market value about A$129m ([ASX company data](https://asx.api.markitdigital.com/asx-research/1.0/companies/GEM/header)).
- Where found: the news of 12 November. G8 received a non-binding A$0.26 cash scheme proposal from Majority Capital Partners with bank and equity commitment letters and up to six weeks' exclusivity, and the directors intend to recommend a binding deal ([process deed](https://announcements.asx.com.au/asxpdf/20261112/pdf/076j2yjqrjg2r6.pdf)); Allan Gray, manager of 19.59%, supports it ([13 Nov](https://announcements.asx.com.au/asxpdf/20261113/pdf/076kwhtf32hxfv.pdf)). Nothing announced since. Not binding, so not in the deal sleeve.
- Why the price could be wrong: at A$0.175 against A$0.26 the market prices about a 50% chance of a binding deal (taking the 8 Nov deep dive's middling A$0.09 as "nothing happens"), with the board and the largest holder on side and exclusivity running to about 24 December.
- Hard floor: none in the assets (A$0.04 to A$0.20 on its own, research/picks/GEM.md). The deep dive is within three months, but the price is 75% above the A$0.10 it was written at, so it qualifies.
- What Cam might read better: a regulated childcare network with a Fair Work Ombudsman case and covenant waivers: what a buyer's due diligence will find in occupancy, wages and the regulator's view.
- The question: what are the odds Majority Capital signs at or near A$0.26 by the end of exclusivity, and where does G8 trade if it walks away?

## 8. ASX:CTT, Cettire

- Price A$0.26, market value about A$111m ([ASX company data](https://asx.api.markitdigital.com/asx-research/1.0/companies/CTT/header)).
- Where found: the sweep's second name (director buying after a 66% fall; the founder building a stake). Four months to October: sales revenue A$246.2m (+15%), delivered margin 17.1%, adjusted EBITDA A$6.9m, net cash A$27m and no debt ([trading update, 18 Nov](https://announcements.asx.com.au/asxpdf/20261118/pdf/076qrvvjkh5s12.pdf)). Founder Dean Mintz bought 11,437,140 shares on market on 30 September at about A$0.239 ([Appendix 3Y](https://announcements.asx.com.au/asxpdf/20261001/pdf/074t79swqmz54w.pdf)), taking him to about 39%. Up 13% this week with no announcement.
- Why the price could be wrong: the market still values a business with A$27m of net cash and rising margins at about A$84m for everything else, a few weeks after the founder paid A$0.239.
- Hard floor: net cash A$27m (24% of the market value), plus a non-binding term sheet to factor €16.1m of VAT receivable for at least €13.7m ([29 Sep](https://announcements.asx.com.au/asxpdf/20260929/pdf/074p9zw6s7pq29.pdf)); the founder's price, about A$0.239, now 8% below the market.
- What Cam might read better: online luxury retail and how far discounting, returns and duties eat margin, with US sales down 3% and paid acquisition up to 5.9% of sales.
- The question: did the market sell on the cash (A$41m a year earlier, A$27m now) and the US, and is Mintz, at 39% and allowed to add 3% from about April 2027, the likely buyer of the company at a low price?

## 9. NZX:WHS, The Warehouse Group

- Price NZ$0.72, market value about NZ$249m (NZX close of 4 December; about 346m shares).
- Where found: NZX announcements and Cam's own ground. Q1 FY27 group sales NZ$678.8m (+0.7%) and gross margin 33.5% (+110 points) ([NZX 483608, 13 Nov](https://www.nzx.com/announcements/483608)); the annual meeting gave FY26 operating profit NZ$22.6m on NZ$3,027.6m of sales, a new dividend policy, the intention to consider resuming dividends for FY27, and imputation credits able to fully impute about 80 cents a share of future dividends ([NZX 484561, 27 Nov](https://www.nzx.com/announcements/484561)). Nothing since.
- Why the price could be wrong: the market values a NZ$3bn-a-year retailer at about 8% of sales on a thin profit, while each point of gross margin on that sales base is worth about NZ$30m a year before costs.
- Hard floor: none found yet; owned property and the balance sheet are for a deep dive.
- What Cam might read better: whether store discipline and range changes are lasting margin gains through the festive quarter, or promotional timing, when the CEO expects "highly competitive" conditions with sales the priority.
- The question: does the margin recovery carry FY27 operating profit well above FY26's NZ$22.6m once wages, rent and interest are counted, so that dividends actually resume?

## 10. ASX:MMI, Metro Mining

- Price A$0.955, market value about A$281m ([ASX company data](https://asx.api.markitdigital.com/asx-research/1.0/companies/MMI/header)).
- Where found: the sweep (a substantial holder left; director buying after a 55% fall). Pinnacle left on 28 October ([form 605](https://announcements.asx.com.au/asxpdf/20261030/pdf/07623kdqt2n0sb.pdf)); four directors then bought about A$190,000 on market at about A$0.80 ([Ritchie](https://announcements.asx.com.au/asxpdf/20261103/pdf/0765mhh2f458nf.pdf), [Purdie and others](https://announcements.asx.com.au/asxpdf/20261106/pdf/0769lps1kzkzd8.pdf)). This week: a record 862,000 wet tonnes shipped in November, 5.63m tonnes for the year to date against guidance of 6.0m to 6.5m, and US$113m of 2027 currency hedging at about US$0.665 ([November update, 4 Dec](https://announcements.asx.com.au/asxpdf/20261204/pdf/077gb9ntpb5m23.pdf)); FIL went from 9.14% to 8.14% ([form 604, 3 Dec](https://announcements.asx.com.au/asxpdf/20261203/pdf/077dn0wpfs3pmq.pdf)). Up 9% on the week.
- Why the price could be wrong: a fund sold out after a weather and channel problem that now looks temporary on November's shipping, and the directors bought just after; the 27 November move of the larger Nebari tranche to interest only ([senior debt update](https://announcements.asx.com.au/asxpdf/20261127/pdf/077550sjrqs950.pdf)) reads either as room to recover or as a sign cash was tight.
- Hard floor: none in assets; the directors' price, about A$0.80, now 16% below the market. Cash A$16.8m and secured debt US$24.8m at 30 September ([quarterly](https://announcements.asx.com.au/asxpdf/20261029/pdf/075y30tpq2d987.pdf)).
- What Cam might read better: little; a single-mine bauxite exporter.
- The question: what does Bauxite Hills earn in a normal 7m-tonne year at today's bauxite price, and does December's shipping reach the bottom of guidance?

## Last week's list

None of the ten was chosen for a deep dive this week (no new file in research/picks, research/against, research/debate or research/cards since 28 November). Price moves are from the quotes used on 28 November and 5 December.

- ATG, Articore: reopened, not yet re-run; A$0.33 to A$0.335 (+2%), no news. Kept.
- SMG, Seven Media: reopened, not yet re-run; A$0.415 to A$0.41 (-1%), no news. Kept.
- ASG, Autosports: reopened, not yet re-run; A$0.88 to A$0.825 (-6%); plan rights and a merger-driven holding only. Kept.
- CTT, Cettire: passed over; A$0.23 to A$0.26 (+13%), no news. Kept.
- GEM, G8 Education: passed over; A$0.165 to A$0.175 (+6%), no news, exclusivity to about 24 Dec. Kept.
- WHS, The Warehouse: passed over; NZ$0.705 to NZ$0.72 (+2%), no news. Kept.
- AIS, Aeris: passed over; A$0.305 to A$0.325 (+7%), no news. Dropped for room, not on a reading.
- MMI, Metro Mining: passed over; A$0.88 to A$0.955 (+9%); record November shipping. Kept.
- NTD, NTAW: passed over; A$0.195 to A$0.18 (-8%), no news. Dropped for room.
- DBF, Duxton Farms: passed over; A$0.32 to A$0.30 (-6%), no news. Dropped for room.
