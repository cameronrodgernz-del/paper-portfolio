# Deal odds: starting chances by stage, as a holder sees them

From 326 resolved deals in the database (majority-holder buy-outs left out). Made 2026-12-21.

- Completed with the first bidder: 81%. Holders paid at least the offer, counting rival bids that completed at the same or a higher price: 87%.
- A rival bid that wins is a win for a holder, so the second figure is the one the engine starts from.

## By stage reached

Only failures after the stage count against it. A deal with no booklet date counts at the booklet stage if it ended later than a quarter of completed deals had their booklet out, whether it failed or its holders were paid by a rival, so wins and failures are treated alike; a deal blocked by a regulator with no booklet recorded failed before it. Meetings and court hearings are recorded for every failed deal that reached them, so those stages use dated deals only. Rates are smoothed so none reads as certain (paid plus a half, over deals plus one).

| Structure | Stage reached | Deals | Paid | Rate used | Dated deals only | Undated failures | Undated rival wins |
| --- | --- | --- | --- | --- | --- | --- | --- |
| scheme | announced | 239 | 217 | 91% | 91% of 239 | 0 | 0 |
| scheme | booklet or target's statement out | 232 | 206 | 92% | 95% of 216 | 8 | 8 |
| scheme | holders voted for it | 207 | 205 | 99% | 99% of 207 | 0 | 0 |
| scheme | court approved or unconditional | 205 | 205 | 100% | 100% of 205 | 0 | 0 |
| full takeover | announced | 79 | 62 | 78% | 78% of 79 | 0 | 0 |
| full takeover | booklet or target's statement out | 77 | 56 | 79% | 85% of 66 | 6 | 5 |
| full takeover | court approved or unconditional | 55 | 55 | 99% | 100% of 55 | 0 | 0 |
| all | announced | 326 | 284 | 87% | 87% of 326 | 0 | 0 |
| all | booklet or target's statement out | 317 | 267 | 88% | 92% of 290 | 14 | 13 |
| all | holders voted for it | 207 | 205 | 99% | 99% of 207 | 0 | 0 |
| all | court approved or unconditional | 265 | 265 | 100% | 100% of 265 | 0 | 0 |

## Days to payment, completed deals

| From | Median | Middle half | Deals |
| --- | --- | --- | --- |
| scheme, announced | 124 | 107 to 154 | 190 |
| scheme, booklet or target's statement out | 58 | 52 to 69 | 145 |
| scheme, holders voted for it | 20 | 16 to 24 | 177 |
| scheme, court approved or unconditional | 14 | 11 to 16 | 174 |
| scheme, announced, needing ACCC | 145 | 125 to 177 | 38 |
| scheme, announced, needing FIRB | 124 | 106 to 151 | 77 |
| scheme, announced, needing OIO | 135 | 120 to 159 | 31 |
| scheme, announced, needing overseas | 141 | 109 to 163 | 32 |
| scheme, announced, needing no approvals | 108 | 91 to 130 | 8 |
| full takeover, announced | 85 | 60 to 133 | 46 |
| full takeover, booklet or target's statement out | 54 | 40 to 105 | 32 |
| full takeover, announced, needing FIRB | 78 | 46 to 137 | 5 |
| full takeover, announced, needing OIO | 123 | 105 to 133 | 5 |
| full takeover, announced, needing no approvals | 65 | 49 to 84 | 11 |

## Deal features

A penalised logistic model on 18 features (bidder type, approvals needed, board support, lock-ups, bidder's stake, premium, market, size), tested by five-fold cross-validation on 326 deals. Brier score (lower is better): model 0.097, structure rate alone 0.1096. Result: scores better out of sample than the structure rate, so the engine adjusts the stage rate by it.

| Feature | Weight (log-odds) |
| --- | --- |
| board not for | -2.11 |
| nzx | -1.16 |
| oio | +0.78 |
| lockups 15 | +0.78 |
| accc | -0.68 |
| premium 40 | +0.59 |
| consortium | -0.53 |
| small | -0.46 |
| private equity | -0.34 |
| overseas | +0.30 |
| partial | -0.28 |
| takeover | -0.25 |
| infrastructure | -0.21 |
| scrip or mixed | -0.17 |
| stake 20 | +0.16 |
| board for | -0.10 |
| firb | -0.02 |
| existing holder | +0.01 |
