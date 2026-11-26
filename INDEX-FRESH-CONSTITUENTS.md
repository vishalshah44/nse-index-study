# Fresh constituents of the 9 indices

> **Disclaimer: this is a study, not a recommendation.** These pages are a personal, educational study of how published index methodologies (NSE Indices Ltd, BSE Index Services) can be rebuilt from public data. Nothing here is investment advice, research, an offer or a solicitation to buy, sell or hold any security, and it should not be relied on for any investment decision. The numbers are computed from public data with approximations and may be wrong, incomplete or out of date (see the caveats on each page). The lists are **not** the official constituents of any index and are not endorsed by, or affiliated with, NSE Indices Ltd, BSE Index Services or any company named. Past performance does not indicate future results. Do your own research or consult a qualified adviser.


Fresh build as of **2026-11-23**: no buffer, no previous list as input, every stock judged on its rank only; universe = today's Nifty 500 (Capital Markets: the curated candidates in it; Midcap150 Momentum 50: today's Nifty Midcap 150; BSE Enhanced Value: today's BSE LargeMidCap, matched to NSE by ISIN, with NSE prices). Results come from `derived/indices/<index>_fresh_<date>.parquet`. Inputs: NSE bhavcopy prices, NSE shareholding (free float = 1 - promoter %), NSE annual results to FY2023-24 and screener.in for FY2024-25/26 (see INDEX-REPLICA-REPORT for the caveats). Rules: `Method_NIFTY_Equity_Indices.pdf`, November 2026 edition (NSE) and `BSE_Factor_Indices_Methodology.pdf`, August 2026 edition (BSE).

## Overlap between the fresh lists

400 index slots are held by 243 distinct stocks.

| In this many indices | Stocks |
|---|---|
| 5 | 2 |
| 4 | 12 |
| 3 | 21 |
| 2 | 71 |
| 1 | 137 |


Stocks in two or more indices:

| Stock | Indices | Which |
|---|---|---|
| MAHABANK | 5 | Nifty Alpha 50, Nifty High Beta 50, Nifty Midcap150 Momentum 50, Nifty500 Momentum 50, Nifty500 Value 50 |
| MCX | 5 | Nifty Alpha 50, Nifty Capital Markets, Nifty Midcap150 Momentum 50, Nifty500 Momentum 50, Nifty500 Quality 50 |
| AUROPHARMA | 4 | Nifty Alpha 50, Nifty Low Volatility 50, Nifty Midcap150 Momentum 50, Nifty500 Momentum 50 |
| BANKINDIA | 4 | BSE Enhanced Value Index, Nifty High Beta 50, Nifty Midcap150 Momentum 50, Nifty500 Value 50 |
| COALINDIA | 4 | BSE Enhanced Value Index, Nifty Low Volatility 50, Nifty500 Quality 50, Nifty500 Value 50 |
| FEDERALBNK | 4 | Nifty Alpha 50, Nifty Low Volatility 50, Nifty Midcap150 Momentum 50, Nifty500 Momentum 50 |
| GROWW | 4 | Nifty Alpha 50, Nifty Capital Markets, Nifty High Beta 50, Nifty Midcap150 Momentum 50 |
| INDHOTEL | 4 | Nifty High Beta 50, Nifty Low Volatility 50, Nifty Midcap150 Momentum 50, Nifty500 Momentum 50 |
| KALYANKJIL | 4 | Nifty Alpha 50, Nifty High Beta 50, Nifty Midcap150 Momentum 50, Nifty500 Momentum 50 |
| LICI | 4 | BSE Enhanced Value Index, Nifty Low Volatility 50, Nifty500 Quality 50, Nifty500 Value 50 |
| MOTILALOFS | 4 | Nifty Alpha 50, Nifty Capital Markets, Nifty High Beta 50, Nifty Midcap150 Momentum 50 |
| PAYTM | 4 | Nifty Alpha 50, Nifty High Beta 50, Nifty Midcap150 Momentum 50, Nifty500 Momentum 50 |
| TMPV | 4 | BSE Enhanced Value Index, Nifty High Beta 50, Nifty500 Quality 50, Nifty500 Value 50 |
| UNIONBANK | 4 | BSE Enhanced Value Index, Nifty Alpha 50, Nifty High Beta 50, Nifty500 Value 50 |
| ANGELONE | 3 | Nifty Capital Markets, Nifty High Beta 50, Nifty500 Value 50 |
| BPCL | 3 | BSE Enhanced Value Index, Nifty High Beta 50, Nifty500 Value 50 |
| BSE | 3 | Nifty Alpha 50, Nifty Capital Markets, Nifty500 Quality 50 |
| DIVISLAB | 3 | Nifty Alpha 50, Nifty Low Volatility 50, Nifty500 Momentum 50 |
| GAIL | 3 | BSE Enhanced Value Index, Nifty Low Volatility 50, Nifty500 Value 50 |
| HDFCAMC | 3 | Nifty Capital Markets, Nifty High Beta 50, Nifty500 Quality 50 |
| HDFCBANK | 3 | Nifty High Beta 50, Nifty Low Volatility 50, Nifty500 Value 50 |
| HINDCOPPER | 3 | Nifty Alpha 50, Nifty High Beta 50, Nifty500 Quality 50 |
| HINDPETRO | 3 | BSE Enhanced Value Index, Nifty High Beta 50, Nifty500 Value 50 |
| INDIANB | 3 | Nifty High Beta 50, Nifty Midcap150 Momentum 50, Nifty500 Value 50 |
| LAURUSLABS | 3 | Nifty Alpha 50, Nifty Midcap150 Momentum 50, Nifty500 Momentum 50 |
| LENSKART | 3 | Nifty Alpha 50, Nifty Midcap150 Momentum 50, Nifty500 Momentum 50 |
| LICHSGFIN | 3 | BSE Enhanced Value Index, Nifty Midcap150 Momentum 50, Nifty500 Value 50 |
| MARICO | 3 | Nifty Low Volatility 50, Nifty Midcap150 Momentum 50, Nifty500 Quality 50 |
| NAM-INDIA | 3 | Nifty Capital Markets, Nifty High Beta 50, Nifty500 Quality 50 |
| ONGC | 3 | BSE Enhanced Value Index, Nifty Low Volatility 50, Nifty500 Value 50 |
| PFC | 3 | BSE Enhanced Value Index, Nifty500 Quality 50, Nifty500 Value 50 |
| PHOENIXLTD | 3 | Nifty Alpha 50, Nifty Midcap150 Momentum 50, Nifty500 Momentum 50 |
| PNB | 3 | BSE Enhanced Value Index, Nifty500 Momentum 50, Nifty500 Value 50 |
| RADICO | 3 | Nifty Alpha 50, Nifty Midcap150 Momentum 50, Nifty500 Momentum 50 |
| VEDL | 3 | Nifty Alpha 50, Nifty500 Quality 50, Nifty500 Value 50 |
| 360ONE | 2 | Nifty Capital Markets, Nifty High Beta 50 |
| ABCAPITAL | 2 | Nifty High Beta 50, Nifty Midcap150 Momentum 50 |
| ABSLAMC | 2 | Nifty Capital Markets, Nifty500 Quality 50 |
| ACUTAAS | 2 | Nifty Alpha 50, Nifty500 Momentum 50 |
| ADANIENSOL | 2 | Nifty Alpha 50, Nifty High Beta 50 |
| ADANIGREEN | 2 | Nifty Alpha 50, Nifty High Beta 50 |
| AEGISLOG | 2 | Nifty Alpha 50, Nifty500 Momentum 50 |
| AJANTPHARM | 2 | Nifty Midcap150 Momentum 50, Nifty500 Quality 50 |
| ANTHEM | 2 | Nifty Midcap150 Momentum 50, Nifty500 Momentum 50 |
| APARINDS | 2 | Nifty Alpha 50, Nifty Midcap150 Momentum 50 |
| APOLLOTYRE | 2 | BSE Enhanced Value Index, Nifty500 Value 50 |
| ATHERENERG | 2 | Nifty Alpha 50, Nifty500 Momentum 50 |
| BANDHANBNK | 2 | Nifty High Beta 50, Nifty500 Value 50 |
| BANKBARODA | 2 | BSE Enhanced Value Index, Nifty500 Value 50 |
| BEL | 2 | Nifty Low Volatility 50, Nifty500 Quality 50 |
| BHEL | 2 | Nifty Alpha 50, Nifty Midcap150 Momentum 50 |
| BOSCHLTD | 2 | Nifty Alpha 50, Nifty500 Momentum 50 |
| BRITANNIA | 2 | Nifty Low Volatility 50, Nifty500 Quality 50 |
| CAMS | 2 | Nifty Capital Markets, Nifty500 Quality 50 |
| CANBK | 2 | BSE Enhanced Value Index, Nifty500 Value 50 |
| CDSL | 2 | Nifty Capital Markets, Nifty High Beta 50 |
| COFORGE | 2 | Nifty Midcap150 Momentum 50, Nifty500 Momentum 50 |
| CPPLUS | 2 | Nifty Alpha 50, Nifty500 Momentum 50 |
| CUPID | 2 | Nifty Alpha 50, Nifty500 Momentum 50 |
| DIXON | 2 | Nifty High Beta 50, Nifty500 Quality 50 |
| ETERNAL | 2 | Nifty High Beta 50, Nifty500 Momentum 50 |
| FLUOROCHEM | 2 | Nifty Midcap150 Momentum 50, Nifty500 Momentum 50 |
| GLAND | 2 | Nifty Alpha 50, Nifty500 Momentum 50 |
| GLAXO | 2 | Nifty Midcap150 Momentum 50, Nifty500 Quality 50 |
| GLENMARK | 2 | Nifty Alpha 50, Nifty Midcap150 Momentum 50 |
| GVT&D | 2 | Nifty Alpha 50, Nifty Midcap150 Momentum 50 |
| HINDALCO | 2 | BSE Enhanced Value Index, Nifty500 Value 50 |
| HUDCO | 2 | BSE Enhanced Value Index, Nifty500 Value 50 |
| IEX | 2 | Nifty Capital Markets, Nifty500 Quality 50 |
| INDUSINDBK | 2 | Nifty High Beta 50, Nifty Midcap150 Momentum 50 |
| IOC | 2 | BSE Enhanced Value Index, Nifty500 Value 50 |
| KARURVYSYA | 2 | Nifty Alpha 50, Nifty500 Momentum 50 |
| KOTAKBANK | 2 | Nifty Low Volatility 50, Nifty500 Momentum 50 |
| LODHA | 2 | Nifty High Beta 50, Nifty Midcap150 Momentum 50 |
| LT | 2 | Nifty High Beta 50, Nifty Low Volatility 50 |
| M&MFIN | 2 | Nifty High Beta 50, Nifty500 Value 50 |
| MAZDOCK | 2 | Nifty High Beta 50, Nifty500 Quality 50 |
| MOTHERSON | 2 | Nifty Alpha 50, Nifty High Beta 50 |
| MUTHOOTFIN | 2 | Nifty High Beta 50, Nifty500 Quality 50 |
| NATIONALUM | 2 | Nifty500 Quality 50, Nifty500 Value 50 |
| NAVINFLUOR | 2 | Nifty Alpha 50, Nifty500 Momentum 50 |
| NESTLEIND | 2 | Nifty Low Volatility 50, Nifty500 Quality 50 |
| NLCINDIA | 2 | BSE Enhanced Value Index, Nifty500 Value 50 |
| NMDC | 2 | BSE Enhanced Value Index, Nifty500 Value 50 |
| NTPC | 2 | Nifty Low Volatility 50, Nifty500 Value 50 |
| NUVAMA | 2 | Nifty Capital Markets, Nifty500 Value 50 |
| NYKAA | 2 | Nifty Midcap150 Momentum 50, Nifty500 Momentum 50 |
| OFSS | 2 | Nifty Midcap150 Momentum 50, Nifty500 Quality 50 |
| OIL | 2 | BSE Enhanced Value Index, Nifty500 Value 50 |
| PERSISTENT | 2 | Nifty Midcap150 Momentum 50, Nifty500 Quality 50 |
| PETRONET | 2 | Nifty Midcap150 Momentum 50, Nifty500 Value 50 |
| RECLTD | 2 | BSE Enhanced Value Index, Nifty500 Value 50 |
| SAIL | 2 | BSE Enhanced Value Index, Nifty500 Value 50 |
| SAILIFE | 2 | Nifty Alpha 50, Nifty500 Momentum 50 |
| SBIN | 2 | Nifty Low Volatility 50, Nifty500 Value 50 |
| SONACOMS | 2 | Nifty Alpha 50, Nifty500 Momentum 50 |
| SUZLON | 2 | Nifty High Beta 50, Nifty500 Quality 50 |
| SYRMA | 2 | Nifty Alpha 50, Nifty500 Momentum 50 |
| TATASTEEL | 2 | BSE Enhanced Value Index, Nifty500 Value 50 |
| TMCV | 2 | Nifty Alpha 50, Nifty High Beta 50 |
| TVSMOTOR | 2 | Nifty Alpha 50, Nifty500 Momentum 50 |
| ULTRACEMCO | 2 | Nifty High Beta 50, Nifty Low Volatility 50 |
| UNITDSPR | 2 | Nifty Low Volatility 50, Nifty Midcap150 Momentum 50 |
| UPL | 2 | BSE Enhanced Value Index, Nifty500 Value 50 |
| WELCORP | 2 | Nifty Alpha 50, Nifty500 Momentum 50 |
| YESBANK | 2 | BSE Enhanced Value Index, Nifty500 Value 50 |

