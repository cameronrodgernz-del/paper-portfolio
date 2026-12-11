# Deal odds: starting chances by stage, as a holder sees them

From 323 resolved deals in the database (majority-holder buy-outs left out). Made 2026-12-11.

- Completed with the first bidder: 81%. Holders paid at least the offer, counting rival bids that completed at the same or a higher price: 87%.
- A rival bid that wins is a win for a holder, so the second figure is the one the engine starts from.

## By stage reached

Only failures after the stage count against it. A deal with no booklet date counts at the booklet stage if it ended later than a quarter of completed deals had their booklet out, whether it failed or its holders were paid by a rival, so wins and failures are treated alike; a deal blocked by a regulator with no booklet recorded failed before it. Meetings and court hearings are recorded for every failed deal that reached them, so those stages use dated deals only. Rates are smoothed so none reads as certain (paid plus a half, over deals plus one).

| Structure | Stage reached | Deals | Paid | Rate used | Dated deals only | Undated failures | Undated rival wins |
| --- | --- | --- | --- | --- | --- | --- | --- |
| scheme | announced | 236 | 214 | 91% | 91% of 236 | 0 | 0 |
| scheme | booklet or target's statement out | 229 | 203 | 92% | 95% of 213 | 8 | 8 |
| scheme | holders voted for it | 204 | 202 | 99% | 99% of 204 | 0 | 0 |
| scheme | court approved or unconditional | 202 | 202 | 100% | 100% of 202 | 0 | 0 |
| full takeover | announced | 79 | 62 | 78% | 78% of 79 | 0 | 0 |
| full takeover | booklet or target's statement out | 77 | 56 | 79% | 85% of 66 | 6 | 5 |
| full takeover | court approved or unconditional | 55 | 55 | 99% | 100% of 55 | 0 | 0 |
| all | announced | 323 | 281 | 87% | 87% of 323 | 0 | 0 |
| all | booklet or target's statement out | 314 | 264 | 88% | 92% of 287 | 14 | 13 |
| all | holders voted for it | 204 | 202 | 99% | 99% of 204 | 0 | 0 |
| all | court approved or unconditional | 262 | 262 | 100% | 100% of 262 | 0 | 0 |

## Days to payment, completed deals

| From | Median | Middle half | Deals |
| --- | --- | --- | --- |
| scheme, announced | 125 | 107 to 154 | 187 |
| scheme, booklet or target's statement out | 59 | 53 to 69 | 142 |
| scheme, holders voted for it | 20 | 16 to 24 | 174 |
| scheme, court approved or unconditional | 14 | 11 to 16 | 171 |
| scheme, announced, needing ACCC | 151 | 126 to 178 | 36 |
| scheme, announced, needing FIRB | 125 | 106 to 155 | 75 |
| scheme, announced, needing OIO | 135 | 120 to 159 | 31 |
| scheme, announced, needing overseas | 147 | 109 to 163 | 31 |
| scheme, announced, needing no approvals | 108 | 91 to 130 | 8 |
| full takeover, announced | 85 | 60 to 133 | 46 |
| full takeover, booklet or target's statement out | 54 | 40 to 105 | 32 |
| full takeover, announced, needing FIRB | 78 | 46 to 137 | 5 |
| full takeover, announced, needing OIO | 123 | 105 to 133 | 5 |
| full takeover, announced, needing no approvals | 65 | 49 to 84 | 11 |

## Deal features

A penalised logistic model on 18 features (bidder type, approvals needed, board support, lock-ups, bidder's stake, premium, market, size), tested by five-fold cross-validation on 323 deals. Brier score (lower is better): model 0.0951, structure rate alone 0.1097. Result: scores better out of sample than the structure rate, so the engine adjusts the stage rate by it.

| Feature | Weight (log-odds) |
| --- | --- |
| board not for | -2.11 |
| nzx | -1.17 |
| oio | +0.79 |
| lockups 15 | +0.79 |
| accc | -0.71 |
| premium 40 | +0.59 |
| consortium | -0.52 |
| small | -0.45 |
| private equity | -0.36 |
| overseas | +0.28 |
| partial | -0.28 |
| takeover | -0.25 |
| infrastructure | -0.20 |
| scrip or mixed | -0.18 |
| stake 20 | +0.16 |
| board for | -0.11 |
| firb | -0.05 |
| existing holder | +0.01 |
