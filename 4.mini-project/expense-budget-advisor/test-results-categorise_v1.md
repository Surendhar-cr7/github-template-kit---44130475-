# AI categorisation test results - prompt `categorise_v1`
Model: `openai/gpt-oss-120b`

| # | Description | Amount | Expected | Also OK | Got | Pass | Exact | Note |
|---|---|---|---|---|---|---|---|---|
| 1 | Swiggy order | 342 | Food | - | Food | PASS | yes | clear case |
| 2 | Uber ride to office | 215 | Travel | - | Travel | PASS | yes | clear case |
| 3 | Airtel mobile recharge | 399 | Bills | - | Bills | PASS | yes | clear case |
| 4 | Apollo Pharmacy medicines | 540 | Health | - | Health | PASS | yes | clear case |
| 5 | Myntra shirt | 1299 | Shopping | - | Shopping | PASS | yes | clear case |
| 6 | Electricity bill TNEB | 1320 | Bills | - | Bills | PASS | yes | clear case |
| 7 | Weekend trip - cab | 1850 | Travel | - | Travel | PASS | yes | clear case |
| 8 | PVR movie tickets | 700 | Other | - | Other | PASS | yes | entertainment |
| 9 | Myntra refund | -1299 | Shopping | - | Shopping | PASS | yes | EDGE: negative amount (refund) |
| 10 | Zomato refund | -120 | Food | - | Food | PASS | yes | EDGE: negative amount (refund) |
| 11 | Swiggy Instamart | 760 | Food | Shopping | Food | PASS | yes | EDGE: fits two categories |
| 12 | Amazon Prime renewal | 1499 | Bills | Shopping | Bills | PASS | yes | EDGE: fits two categories |
| 13 | Pharmacy - vitamins | 430 | Health | Shopping, Food | Health | PASS | yes | EDGE: fits two categories |
| 14 | xyzzy 123 misc | 50 | Other | - | Other | PASS | yes | EDGE: meaningless description |

**Pass (expected or acceptable): 14/14**  
**Exact match with the labelling convention: 14/14**