## Nifty High Beta 50

**Universe:** Nifty 500 today. **Eligibility:** within the top 300 of the market by 6-month average free-float market cap *and* by average daily turnover; listed >= 1 year; traded on 100% of the last year's days; not BZ series. **Score:** beta = cov(r_stock, r_Nifty50) / var(r_Nifty50) on 1-year daily log returns of adjusted prices. **Select:** beta > 1, highest 50 betas (PDF section 13).

Data as of **2026-11-23**; 112 stocks eligible; 50 selected; 37 are also in NSE's current list.

| Rank | Stock | Company | Why selected |
|---|---|---|---|
| 1 | ASHOKLEY | Ashok Leyland Ltd. | beta 1.88 > 1 ranks 1 of 112 eligible |
| 2 | SHRIRAMFIN | Shriram Finance Ltd. | beta 1.87 > 1 ranks 2 of 112 eligible |
| 3 | MOTILALOFS **(fresh entrant)** | Motilal Oswal Financial Services L | beta 1.76 > 1 ranks 3 of 112 eligible |
| 4 | GODREJPROP | Godrej Properties Ltd. | beta 1.74 > 1 ranks 4 of 112 eligible |
| 5 | NAM-INDIA | Nippon Life India Asset Management | beta 1.73 > 1 ranks 5 of 112 eligible |
| 6 | INDIGO | InterGlobe Aviation Ltd. | beta 1.72 > 1 ranks 6 of 112 eligible |
| 7 | TMCV **(fresh entrant)** | Tata Motors Ltd. | beta 1.69 > 1 ranks 7 of 112 eligible |
| 8 | LODHA | Lodha Developers Ltd. | beta 1.68 > 1 ranks 8 of 112 eligible |
| 9 | CHOLAFIN | Cholamandalam Investment and Finan | beta 1.66 > 1 ranks 9 of 112 eligible |
| 10 | ABCAPITAL | Aditya Birla Capital Ltd. | beta 1.62 > 1 ranks 10 of 112 eligible |
| 11 | LTF | L&T Finance Ltd. | beta 1.60 > 1 ranks 11 of 112 eligible |
| 12 | ANGELONE | Angel One Ltd. | beta 1.59 > 1 ranks 12 of 112 eligible |
| 13 | ADANIGREEN | Adani Green Energy Ltd. | beta 1.58 > 1 ranks 13 of 112 eligible |
| 14 | BANDHANBNK | Bandhan Bank Ltd. | beta 1.58 > 1 ranks 14 of 112 eligible |
| 15 | HINDPETRO | Hindustan Petroleum Corporation Lt | beta 1.56 > 1 ranks 15 of 112 eligible |
| 16 | BAJFINANCE | Bajaj Finance Ltd. | beta 1.55 > 1 ranks 16 of 112 eligible |
| 17 | AMBUJACEM | Ambuja Cements Ltd. | beta 1.55 > 1 ranks 17 of 112 eligible |
| 18 | DLF | DLF Ltd. | beta 1.53 > 1 ranks 18 of 112 eligible |
| 19 | HDFCAMC | HDFC Asset Management Company Ltd. | beta 1.52 > 1 ranks 19 of 112 eligible |
| 20 | CDSL | Central Depository Services (India | beta 1.51 > 1 ranks 20 of 112 eligible |
| 21 | JIOFIN | Jio Financial Services Ltd. | beta 1.49 > 1 ranks 21 of 112 eligible |
| 22 | ADANIENT | Adani Enterprises Ltd. | beta 1.49 > 1 ranks 22 of 112 eligible |
| 23 | M&M | Mahindra & Mahindra Ltd. | beta 1.47 > 1 ranks 23 of 112 eligible |
| 24 | RVNL | Rail Vikas Nigam Ltd. | beta 1.45 > 1 ranks 24 of 112 eligible |
| 25 | M&MFIN | Mahindra & Mahindra Financial Serv | beta 1.45 > 1 ranks 25 of 112 eligible |
| 26 | GMRAIRPORT | GMR Airports Ltd. | beta 1.43 > 1 ranks 26 of 112 eligible |
| 27 | INDUSINDBK **(fresh entrant)** | IndusInd Bank Ltd. | beta 1.42 > 1 ranks 27 of 112 eligible |
| 28 | MOTHERSON | Samvardhana Motherson Internationa | beta 1.42 > 1 ranks 28 of 112 eligible |
| 29 | IIFL | IIFL Finance Ltd. | beta 1.42 > 1 ranks 29 of 112 eligible |
| 30 | PAYTM | One 97 Communications Ltd. | beta 1.40 > 1 ranks 30 of 112 eligible |
| 31 | BPCL **(fresh entrant)** | Bharat Petroleum Corporation Ltd. | beta 1.40 > 1 ranks 31 of 112 eligible |
| 32 | TMPV | Tata Motors Passenger Vehicles Ltd | beta 1.40 > 1 ranks 32 of 112 eligible |
| 33 | KALYANKJIL | Kalyan Jewellers India Ltd. | beta 1.39 > 1 ranks 33 of 112 eligible |
| 34 | DIXON | Dixon Technologies (India) Ltd. | beta 1.39 > 1 ranks 34 of 112 eligible |
| 35 | ADANIENSOL | Adani Energy Solutions Ltd. | beta 1.38 > 1 ranks 35 of 112 eligible |
| 36 | MAHABANK | Bank of Maharashtra | beta 1.38 > 1 ranks 36 of 112 eligible |
| 37 | BANKINDIA | Bank of India | beta 1.37 > 1 ranks 37 of 112 eligible |
| 38 | LT | Larsen & Toubro Ltd. | beta 1.36 > 1 ranks 38 of 112 eligible |
| 39 | HINDCOPPER | Hindustan Copper Ltd. | beta 1.35 > 1 ranks 39 of 112 eligible |
| 40 | MAZDOCK | Mazagoan Dock Shipbuilders Ltd. | beta 1.34 > 1 ranks 40 of 112 eligible |
| 41 | 360ONE **(fresh entrant)** | 360 ONE WAM Ltd. | beta 1.34 > 1 ranks 41 of 112 eligible |
| 42 | ETERNAL **(fresh entrant)** | Eternal Ltd. | beta 1.33 > 1 ranks 42 of 112 eligible |
| 43 | INDIANB **(fresh entrant)** | Indian Bank | beta 1.32 > 1 ranks 43 of 112 eligible |
| 44 | SUZLON **(fresh entrant)** | Suzlon Energy Ltd. | beta 1.31 > 1 ranks 44 of 112 eligible |
| 45 | MUTHOOTFIN **(fresh entrant)** | Muthoot Finance Ltd. | beta 1.31 > 1 ranks 45 of 112 eligible |
| 46 | ULTRACEMCO **(fresh entrant)** | UltraTech Cement Ltd. | beta 1.29 > 1 ranks 46 of 112 eligible |
| 47 | HDFCBANK **(fresh entrant)** | HDFC Bank Ltd. | beta 1.28 > 1 ranks 47 of 112 eligible |
| 48 | UNIONBANK | Union Bank of India | beta 1.28 > 1 ranks 48 of 112 eligible |
| 49 | INDHOTEL **(fresh entrant)** | Indian Hotels Co. Ltd. | beta 1.27 > 1 ranks 49 of 112 eligible |
| 50 | GROWW **(fresh entrant)** | Billionbrains Garage Ventures Ltd. | beta 1.26 > 1 ranks 50 of 112 eligible |

## Nifty Alpha 50

**Universe / eligibility:** as High Beta. **Score:** Jensen's alpha = (mean r_i - rf - beta (mean r_m - rf)) x 252 on 1-year daily log returns vs Nifty 50, rf 6.5%. **Select:** alpha > 0, highest 50 alphas (section 12).

Data as of **2026-11-23**; 137 stocks eligible; 50 selected; 28 are also in NSE's current list.

| Rank | Stock | Company | Why selected |
|---|---|---|---|
| 1 | STLTECH | Sterlite Technologies Ltd. | alpha 176.2% ranks 1 of 137 eligible (alpha > 0); beta 0.84 |
| 2 | CUPID | Cupid Ltd. | alpha 172.9% ranks 2 of 137 eligible (alpha > 0); beta 0.72 |
| 3 | ATHERENERG | Ather Energy Ltd. | alpha 109.1% ranks 3 of 137 eligible (alpha > 0); beta 0.51 |
| 4 | HFCL | HFCL Ltd. | alpha 96.6% ranks 4 of 137 eligible (alpha > 0); beta 0.94 |
| 5 | WELCORP | Welspun Corp Ltd. | alpha 96.1% ranks 5 of 137 eligible (alpha > 0); beta 0.77 |
| 6 | CPPLUS **(fresh entrant)** | Aditya Infotech Ltd. | alpha 94.0% ranks 6 of 137 eligible (alpha > 0); beta 0.54 |
| 7 | LAURUSLABS | Laurus Labs Ltd. | alpha 89.9% ranks 7 of 137 eligible (alpha > 0); beta 0.61 |
| 8 | MTARTECH | MTAR Technologies Ltd. | alpha 83.6% ranks 8 of 137 eligible (alpha > 0); beta 0.92 |
| 9 | SAILIFE **(fresh entrant)** | Sai Life Sciences Ltd. | alpha 74.2% ranks 9 of 137 eligible (alpha > 0); beta 0.78 |
| 10 | ACUTAAS | Acutaas Chemicals Ltd. | alpha 74.1% ranks 10 of 137 eligible (alpha > 0); beta 0.65 |
| 11 | SYRMA **(fresh entrant)** | Syrma SGS Technology Ltd. | alpha 64.4% ranks 11 of 137 eligible (alpha > 0); beta 1.04 |
| 12 | MCX | Multi Commodity Exchange of India  | alpha 62.4% ranks 12 of 137 eligible (alpha > 0); beta 0.85 |
| 13 | GLAND **(fresh entrant)** | Gland Pharma Ltd. | alpha 61.3% ranks 13 of 137 eligible (alpha > 0); beta 0.56 |
| 14 | SONACOMS **(fresh entrant)** | Sona BLW Precision Forgings Ltd. | alpha 60.5% ranks 14 of 137 eligible (alpha > 0); beta 1.04 |
| 15 | MAHABANK **(fresh entrant)** | Bank of Maharashtra | alpha 58.9% ranks 15 of 137 eligible (alpha > 0); beta 1.38 |
| 16 | DIVISLAB **(fresh entrant)** | Divi's Laboratories Ltd. | alpha 57.2% ranks 16 of 137 eligible (alpha > 0); beta 0.61 |
| 17 | NAVINFLUOR | Navin Fluorine International Ltd. | alpha 56.8% ranks 17 of 137 eligible (alpha > 0); beta 0.73 |
| 18 | LENSKART **(fresh entrant)** | Lenskart Solutions Ltd. | alpha 54.7% ranks 18 of 137 eligible (alpha > 0); beta 0.58 |
| 19 | WOCKPHARMA **(fresh entrant)** | Wockhardt Ltd. | alpha 54.7% ranks 19 of 137 eligible (alpha > 0); beta 0.97 |
| 20 | KARURVYSYA | Karur Vysya Bank Ltd. | alpha 50.2% ranks 20 of 137 eligible (alpha > 0); beta 1.10 |
| 21 | APARINDS | Apar Industries Ltd. | alpha 49.3% ranks 21 of 137 eligible (alpha > 0); beta 0.86 |
| 22 | MOTHERSON **(fresh entrant)** | Samvardhana Motherson Internationa | alpha 49.1% ranks 22 of 137 eligible (alpha > 0); beta 1.42 |
| 23 | ADANIENSOL | Adani Energy Solutions Ltd. | alpha 48.6% ranks 23 of 137 eligible (alpha > 0); beta 1.38 |
| 24 | FINCABLES **(fresh entrant)** | Finolex Cables Ltd. | alpha 47.7% ranks 24 of 137 eligible (alpha > 0); beta 0.87 |
| 25 | TDPOWERSYS | TD Power Systems Ltd. | alpha 45.9% ranks 25 of 137 eligible (alpha > 0); beta 0.55 |
| 26 | AEGISLOG **(fresh entrant)** | Aegis Logistics Ltd. | alpha 45.5% ranks 26 of 137 eligible (alpha > 0); beta 0.99 |
| 27 | TMCV **(fresh entrant)** | Tata Motors Ltd. | alpha 44.4% ranks 27 of 137 eligible (alpha > 0); beta 1.69 |
| 28 | BHEL | Bharat Heavy Electricals Ltd. | alpha 44.2% ranks 28 of 137 eligible (alpha > 0); beta 1.04 |
| 29 | KIRLOSENG | Kirloskar Oil Eng Ltd. | alpha 42.3% ranks 29 of 137 eligible (alpha > 0); beta 0.63 |
| 30 | GROWW **(fresh entrant)** | Billionbrains Garage Ventures Ltd. | alpha 41.3% ranks 30 of 137 eligible (alpha > 0); beta 1.26 |
| 31 | ADANIGREEN **(fresh entrant)** | Adani Green Energy Ltd. | alpha 40.6% ranks 31 of 137 eligible (alpha > 0); beta 1.58 |
| 32 | ADANIPOWER | Adani Power Ltd. | alpha 39.5% ranks 32 of 137 eligible (alpha > 0); beta 1.03 |
| 33 | GVT&D | GE Vernova T&D India Ltd. | alpha 39.2% ranks 33 of 137 eligible (alpha > 0); beta 0.72 |
| 34 | FEDERALBNK | Federal Bank Ltd. | alpha 39.2% ranks 34 of 137 eligible (alpha > 0); beta 0.83 |
| 35 | AUROPHARMA **(fresh entrant)** | Aurobindo Pharma Ltd. | alpha 39.0% ranks 35 of 137 eligible (alpha > 0); beta 0.39 |
| 36 | GLENMARK | Glenmark Pharmaceuticals Ltd. | alpha 38.9% ranks 36 of 137 eligible (alpha > 0); beta 0.86 |
| 37 | PAYTM | One 97 Communications Ltd. | alpha 38.6% ranks 37 of 137 eligible (alpha > 0); beta 1.40 |
| 38 | DATAPATTNS **(fresh entrant)** | Data Patterns (India) Ltd. | alpha 38.3% ranks 38 of 137 eligible (alpha > 0); beta 0.84 |
| 39 | UNIONBANK | Union Bank of India | alpha 38.0% ranks 39 of 137 eligible (alpha > 0); beta 1.28 |
| 40 | KALYANKJIL **(fresh entrant)** | Kalyan Jewellers India Ltd. | alpha 36.7% ranks 40 of 137 eligible (alpha > 0); beta 1.39 |
| 41 | MOTILALOFS **(fresh entrant)** | Motilal Oswal Financial Services L | alpha 36.6% ranks 41 of 137 eligible (alpha > 0); beta 1.76 |
| 42 | RADICO | Radico Khaitan Ltd | alpha 36.4% ranks 42 of 137 eligible (alpha > 0); beta 0.73 |
| 43 | PHOENIXLTD **(fresh entrant)** | Phoenix Mills Ltd. | alpha 35.7% ranks 43 of 137 eligible (alpha > 0); beta 1.21 |
| 44 | BSE | BSE Ltd. | alpha 34.8% ranks 44 of 137 eligible (alpha > 0); beta 1.25 |
| 45 | BOSCHLTD **(fresh entrant)** | Bosch Ltd. | alpha 33.6% ranks 45 of 137 eligible (alpha > 0); beta 1.05 |
| 46 | HINDCOPPER | Hindustan Copper Ltd. | alpha 33.5% ranks 46 of 137 eligible (alpha > 0); beta 1.35 |
| 47 | ABB **(fresh entrant)** | ABB India Ltd. | alpha 33.1% ranks 47 of 137 eligible (alpha > 0); beta 0.91 |
| 48 | POWERINDIA | Hitachi Energy India Ltd. | alpha 33.1% ranks 48 of 137 eligible (alpha > 0); beta 0.52 |
| 49 | VEDL | Vedanta Ltd. | alpha 32.3% ranks 49 of 137 eligible (alpha > 0); beta 0.93 |
| 50 | TVSMOTOR | TVS Motor Company Ltd. | alpha 32.1% ranks 50 of 137 eligible (alpha > 0); beta 1.16 |

## Nifty Low Volatility 50

**Universe / eligibility:** as High Beta, plus positive net worth in the latest annual result. **Score:** sigma = annualised standard deviation of 1-year daily log returns. **Select:** the 50 lowest sigma (section 14).

Data as of **2026-11-23**; 219 stocks eligible; 50 selected; 41 are also in NSE's current list.

| Rank | Stock | Company | Why selected |
|---|---|---|---|
| 1 | LUPIN | Lupin Ltd. | sigma 19.8% ranks 1 lowest of 219 eligible |
| 2 | SUNPHARMA | Sun Pharmaceutical Industries Ltd. | sigma 19.9% ranks 2 lowest of 219 eligible |
| 3 | NTPC | NTPC Ltd. | sigma 20.0% ranks 3 lowest of 219 eligible |
| 4 | CIPLA | Cipla Ltd. | sigma 20.0% ranks 4 lowest of 219 eligible |
| 5 | BRITANNIA | Britannia Industries Ltd. | sigma 21.2% ranks 5 lowest of 219 eligible |
| 6 | ICICIBANK | ICICI Bank Ltd. | sigma 21.3% ranks 6 lowest of 219 eligible |
| 7 | POWERGRID | Power Grid Corporation of India Lt | sigma 21.3% ranks 7 lowest of 219 eligible |
| 8 | MARICO | Marico Ltd. | sigma 21.4% ranks 8 lowest of 219 eligible |
| 9 | BHARTIARTL | Bharti Airtel Ltd. | sigma 21.6% ranks 9 lowest of 219 eligible |
| 10 | TORNTPHARM | Torrent Pharmaceuticals Ltd. | sigma 21.7% ranks 10 lowest of 219 eligible |
| 11 | SBILIFE | SBI Life Insurance Company Ltd. | sigma 22.1% ranks 11 lowest of 219 eligible |
| 12 | APOLLOHOSP | Apollo Hospitals Enterprise Ltd. | sigma 22.1% ranks 12 lowest of 219 eligible |
| 13 | KOTAKBANK | Kotak Mahindra Bank Ltd. | sigma 22.5% ranks 13 lowest of 219 eligible |
| 14 | HINDUNILVR | Hindustan Unilever Ltd. | sigma 22.8% ranks 14 lowest of 219 eligible |
| 15 | TATAPOWER | Tata Power Co. Ltd. | sigma 23.0% ranks 15 lowest of 219 eligible |
| 16 | GRASIM | Grasim Industries Ltd. | sigma 23.2% ranks 16 lowest of 219 eligible |
| 17 | NESTLEIND | Nestle India Ltd. | sigma 23.5% ranks 17 lowest of 219 eligible |
| 18 | ITC | ITC Ltd. | sigma 23.7% ranks 18 lowest of 219 eligible |
| 19 | HDFCBANK | HDFC Bank Ltd. | sigma 24.0% ranks 19 lowest of 219 eligible |
| 20 | ASIANPAINT | Asian Paints Ltd. | sigma 24.1% ranks 20 lowest of 219 eligible |
| 21 | RELIANCE | Reliance Industries Ltd. | sigma 24.2% ranks 21 lowest of 219 eligible |
| 22 | PIDILITIND | Pidilite Industries Ltd. | sigma 24.3% ranks 22 lowest of 219 eligible |
| 23 | DRREDDY | Dr. Reddy's Laboratories Ltd. | sigma 24.3% ranks 23 lowest of 219 eligible |
| 24 | BAJAJFINSV | Bajaj Finserv Ltd. | sigma 24.3% ranks 24 lowest of 219 eligible |
| 25 | TATACONSUM | Tata Consumer Products Ltd. | sigma 24.3% ranks 25 lowest of 219 eligible |
| 26 | COALINDIA | Coal India Ltd. | sigma 24.4% ranks 26 lowest of 219 eligible |
| 27 | ZYDUSLIFE | Zydus Lifesciences Ltd. | sigma 24.5% ranks 27 lowest of 219 eligible |
| 28 | NHPC **(fresh entrant)** | NHPC Ltd. | sigma 24.5% ranks 28 lowest of 219 eligible |
| 29 | ULTRACEMCO | UltraTech Cement Ltd. | sigma 24.8% ranks 29 lowest of 219 eligible |
| 30 | ONGC | Oil & Natural Gas Corporation Ltd. | sigma 24.9% ranks 30 lowest of 219 eligible |
| 31 | SBIN | State Bank of India | sigma 24.9% ranks 31 lowest of 219 eligible |
| 32 | TITAN | Titan Company Ltd. | sigma 25.0% ranks 32 lowest of 219 eligible |
| 33 | BAJAJ-AUTO | Bajaj Auto Ltd. | sigma 25.1% ranks 33 lowest of 219 eligible |
| 34 | BEL **(fresh entrant)** | Bharat Electronics Ltd. | sigma 25.2% ranks 34 lowest of 219 eligible |
| 35 | ICICIGI | ICICI Lombard General Insurance Co | sigma 25.5% ranks 35 lowest of 219 eligible |
| 36 | JSWSTEEL | JSW Steel Ltd. | sigma 25.6% ranks 36 lowest of 219 eligible |
| 37 | BIOCON **(fresh entrant)** | Biocon Ltd. | sigma 25.7% ranks 37 lowest of 219 eligible |
| 38 | HDFCLIFE | HDFC Life Insurance Company Ltd. | sigma 25.7% ranks 38 lowest of 219 eligible |
| 39 | INDHOTEL **(fresh entrant)** | Indian Hotels Co. Ltd. | sigma 25.8% ranks 39 lowest of 219 eligible |
| 40 | DMART | Avenue Supermarts Ltd. | sigma 25.8% ranks 40 lowest of 219 eligible |
| 41 | LT | Larsen & Toubro Ltd. | sigma 26.1% ranks 41 lowest of 219 eligible |
| 42 | INDUSTOWER **(fresh entrant)** | Indus Towers Ltd. | sigma 26.3% ranks 42 lowest of 219 eligible |
| 43 | UNITDSPR | United Spirits Ltd. | sigma 26.3% ranks 43 lowest of 219 eligible |
| 44 | AXISBANK | Axis Bank Ltd. | sigma 26.4% ranks 44 lowest of 219 eligible |
| 45 | MARUTI | Maruti Suzuki India Ltd. | sigma 26.4% ranks 45 lowest of 219 eligible |
| 46 | FEDERALBNK **(fresh entrant)** | Federal Bank Ltd. | sigma 26.4% ranks 46 lowest of 219 eligible |
| 47 | AUROPHARMA **(fresh entrant)** | Aurobindo Pharma Ltd. | sigma 26.5% ranks 47 lowest of 219 eligible |
| 48 | GAIL **(fresh entrant)** | GAIL (India) Ltd. | sigma 26.5% ranks 48 lowest of 219 eligible |
| 49 | DIVISLAB | Divi's Laboratories Ltd. | sigma 26.6% ranks 49 lowest of 219 eligible |
| 50 | LICI **(fresh entrant)** | Life Insurance Corporation of Indi | sigma 26.8% ranks 50 lowest of 219 eligible |

## Nifty500 Momentum 50

**Universe:** Nifty 500. **Exclusions:** listed < 1 year; circuit hits >= 20% of 6-month days; promoter pledge > 20%; bottom 10th percentile of 6-month average turnover; bottom 10th percentile of turnover ratio. **Score:** MR6 = 6-month return / sigma, MR12 = 12-month return / sigma (sigma = 1-year annualised stdev of log returns); each z-scored over the eligible universe; weighted z = 0.5 z(MR12) + 0.5 z(MR6); score = 1 + z if z >= 0 else 1/(1 - z). **Select:** the 50 highest scores (section 23).

Data as of **2026-11-23**; 390 stocks eligible; 50 selected; 13 are also in NSE's current list.

| Rank | Stock | Company | Why selected |
|---|---|---|---|
| 1 | CUPID **(fresh entrant)** | Cupid Ltd. | R6 180.6%, R12 450.0%, sigma 58.9%: MR6 3.07, MR12 7.64, z 5.95, score 6.95 |
| 2 | LAURUSLABS | Laurus Labs Ltd. | R6 74.1%, R12 129.9%, sigma 32.4%: MR6 2.29, MR12 4.01, z 3.55, score 4.55 |
| 3 | ATHERENERG | Ather Energy Ltd. | R6 105.3%, R12 175.7%, sigma 47.2%: MR6 2.23, MR12 3.72, z 3.37, score 4.37 |
| 4 | DIVISLAB **(fresh entrant)** | Divi's Laboratories Ltd. | R6 68.0%, R12 73.0%, sigma 26.6%: MR6 2.56, MR12 2.75, z 3.13, score 4.13 |
| 5 | RUBICON **(fresh entrant)** | Rubicon Research Ltd. | R6 66.6%, R12 155.5%, sigma 43.1%: MR6 1.55, MR12 3.61, z 2.80, score 3.80 |
| 6 | SANSERA **(fresh entrant)** | Sansera Engineering Ltd. | R6 61.5%, R12 164.1%, sigma 44.3%: MR6 1.39, MR12 3.70, z 2.72, score 3.72 |
| 7 | CPPLUS **(fresh entrant)** | Aditya Infotech Ltd. | R6 40.3%, R12 165.6%, sigma 42.6%: MR6 0.95, MR12 3.89, z 2.48, score 3.48 |
| 8 | PVRINOX **(fresh entrant)** | PVR INOX Ltd. | R6 76.6%, R12 59.2%, sigma 33.1%: MR6 2.32, MR12 1.79, z 2.47, score 3.47 |
| 9 | SAILIFE | Sai Life Sciences Ltd. | R6 56.0%, R12 104.6%, sigma 36.6%: MR6 1.53, MR12 2.85, z 2.40, score 3.40 |
| 10 | WELCORP | Welspun Corp Ltd. | R6 56.4%, R12 151.4%, sigma 46.4%: MR6 1.22, MR12 3.26, z 2.37, score 3.37 |
| 11 | WELSPUNLIV **(fresh entrant)** | Welspun Living Ltd. | R6 96.2%, R12 81.9%, sigma 48.0%: MR6 2.00, MR12 1.71, z 2.19, score 3.19 |
| 12 | GLAND **(fresh entrant)** | Gland Pharma Ltd. | R6 46.6%, R12 87.4%, sigma 34.1%: MR6 1.36, MR12 2.56, z 2.14, score 3.14 |
| 13 | SONACOMS **(fresh entrant)** | Sona BLW Precision Forgings Ltd. | R6 45.9%, R12 73.1%, sigma 32.3%: MR6 1.42, MR12 2.27, z 2.03, score 3.03 |
| 14 | HONASA | Honasa Consumer Ltd. | R6 32.8%, R12 86.2%, sigma 33.3%: MR6 0.99, MR12 2.59, z 1.86, score 2.86 |
| 15 | NAVINFLUOR | Navin Fluorine International Ltd. | R6 42.4%, R12 77.0%, sigma 35.9%: MR6 1.18, MR12 2.14, z 1.79, score 2.79 |
| 16 | LENSKART **(fresh entrant)** | Lenskart Solutions Ltd. | R6 36.4%, R12 74.1%, sigma 34.1%: MR6 1.07, MR12 2.17, z 1.72, score 2.72 |
| 17 | EMCURE **(fresh entrant)** | Emcure Pharmaceuticals Ltd. | R6 36.2%, R12 63.3%, sigma 33.0%: MR6 1.10, MR12 1.92, z 1.62, score 2.62 |
| 18 | SHYAMMETL **(fresh entrant)** | Shyam Metalics and Energy Ltd. | R6 31.1%, R12 56.8%, sigma 29.2%: MR6 1.07, MR12 1.95, z 1.61, score 2.61 |
| 19 | AETHER **(fresh entrant)** | Aether Industries Ltd. | R6 45.4%, R12 82.0%, sigma 42.5%: MR6 1.07, MR12 1.93, z 1.60, score 2.60 |
| 20 | ACMESOLAR **(fresh entrant)** | ACME Solar Holdings Ltd. | R6 32.7%, R12 78.8%, sigma 39.4%: MR6 0.83, MR12 2.00, z 1.46, score 2.46 |
| 21 | AUROPHARMA **(fresh entrant)** | Aurobindo Pharma Ltd. | R6 25.9%, R12 46.4%, sigma 26.5%: MR6 0.98, MR12 1.75, z 1.44, score 2.44 |
| 22 | NYKAA **(fresh entrant)** | FSN E-Commerce Ventures Ltd. | R6 36.1%, R12 33.6%, sigma 27.4%: MR6 1.32, MR12 1.22, z 1.43, score 2.43 |
| 23 | ACUTAAS | Acutaas Chemicals Ltd. | R6 23.7%, R12 110.9%, sigma 46.0%: MR6 0.52, MR12 2.41, z 1.42, score 2.42 |
| 24 | INOXINDIA **(fresh entrant)** | INOX India Ltd. | R6 39.8%, R12 78.5%, sigma 44.2%: MR6 0.90, MR12 1.77, z 1.39, score 2.39 |
| 25 | INDHOTEL **(fresh entrant)** | Indian Hotels Co. Ltd. | R6 38.5%, R12 21.7%, sigma 25.8%: MR6 1.49, MR12 0.84, z 1.38, score 2.38 |
| 26 | KALYANKJIL **(fresh entrant)** | Kalyan Jewellers India Ltd. | R6 83.9%, R12 29.2%, sigma 50.4%: MR6 1.66, MR12 0.58, z 1.37, score 2.37 |
| 27 | ANTHEM **(fresh entrant)** | Anthem Biosciences Ltd. | R6 26.0%, R12 50.8%, sigma 29.2%: MR6 0.89, MR12 1.74, z 1.37, score 2.37 |
| 28 | FLUOROCHEM **(fresh entrant)** | Gujarat Fluorochemicals Ltd. | R6 34.9%, R12 43.0%, sigma 31.3%: MR6 1.11, MR12 1.37, z 1.36, score 2.36 |
| 29 | SYRMA | Syrma SGS Technology Ltd. | R6 37.0%, R12 81.8%, sigma 45.3%: MR6 0.82, MR12 1.80, z 1.34, score 2.34 |
| 30 | PTCIL **(fresh entrant)** | PTC Industries Ltd. | R6 50.9%, R12 34.4%, sigma 37.3%: MR6 1.36, MR12 0.92, z 1.32, score 2.32 |
| 31 | CRAFTSMAN | Craftsman Automation Ltd. | R6 28.4%, R12 65.8%, sigma 37.4%: MR6 0.76, MR12 1.76, z 1.28, score 2.28 |
| 32 | FEDERALBNK | Federal Bank Ltd. | R6 24.5%, R12 39.5%, sigma 26.4%: MR6 0.93, MR12 1.49, z 1.27, score 2.27 |
| 33 | KOTAKBANK **(fresh entrant)** | Kotak Mahindra Bank Ltd. | R6 30.9%, R12 18.4%, sigma 22.5%: MR6 1.37, MR12 0.82, z 1.27, score 2.27 |
| 34 | PNB **(fresh entrant)** | Punjab National Bank | R6 41.2%, R12 20.3%, sigma 28.9%: MR6 1.43, MR12 0.70, z 1.25, score 2.25 |
| 35 | TVSMOTOR **(fresh entrant)** | TVS Motor Company Ltd. | R6 34.9%, R12 28.2%, sigma 28.5%: MR6 1.23, MR12 0.99, z 1.25, score 2.25 |
| 36 | KARURVYSYA | Karur Vysya Bank Ltd. | R6 33.0%, R12 54.9%, sigma 36.9%: MR6 0.89, MR12 1.49, z 1.25, score 2.25 |
| 37 | BOSCHLTD **(fresh entrant)** | Bosch Ltd. | R6 33.2%, R12 35.1%, sigma 30.2%: MR6 1.10, MR12 1.16, z 1.24, score 2.24 |
| 38 | MAHABANK | Bank of Maharashtra | R6 23.1%, R12 66.6%, sigma 36.3%: MR6 0.64, MR12 1.84, z 1.23, score 2.23 |
| 39 | MCX | Multi Commodity Exchange of India  | R6 21.2%, R12 77.8%, sigma 39.8%: MR6 0.53, MR12 1.96, z 1.21, score 2.21 |
| 40 | RADICO **(fresh entrant)** | Radico Khaitan Ltd | R6 31.8%, R12 44.5%, sigma 33.7%: MR6 0.94, MR12 1.32, z 1.20, score 2.20 |
| 41 | PAYTM **(fresh entrant)** | One 97 Communications Ltd. | R6 54.7%, R12 31.0%, sigma 42.0%: MR6 1.30, MR12 0.74, z 1.18, score 2.18 |
| 42 | AEGISLOG **(fresh entrant)** | Aegis Logistics Ltd. | R6 54.8%, R12 51.7%, sigma 50.1%: MR6 1.09, MR12 1.03, z 1.17, score 2.17 |
| 43 | PHOENIXLTD **(fresh entrant)** | Phoenix Mills Ltd. | R6 28.5%, R12 31.1%, sigma 27.8%: MR6 1.03, MR12 1.12, z 1.16, score 2.16 |
| 44 | LALPATHLAB **(fresh entrant)** | Dr. Lal Path Labs Ltd. | R6 26.9%, R12 33.7%, sigma 28.6%: MR6 0.94, MR12 1.18, z 1.13, score 2.13 |
| 45 | VIJAYA **(fresh entrant)** | Vijaya Diagnostic Centre Ltd. | R6 20.2%, R12 57.6%, sigma 33.9%: MR6 0.60, MR12 1.70, z 1.13, score 2.13 |
| 46 | ETERNAL **(fresh entrant)** | Eternal Ltd. | R6 44.5%, R12 20.7%, sigma 33.8%: MR6 1.32, MR12 0.61, z 1.13, score 2.13 |
| 47 | SHRIPISTON **(fresh entrant)** | SPR Auto Technologies Ltd. | R6 25.7%, R12 63.2%, sigma 40.0%: MR6 0.64, MR12 1.58, z 1.10, score 2.10 |
| 48 | JYOTICNC **(fresh entrant)** | Jyoti CNC Automation Ltd. | R6 75.0%, R12 3.2%, sigma 46.8%: MR6 1.60, MR12 0.07, z 1.07, score 2.07 |
| 49 | CEMPRO **(fresh entrant)** | Cemindia Projects Ltd. | R6 34.3%, R12 71.3%, sigma 51.6%: MR6 0.67, MR12 1.38, z 1.02, score 2.02 |
| 50 | COFORGE **(fresh entrant)** | Coforge Ltd. | R6 50.7%, R12 12.2%, sigma 39.2%: MR6 1.29, MR12 0.31, z 0.96, score 1.96 |

## Nifty500 Quality 50

**Universe / exclusions:** as Momentum. **Score:** ROE = net profit / equity (latest FY, consolidated else standalone); D/E = borrowings / equity (not used for financial services); EPS-growth variability = stdev of YoY growth of split-adjusted EPS (up to 5 years, >= 2 growths here). Each z-scored; weighted z = (z(ROE) - z(D/E) - z(EPS var)) / 3, financials 0.5 z(ROE) - 0.5 z(EPS var); score = 1 + z if z >= 0 else 1/(1 - z). **Select:** the 50 highest scores (section 24).

Data as of **2026-11-23**; 377 stocks eligible; 50 selected; 30 are also in NSE's current list.

| Rank | Stock | Company | Why selected |
|---|---|---|---|
| 1 | COLPAL | Colgate Palmolive (India) Ltd. | ROE 83.6%, D/E 0.03, EPS var 0.13: z 1.99, score 2.99 |
| 2 | NESTLEIND **(fresh entrant)** | Nestle India Ltd. | ROE 67.8%, D/E 0.09, EPS var 0.31: z 1.55, score 2.55 |
| 3 | TMPV **(fresh entrant)** | Tata Motors Passenger Vehicles Ltd | ROE 73.7%, D/E 0.71, EPS var 4.99: z 1.35, score 2.35 |
| 4 | HINDZINC **(fresh entrant)** | Hindustan Zinc Ltd. | ROE 61.1%, D/E 0.39, EPS var 0.25: z 1.26, score 2.26 |
| 5 | MCX **(fresh entrant)** | Multi Commodity Exchange of India  | ROE 46.8%, D/E n/a (financial), EPS var 2.60: z 1.23, score 2.23 |
| 6 | CASTROLIND | Castrol India Ltd. | ROE 50.0%, D/E 0.03, EPS var 0.11: z 1.11, score 2.11 |
| 7 | PAGEIND | Page Industries Ltd. | ROE 50.9%, D/E 0.18, EPS var 0.24: z 1.07, score 2.07 |
| 8 | BRITANNIA | Britannia Industries Ltd. | ROE 49.7%, D/E 0.27, EPS var 0.26: z 1.01, score 2.01 |
| 9 | TENNIND **(fresh entrant)** | Tenneco Clean Air India Ltd. | ROE 50.4%, D/E 0.04, EPS var 5.24: z 0.99, score 1.99 |
| 10 | TCS | Tata Consultancy Services Ltd. | ROE 46.1%, D/E 0.11, EPS var 0.07: z 0.98, score 1.98 |
| 11 | GLAXO **(fresh entrant)** | Glaxosmithkline Pharmaceuticals Lt | ROE 45.7%, D/E 0.01, EPS var 1.72: z 0.97, score 1.97 |
| 12 | BSE | BSE Ltd. | ROE 37.3%, D/E n/a (financial), EPS var 0.87: z 0.92, score 1.92 |
| 13 | IEX | Indian Energy Exchange Ltd. | ROE 36.1%, D/E n/a (financial), EPS var 0.29: z 0.90, score 1.90 |
| 14 | MARICO | Marico Ltd. | ROE 43.1%, D/E 0.13, EPS var 0.04: z 0.89, score 1.89 |
| 15 | CAMS | Computer Age Management Services L | ROE 35.7%, D/E n/a (financial), EPS var 0.18: z 0.89, score 1.89 |
| 16 | VEDL **(fresh entrant)** | Vedanta Ltd. | ROE 50.5%, D/E 0.66, EPS var 3.86: z 0.78, score 1.78 |
| 17 | NAM-INDIA | Nippon Life India Asset Management | ROE 32.8%, D/E n/a (financial), EPS var 0.21: z 0.77, score 1.77 |
| 18 | HBLENGINE **(fresh entrant)** | HBL Engineering Ltd. | ROE 36.7%, D/E 0.03, EPS var 2.70: z 0.70, score 1.70 |
| 19 | HDFCAMC | HDFC Asset Management Company Ltd. | ROE 31.0%, D/E n/a (financial), EPS var 0.14: z 0.70, score 1.70 |
| 20 | OFSS | Oracle Financial Services Software | ROE 33.7%, D/E 0.00, EPS var 0.10: z 0.70, score 1.70 |
| 21 | DIXON | Dixon Technologies (India) Ltd. | ROE 35.2%, D/E 0.21, EPS var 0.71: z 0.64, score 1.64 |
| 22 | IRCTC | Indian Railway Catering And Touris | ROE 32.3%, D/E 0.02, EPS var 1.06: z 0.63, score 1.63 |
| 23 | LICI **(fresh entrant)** | Life Insurance Corporation of Indi | ROE 32.5%, D/E n/a (financial), EPS var 3.78: z 0.63, score 1.63 |
| 24 | SIGNATURE **(fresh entrant)** | Signatureglobal (India) Ltd. | ROE 59.2%, D/E 1.61, EPS var 4.21: z 0.63, score 1.63 |
| 25 | INFY | Infosys Ltd. | ROE 31.7%, D/E 0.10, EPS var 0.05: z 0.61, score 1.61 |
| 26 | GRSE | Garden Reach Shipbuilders & Engine | ROE 28.5%, D/E 0.01, EPS var 0.16: z 0.55, score 1.55 |
| 27 | FORCEMOT | Force Motors Ltd. | ROE 28.9%, D/E 0.00, EPS var 0.93: z 0.55, score 1.55 |
| 28 | CUMMINSIND **(fresh entrant)** | Cummins India Ltd. | ROE 27.9%, D/E 0.00, EPS var 0.13: z 0.54, score 1.54 |
| 29 | MUTHOOTFIN **(fresh entrant)** | Muthoot Finance Ltd. | ROE 27.1%, D/E n/a (financial), EPS var 0.42: z 0.54, score 1.54 |
| 30 | MSUMI | Motherson Sumi Wiring India Ltd. | ROE 28.9%, D/E 0.11, EPS var 0.16: z 0.53, score 1.53 |
| 31 | SUZLON | Suzlon Energy Ltd. | ROE 33.4%, D/E 0.06, EPS var 6.60: z 0.51, score 1.51 |
| 32 | BLS | BLS International Services Ltd. | ROE 29.4%, D/E 0.17, EPS var 0.64: z 0.50, score 1.50 |
| 33 | HINDCOPPER **(fresh entrant)** | Hindustan Copper Ltd. | ROE 27.5%, D/E 0.03, EPS var 0.98: z 0.50, score 1.50 |
| 34 | HEROMOTOCO **(fresh entrant)** | Hero MotoCorp Ltd. | ROE 26.7%, D/E 0.04, EPS var 0.22: z 0.50, score 1.50 |
| 35 | NATIONALUM | National Aluminium Co. Ltd. | ROE 26.8%, D/E 0.00, EPS var 0.88: z 0.50, score 1.50 |
| 36 | EMAMILTD | Emami Ltd. | ROE 26.5%, D/E 0.06, EPS var 0.41: z 0.48, score 1.48 |
| 37 | MAZDOCK | Mazagoan Dock Shipbuilders Ltd. | ROE 26.4%, D/E 0.05, EPS var 0.50: z 0.48, score 1.48 |
| 38 | ECLERX | eClerx Services Ltd. | ROE 27.6%, D/E 0.15, EPS var 0.19: z 0.48, score 1.48 |
| 39 | PFC **(fresh entrant)** | Power Finance Corporation Ltd. | ROE 25.3%, D/E n/a (financial), EPS var 0.23: z 0.47, score 1.47 |
| 40 | BEL | Bharat Electronics Ltd. | ROE 25.3%, D/E 0.00, EPS var 0.38: z 0.47, score 1.47 |
| 41 | NBCC **(fresh entrant)** | NBCC (India) Ltd. | ROE 24.6%, D/E 0.00, EPS var 0.24: z 0.46, score 1.46 |
| 42 | COALINDIA | Coal India Ltd. | ROE 26.1%, D/E 0.12, EPS var 0.31: z 0.45, score 1.45 |
| 43 | GODFRYPHLP **(fresh entrant)** | Godfrey Phillips India Ltd. | ROE 24.6%, D/E 0.04, EPS var 0.17: z 0.44, score 1.44 |
| 44 | SOLARINDS | Solar Industries India Ltd. | ROE 27.7%, D/E 0.24, EPS var 0.23: z 0.44, score 1.44 |
| 45 | ABSLAMC | Aditya Birla Sun Life AMC Ltd. | ROE 24.1%, D/E n/a (financial), EPS var 0.18: z 0.43, score 1.43 |
| 46 | EMMVEE **(fresh entrant)** | Emmvee Photovoltaic Power Ltd. | ROE 29.3%, D/E 0.10, EPS var 4.90: z 0.43, score 1.43 |
| 47 | TRITURBINE | Triveni Turbine Ltd. | ROE 24.1%, D/E 0.02, EPS var 0.74: z 0.42, score 1.42 |
| 48 | PERSISTENT | Persistent Systems Ltd. | ROE 23.8%, D/E 0.06, EPS var 0.36: z 0.41, score 1.41 |
| 49 | AJANTPHARM **(fresh entrant)** | Ajanta Pharmaceuticals Ltd. | ROE 23.3%, D/E 0.06, EPS var 0.31: z 0.40, score 1.40 |
| 50 | NETWEB **(fresh entrant)** | Netweb Technologies India Ltd. | ROE 28.5%, D/E 0.39, EPS var 0.52: z 0.40, score 1.40 |

## Nifty500 Value 50

**Universe:** Nifty 500, top 400 by 6-month average turnover and free-float market cap, listed >= 1 month. **Score:** E/P (net profit / market cap), B/P (equity / market cap), S/P (revenue / market cap), dividend yield (latest-FY dividends / price); each z-scored; weighted z = 0.25 x the four z's; score = 1 + z if z >= 0 else 1/(1 - z). **Select:** the 50 highest scores (section 37).

Data as of **2026-11-23**; 344 stocks eligible; 50 selected; 35 are also in NSE's current list.

| Rank | Stock | Company | Why selected |
|---|---|---|---|
| 1 | TMPV | Tata Motors Passenger Vehicles Ltd | E/P 86.6%, B/P 117.5%, S/P 352%, DY 2.3%: z 5.31, score 6.31 |
| 2 | HINDPETRO | Hindustan Petroleum Corporation Lt | E/P 22.0%, B/P 80.0%, S/P 539%, DY 4.0%: z 3.69, score 4.69 |
| 3 | IOC | Indian Oil Corporation Ltd. | E/P 21.3%, B/P 107.2%, S/P 383%, DY 6.9%: z 3.62, score 4.62 |
| 4 | BPCL | Bharat Petroleum Corporation Ltd. | E/P 19.5%, B/P 75.6%, S/P 344%, DY 7.4%: z 3.18, score 4.18 |
| 5 | VEDL | Vedanta Ltd. | E/P 27.2%, B/P 53.9%, S/P 85%, DY 14.4%: z 3.17, score 4.17 |
| 6 | ONGC | Oil & Natural Gas Corporation Ltd. | E/P 17.8%, B/P 132.6%, S/P 217%, DY 6.1%: z 2.86, score 3.86 |
| 7 | PFC | Power Finance Corporation Ltd. | E/P 31.4%, B/P 124.2%, S/P 108%, DY 5.1%: z 2.68, score 3.68 |
| 8 | RECLTD | REC Ltd. | E/P 21.1%, B/P 109.5%, S/P 77%, DY 6.7%: z 2.27, score 3.27 |
| 9 | REDINGTON | Redington Ltd. | E/P 5.0%, B/P 39.2%, S/P 460%, DY 2.1%: z 2.10, score 3.10 |
| 10 | ZEEL | Zee Entertainment Enterprises Ltd. | E/P 3.9%, B/P 170.5%, S/P 118%, DY 3.4%: z 1.86, score 2.86 |
| 11 | ANGELONE **(fresh entrant)** | Angel One Ltd. | E/P 3.0%, B/P 19.8%, S/P 17%, DY 15.1%: z 1.79, score 2.79 |
| 12 | BANKINDIA | Bank of India | E/P 14.2%, B/P 124.3%, S/P 104%, DY 2.5%: z 1.67, score 2.67 |
| 13 | BANKBARODA | Bank of Baroda | E/P 14.1%, B/P 116.4%, S/P 94%, DY 3.0%: z 1.63, score 2.63 |
| 14 | CANBK | Canara Bank | E/P 16.2%, B/P 97.0%, S/P 104%, DY 3.0%: z 1.58, score 2.58 |
| 15 | LICHSGFIN | LIC Housing Finance Ltd. | E/P 16.8%, B/P 124.3%, S/P 87%, DY 1.7%: z 1.56, score 2.56 |
| 16 | COALINDIA | Coal India Ltd. | E/P 13.2%, B/P 50.6%, S/P 72%, DY 6.9%: z 1.50, score 2.50 |
| 17 | RPOWER | Reliance Power Ltd. | E/P -4.7%, B/P 225.0%, S/P 107%, DY 0.0%: z 1.47, score 2.47 |
| 18 | AWL | AWL Agri Business Ltd. | E/P 4.8%, B/P 47.9%, S/P 343%, DY 0.0%: z 1.37, score 2.37 |
| 19 | LICI **(fresh entrant)** | Life Insurance Corporation of Indi | E/P 11.2%, B/P 34.3%, S/P 190%, DY 2.9%: z 1.24, score 2.24 |
| 20 | NMDC | NMDC Ltd. | E/P 12.6%, B/P 57.5%, S/P 54%, DY 5.2%: z 1.21, score 2.21 |
| 21 | GAIL | GAIL (India) Ltd. | E/P 6.2%, B/P 73.0%, S/P 116%, DY 3.2%: z 1.10, score 2.10 |
| 22 | SAIL | Steel Authority of India Ltd. | E/P 5.0%, B/P 90.2%, S/P 166%, DY 1.0%: z 1.10, score 2.10 |
| 23 | UNIONBANK | Union Bank of India | E/P 12.2%, B/P 84.0%, S/P 67%, DY 2.3%: z 1.07, score 2.07 |
| 24 | HUDCO **(fresh entrant)** | Housing & Urban Development Corpor | E/P 12.7%, B/P 69.4%, S/P 42%, DY 3.5%: z 1.03, score 2.03 |
| 25 | PNB | Punjab National Bank | E/P 10.7%, B/P 87.1%, S/P 76%, DY 1.9%: z 1.03, score 2.03 |
| 26 | OIL | Oil India Ltd. | E/P 11.0%, B/P 84.4%, S/P 48%, DY 2.8%: z 1.02, score 2.02 |
| 27 | WIPRO **(fresh entrant)** | Wipro Ltd. | E/P 7.2%, B/P 47.4%, S/P 50%, DY 5.9%: z 1.01, score 2.01 |
| 28 | JPPOWER | Jaiprakash Power Ventures Ltd. | E/P 5.0%, B/P 140.3%, S/P 61%, DY 0.0%: z 0.92, score 1.92 |
| 29 | NLCINDIA **(fresh entrant)** | NLC India Ltd. | E/P 12.0%, B/P 68.3%, S/P 56%, DY 2.2%: z 0.87, score 1.87 |
| 30 | NTPC | NTPC Ltd. | E/P 9.0%, B/P 66.4%, S/P 61%, DY 2.8%: z 0.85, score 1.85 |
| 31 | GESHIP | Great Eastern Shipping Co. Ltd. | E/P 13.8%, B/P 79.4%, S/P 25%, DY 1.9%: z 0.84, score 1.84 |
| 32 | TATAINVEST **(fresh entrant)** | Tata Investment Corporation Ltd. | E/P 1.5%, B/P 98.4%, S/P 1%, DY 4.6%: z 0.83, score 1.83 |
| 33 | PETRONET | Petronet LNG Ltd. | E/P 8.0%, B/P 45.6%, S/P 89%, DY 3.1%: z 0.80, score 1.80 |
| 34 | HINDALCO | Hindalco Industries Ltd. | E/P 6.6%, B/P 67.5%, S/P 136%, DY 0.6%: z 0.78, score 1.78 |
| 35 | APOLLOTYRE **(fresh entrant)** | Apollo Tyres Ltd. | E/P 5.1%, B/P 62.6%, S/P 107%, DY 2.0%: z 0.76, score 1.76 |
| 36 | TATASTEEL **(fresh entrant)** | Tata Steel Ltd. | E/P 5.3%, B/P 50.2%, S/P 114%, DY 2.2%: z 0.73, score 1.73 |
| 37 | UPL | UPL Ltd. | E/P 4.7%, B/P 73.7%, S/P 110%, DY 1.1%: z 0.72, score 1.72 |
| 38 | NUVAMA **(fresh entrant)** | Nuvama Wealth Management Ltd. | E/P 3.2%, B/P 12.7%, S/P 14%, DY 7.9%: z 0.71, score 1.71 |
| 39 | ARE&M **(fresh entrant)** | Amara Raja Energy & Mobility Ltd. | E/P 6.7%, B/P 60.6%, S/P 103%, DY 1.5%: z 0.71, score 1.71 |
| 40 | BANDHANBNK | Bandhan Bank Ltd. | E/P 4.4%, B/P 92.1%, S/P 78%, DY 0.9%: z 0.69, score 1.69 |
| 41 | NATIONALUM | National Aluminium Co. Ltd. | E/P 10.6%, B/P 39.4%, S/P 33%, DY 3.7%: z 0.68, score 1.68 |
| 42 | M&MFIN **(fresh entrant)** | Mahindra & Mahindra Financial Serv | E/P 7.2%, B/P 66.8%, S/P 53%, DY 2.3%: z 0.67, score 1.67 |
| 43 | INDIANB | Indian Bank | E/P 9.3%, B/P 63.7%, S/P 54%, DY 1.7%: z 0.65, score 1.65 |
| 44 | TATACHEM | Tata Chemicals Ltd. | E/P -10.3%, B/P 127.7%, S/P 88%, DY 1.7%: z 0.61, score 1.61 |
| 45 | MAHABANK | Bank of Maharashtra | E/P 9.4%, B/P 44.3%, S/P 39%, DY 2.6%: z 0.55, score 1.55 |
| 46 | APTUS **(fresh entrant)** | Aptus Value Housing Finance India  | E/P 9.8%, B/P 52.8%, S/P 23%, DY 2.4%: z 0.54, score 1.54 |
| 47 | YESBANK **(fresh entrant)** | Yes Bank Ltd. | E/P 6.3%, B/P 91.9%, S/P 54%, DY 0.0%: z 0.54, score 1.54 |
| 48 | HDFCBANK **(fresh entrant)** | HDFC Bank Ltd. | E/P 6.3%, B/P 46.5%, S/P 28%, DY 3.3%: z 0.51, score 1.51 |
| 49 | SBIN | State Bank of India | E/P 8.3%, B/P 57.0%, S/P 49%, DY 1.4%: z 0.49, score 1.49 |
| 50 | IRFC **(fresh entrant)** | Indian Railway Finance Corporation | E/P 6.6%, B/P 53.7%, S/P 26%, DY 2.6%: z 0.47, score 1.47 |

## Nifty Capital Markets

**Universe:** Nifty 500 members of the capital-markets basic industries (asset managers, exchanges and data platforms, depositories, stockbrokers, distributors, ratings, other capital-market services; curated list, NSE's mapping is not available). **Select:** the 20 largest by 6-month average free-float market cap; no 1.5x entry test in a fresh build (thematic criteria).

Data as of **2026-11-23**; 20 stocks eligible; 20 selected; 17 are also in NSE's current list.

| Rank | Stock | Company | Why selected |
|---|---|---|---|
| 1 | BSE | BSE Ltd. | Exchange and Data Platform; free-float cap 146525 cr, rank 1 |
| 2 | GROWW | Billionbrains Garage Ventures Ltd. | Stockbroking & Allied; free-float cap 90372 cr, rank 2 |
| 3 | MCX | Multi Commodity Exchange of India  | Exchange and Data Platform; free-float cap 78676 cr, rank 3 |
| 4 | HDFCAMC | HDFC Asset Management Company Ltd. | Asset Management Company; free-float cap 51816 cr, rank 4 |
| 5 | 360ONE | 360 ONE WAM Ltd. | Asset Management Company; free-float cap 44844 cr, rank 5 |
| 6 | CDSL | Central Depository Services (India | Depositories, Clearing Houses and Other Intermediaries; free-float cap 23551 cr, rank 6 |
| 7 | ICICIAMC | ICICI Prudential Asset Management  | Asset Management Company; free-float cap 22153 cr, rank 7 |
| 8 | ANANDRATHI | Anand Rathi Wealth Ltd. | Financial Products Distributor; free-float cap 20601 cr, rank 8 |
| 9 | ANGELONE | Angel One Ltd. | Stockbroking & Allied; free-float cap 20470 cr, rank 9 |
| 10 | NAM-INDIA | Nippon Life India Asset Management | Asset Management Company; free-float cap 20328 cr, rank 10 |
| 11 | MOTILALOFS | Motilal Oswal Financial Services L | Stockbroking & Allied; free-float cap 19657 cr, rank 11 |
| 12 | CAMS | Computer Age Management Services L | Other Capital Market related Services; free-float cap 18473 cr, rank 12 |
| 13 | NUVAMA | Nuvama Wealth Management Ltd. | Stockbroking & Allied; free-float cap 15066 cr, rank 13 |
| 14 | KFINTECH | Kfin Technologies Ltd. | Other Capital Market related Services; free-float cap 13313 cr, rank 14 |
| 15 | UTIAMC | UTI Asset Management Company Ltd. | Asset Management Company; free-float cap 11576 cr, rank 15 |
| 16 | CRISIL **(fresh entrant)** | CRISIL Ltd. | Ratings; free-float cap 10641 cr, rank 16 |
| 17 | IEX | Indian Energy Exchange Ltd. | Exchange and Data Platform; free-float cap 10523 cr, rank 17 |
| 18 | CHOICEIN **(fresh entrant)** | Choice International Ltd. | Stockbroking & Allied; free-float cap 7772 cr, rank 18 |
| 19 | ABSLAMC | Aditya Birla Sun Life AMC Ltd. | Asset Management Company; free-float cap 7515 cr, rank 19 |
| 20 | JMFINANCIL **(fresh entrant)** | JM Financial Ltd. | Other Capital Market related Services; free-float cap 4946 cr, rank 20 |

## Nifty Midcap150 Momentum 50

**Universe:** Nifty Midcap 150. **Exclusions:** listed < 1 year; circuit hits >= 20% of 6-month days for stocks without F&O contracts only; no pledge or turnover filters. **Score:** as Momentum 50: MR6 = 6-month return / sigma, MR12 = 12-month return / sigma, each z-scored over the eligible universe; weighted z = 0.5 z(MR12) + 0.5 z(MR6); score = 1 + z if z >= 0 else 1/(1 - z). **Select:** the 50 highest scores (NSE methodology section 19).

Data as of **2026-11-23**; 146 stocks eligible; 50 selected; 20 are also in NSE's current list.

| Rank | Stock | Company | Why selected |
|---|---|---|---|
| 1 | LAURUSLABS | Laurus Labs Ltd. | R6 74.1%, R12 129.9%, sigma 32.4%: MR6 2.28, MR12 4.00, z 4.30, score 5.30 |
| 2 | LENSKART **(fresh entrant)** | Lenskart Solutions Ltd. | R6 36.4%, R12 74.1%, sigma 34.2%: MR6 1.06, MR12 2.17, z 2.18, score 3.18 |
| 3 | AUROPHARMA | Aurobindo Pharma Ltd. | R6 25.9%, R12 46.4%, sigma 26.4%: MR6 0.98, MR12 1.76, z 1.86, score 2.86 |
| 4 | NYKAA | FSN E-Commerce Ventures Ltd. | R6 36.1%, R12 33.6%, sigma 27.4%: MR6 1.32, MR12 1.22, z 1.80, score 2.80 |
| 5 | ANTHEM **(fresh entrant)** | Anthem Biosciences Ltd. | R6 26.0%, R12 50.8%, sigma 29.0%: MR6 0.90, MR12 1.75, z 1.79, score 2.79 |
| 6 | FLUOROCHEM **(fresh entrant)** | Gujarat Fluorochemicals Ltd. | R6 34.9%, R12 43.0%, sigma 31.4%: MR6 1.11, MR12 1.37, z 1.73, score 2.73 |
| 7 | INDHOTEL **(fresh entrant)** | Indian Hotels Co. Ltd. | R6 38.5%, R12 21.7%, sigma 25.7%: MR6 1.50, MR12 0.85, z 1.72, score 2.72 |
| 8 | KALYANKJIL **(fresh entrant)** | Kalyan Jewellers India Ltd. | R6 83.9%, R12 29.2%, sigma 50.3%: MR6 1.67, MR12 0.58, z 1.69, score 2.69 |
| 9 | FEDERALBNK | Federal Bank Ltd. | R6 24.5%, R12 39.5%, sigma 26.4%: MR6 0.93, MR12 1.50, z 1.66, score 2.66 |
| 10 | MAHABANK | Bank of Maharashtra | R6 23.1%, R12 66.6%, sigma 36.5%: MR6 0.63, MR12 1.82, z 1.62, score 2.62 |
| 11 | MCX | Multi Commodity Exchange of India  | R6 21.2%, R12 77.8%, sigma 40.8%: MR6 0.52, MR12 1.90, z 1.57, score 2.57 |
| 12 | RADICO | Radico Khaitan Ltd | R6 31.8%, R12 44.5%, sigma 33.7%: MR6 0.94, MR12 1.32, z 1.56, score 2.56 |
| 13 | PHOENIXLTD **(fresh entrant)** | Phoenix Mills Ltd. | R6 28.5%, R12 31.1%, sigma 27.7%: MR6 1.03, MR12 1.12, z 1.51, score 2.51 |
| 14 | PAYTM | One 97 Communications Ltd. | R6 54.7%, R12 31.0%, sigma 41.7%: MR6 1.31, MR12 0.74, z 1.50, score 2.50 |
| 15 | GLENMARK | Glenmark Pharmaceuticals Ltd. | R6 16.8%, R12 36.5%, sigma 28.4%: MR6 0.59, MR12 1.29, z 1.25, score 2.25 |
| 16 | MARICO | Marico Ltd. | R6 11.9%, R12 28.2%, sigma 21.4%: MR6 0.56, MR12 1.32, z 1.24, score 2.24 |
| 17 | COFORGE **(fresh entrant)** | Coforge Ltd. | R6 50.7%, R12 12.2%, sigma 39.1%: MR6 1.30, MR12 0.31, z 1.23, score 2.23 |
| 18 | JSWINFRA **(fresh entrant)** | JSW Infrastructure Ltd. | R6 28.4%, R12 30.8%, sigma 34.0%: MR6 0.83, MR12 0.90, z 1.21, score 2.21 |
| 19 | MOTILALOFS **(fresh entrant)** | Motilal Oswal Financial Services L | R6 40.4%, R12 28.7%, sigma 41.2%: MR6 0.98, MR12 0.70, z 1.20, score 2.20 |
| 20 | IPCALAB **(fresh entrant)** | Ipca Laboratories Ltd. | R6 19.1%, R12 25.0%, sigma 27.2%: MR6 0.70, MR12 0.92, z 1.12, score 2.12 |
| 21 | MEDANTA **(fresh entrant)** | Global Health Ltd. | R6 26.2%, R12 20.4%, sigma 30.0%: MR6 0.87, MR12 0.68, z 1.11, score 2.11 |
| 22 | AJANTPHARM | Ajanta Pharmaceuticals Ltd. | R6 13.0%, R12 29.3%, sigma 25.9%: MR6 0.50, MR12 1.13, z 1.08, score 2.08 |
| 23 | PETRONET **(fresh entrant)** | Petronet LNG Ltd. | R6 20.3%, R12 19.9%, sigma 30.8%: MR6 0.66, MR12 0.65, z 0.91, score 1.91 |
| 24 | GROWW **(fresh entrant)** | Billionbrains Garage Ventures Ltd. | R6 17.1%, R12 36.2%, sigma 41.3%: MR6 0.41, MR12 0.88, z 0.86, score 1.86 |
| 25 | APARINDS | Apar Industries Ltd. | R6 8.1%, R12 54.9%, sigma 47.7%: MR6 0.17, MR12 1.15, z 0.83, score 1.83 |
| 26 | GLAXO **(fresh entrant)** | Glaxosmithkline Pharmaceuticals Lt | R6 22.2%, R12 5.1%, sigma 27.2%: MR6 0.82, MR12 0.19, z 0.76, score 1.76 |
| 27 | LODHA **(fresh entrant)** | Lodha Developers Ltd. | R6 29.9%, R12 6.2%, sigma 40.7%: MR6 0.74, MR12 0.15, z 0.67, score 1.67 |
| 28 | BHEL | Bharat Heavy Electricals Ltd. | R6 -0.3%, R12 42.9%, sigma 38.8%: MR6 -0.01, MR12 1.11, z 0.66, score 1.66 |
| 29 | KPRMILL **(fresh entrant)** | K.P.R. Mill Ltd. | R6 24.9%, R12 11.8%, sigma 41.0%: MR6 0.61, MR12 0.29, z 0.65, score 1.65 |
| 30 | ABCAPITAL | Aditya Birla Capital Ltd. | R6 14.5%, R12 16.1%, sigma 33.0%: MR6 0.44, MR12 0.49, z 0.64, score 1.64 |
| 31 | MANKIND **(fresh entrant)** | Mankind Pharma Ltd. | R6 10.1%, R12 16.2%, sigma 28.7%: MR6 0.35, MR12 0.56, z 0.61, score 1.61 |
| 32 | ASTERDM **(fresh entrant)** | Aster DM Quality Care Ltd. | R6 8.5%, R12 18.8%, sigma 30.1%: MR6 0.28, MR12 0.62, z 0.59, score 1.59 |
| 33 | LGEINDIA **(fresh entrant)** | LG Electronics India Ltd. | R6 16.6%, R12 7.1%, sigma 29.5%: MR6 0.56, MR12 0.24, z 0.59, score 1.59 |
| 34 | LICHSGFIN **(fresh entrant)** | LIC Housing Finance Ltd. | R6 13.7%, R12 10.4%, sigma 28.8%: MR6 0.47, MR12 0.36, z 0.59, score 1.59 |
| 35 | IDFCFIRSTB **(fresh entrant)** | IDFC First Bank Ltd. | R6 19.7%, R12 6.6%, sigma 33.1%: MR6 0.60, MR12 0.20, z 0.59, score 1.59 |
| 36 | UNOMINDA **(fresh entrant)** | UNO Minda Ltd. | R6 23.2%, R12 3.8%, sigma 35.0%: MR6 0.66, MR12 0.11, z 0.59, score 1.59 |
| 37 | PIRAMALFIN **(fresh entrant)** | Piramal Finance Ltd. | R6 2.3%, R12 27.2%, sigma 32.8%: MR6 0.07, MR12 0.83, z 0.55, score 1.55 |
| 38 | PRESTIGE **(fresh entrant)** | Prestige Estates Projects Ltd. | R6 23.2%, R12 0.6%, sigma 34.7%: MR6 0.67, MR12 0.02, z 0.53, score 1.53 |
| 39 | UNITDSPR **(fresh entrant)** | United Spirits Ltd. | R6 16.4%, R12 1.8%, sigma 26.3%: MR6 0.62, MR12 0.07, z 0.53, score 1.53 |
| 40 | OBEROIRLTY **(fresh entrant)** | Oberoi Realty Ltd. | R6 9.0%, R12 12.9%, sigma 28.1%: MR6 0.32, MR12 0.46, z 0.52, score 1.52 |
| 41 | LLOYDSME | Lloyds Metals And Energy Ltd. | R6 -5.7%, R12 39.3%, sigma 36.5%: MR6 -0.16, MR12 1.08, z 0.52, score 1.52 |
| 42 | PERSISTENT **(fresh entrant)** | Persistent Systems Ltd. | R6 20.9%, R12 -1.1%, sigma 34.8%: MR6 0.60, MR12 -0.03, z 0.45, score 1.45 |
| 43 | BANKINDIA | Bank of India | R6 13.7%, R12 8.1%, sigma 34.7%: MR6 0.39, MR12 0.23, z 0.44, score 1.44 |
| 44 | INDIANB | Indian Bank | R6 12.0%, R12 7.2%, sigma 33.0%: MR6 0.36, MR12 0.22, z 0.41, score 1.41 |
| 45 | LTTS **(fresh entrant)** | L&T Technology Services Ltd. | R6 23.0%, R12 -4.9%, sigma 38.2%: MR6 0.60, MR12 -0.13, z 0.39, score 1.39 |
| 46 | INDUSINDBK | IndusInd Bank Ltd. | R6 5.3%, R12 12.2%, sigma 31.3%: MR6 0.17, MR12 0.39, z 0.36, score 1.36 |
| 47 | BLUESTARCO **(fresh entrant)** | Blue Star Ltd. | R6 12.3%, R12 1.1%, sigma 34.4%: MR6 0.36, MR12 0.03, z 0.29, score 1.29 |
| 48 | NAUKRI **(fresh entrant)** | Info Edge (India) Ltd. | R6 19.3%, R12 -10.7%, sigma 31.3%: MR6 0.62, MR12 -0.34, z 0.27, score 1.27 |
| 49 | GVT&D | GE Vernova T&D India Ltd. | R6 -18.5%, R12 45.6%, sigma 45.2%: MR6 -0.41, MR12 1.01, z 0.27, score 1.27 |
| 50 | OFSS | Oracle Financial Services Software | R6 -2.9%, R12 19.3%, sigma 33.2%: MR6 -0.09, MR12 0.58, z 0.27, score 1.27 |

## BSE Enhanced Value Index

**Universe:** BSE LargeMidCap. **Eligibility:** average daily free-float market cap >= Rs 2,000 cr; annualised traded value (median of monthly medians of daily value x 250) >= Rs 1,000 cr; turnover ratio (annualised traded value / free-float cap) >= 20%; at most 5 non-trading days in 6 months. **Score:** B/P (book value / market cap), E/P (earnings / market cap) and S/P (sales / market cap), each winsorised at the 2.5th/97.5th percentile and z-scored; average z of the available ratios, clipped to [-4, 4]; value score = 1 + z if z > 0 else 1/(1 - z). **Select:** the 30 highest value scores (BSE Index Services, `BSE_Factor_Indices_Methodology.pdf`, August 2026 edition, "BSE Enhanced Value Index" and "Appendix A - Value Score").

Data as of **2026-11-23**; 244 stocks eligible; 30 selected; 22 are also in BSE's current list.

| Rank | Stock | Company | Why selected |
|---|---|---|---|
| 1 | TMPV | Tata Motors Passenger Vehicles Ltd | B/P 117.5%, E/P 86.6%, S/P 352%: z 3.47, score 4.47 |
| 2 | IOC | Indian Oil Corporation Ltd. | B/P 107.2%, E/P 21.3%, S/P 383%: z 3.35, score 4.35 |
| 3 | ONGC | Oil & Natural Gas Corporation Ltd. | B/P 132.6%, E/P 17.8%, S/P 217%: z 3.34, score 4.34 |
| 4 | HINDPETRO | Hindustan Petroleum Corporation Lt | B/P 80.0%, E/P 22.0%, S/P 539%: z 3.02, score 4.02 |
| 5 | BPCL | Bharat Petroleum Corporation Ltd. | B/P 75.6%, E/P 19.5%, S/P 344%: z 2.97, score 3.97 |
| 6 | PFC | Power Finance Corporation Ltd. | B/P 124.2%, E/P 31.4%, S/P 108%: z 2.93, score 3.93 |
| 7 | CENTRALBK | Central Bank of India | B/P 129.0%, E/P 15.0%, S/P 120%: z 2.69, score 3.69 |
| 8 | RECLTD | REC Ltd. | B/P 109.5%, E/P 21.1%, S/P 77%: z 2.53, score 3.53 |
| 9 | GICRE | General Insurance Corporation of I | B/P 120.4%, E/P 16.5%, S/P 91%: z 2.53, score 3.53 |
| 10 | LICHSGFIN | LIC Housing Finance Ltd. | B/P 124.3%, E/P 16.8%, S/P 87%: z 2.51, score 3.51 |
| 11 | BANKINDIA | Bank of India | B/P 124.3%, E/P 14.2%, S/P 104%: z 2.49, score 3.49 |
| 12 | CANBK | Canara Bank | B/P 97.0%, E/P 16.2%, S/P 104%: z 2.40, score 3.40 |
| 13 | BANKBARODA | Bank of Baroda | B/P 116.4%, E/P 14.1%, S/P 94%: z 2.36, score 3.36 |
| 14 | SAIL | Steel Authority of India Ltd. | B/P 90.2%, E/P 5.0%, S/P 166%: z 2.01, score 3.01 |
| 15 | LICI | Life Insurance Corporation of Indi | B/P 34.3%, E/P 11.2%, S/P 190%: z 1.83, score 2.83 |
| 16 | HINDALCO | Hindalco Industries Ltd. | B/P 67.5%, E/P 6.6%, S/P 136%: z 1.60, score 2.60 |
| 17 | PNB | Punjab National Bank | B/P 87.1%, E/P 10.7%, S/P 76%: z 1.57, score 2.57 |
| 18 | UNIONBANK | Union Bank of India | B/P 84.0%, E/P 12.2%, S/P 67%: z 1.57, score 2.57 |
| 19 | UCOBANK | UCO Bank | B/P 99.6%, E/P 8.0%, S/P 81%: z 1.55, score 2.55 |
| 20 | GAIL | GAIL (India) Ltd. | B/P 73.0%, E/P 6.2%, S/P 116%: z 1.44, score 2.44 |
| 21 | COALINDIA | Coal India Ltd. | B/P 50.6%, E/P 13.2%, S/P 72%: z 1.29, score 2.29 |
| 22 | OIL | Oil India Ltd. | B/P 84.4%, E/P 11.0%, S/P 48%: z 1.29, score 2.29 |
| 23 | UPL **(fresh entrant)** | UPL Ltd. | B/P 73.7%, E/P 4.7%, S/P 110%: z 1.27, score 2.27 |
| 24 | NLCINDIA **(fresh entrant)** | NLC India Ltd. | B/P 68.3%, E/P 12.0%, S/P 56%: z 1.25, score 2.25 |
| 25 | HUDCO **(fresh entrant)** | Housing & Urban Development Corpor | B/P 69.4%, E/P 12.7%, S/P 42%: z 1.19, score 2.19 |
| 26 | NMDC **(fresh entrant)** | NMDC Ltd. | B/P 57.5%, E/P 12.6%, S/P 54%: z 1.15, score 2.15 |
| 27 | APOLLOTYRE **(fresh entrant)** | Apollo Tyres Ltd. | B/P 62.6%, E/P 5.1%, S/P 107%: z 1.14, score 2.14 |
| 28 | IDBI **(fresh entrant)** | IDBI Bank Ltd. | B/P 81.3%, E/P 11.0%, S/P 34%: z 1.11, score 2.11 |
| 29 | TATASTEEL **(fresh entrant)** | Tata Steel Ltd. | B/P 50.2%, E/P 5.3%, S/P 114%: z 1.08, score 2.08 |
| 30 | YESBANK **(fresh entrant)** | Yes Bank Ltd. | B/P 91.9%, E/P 6.3%, S/P 54%: z 1.07, score 2.07 |
