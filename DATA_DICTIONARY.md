# Data dictionary: `bonds.parquet`

The modelling dataset. Made by `prepare_data.ipynb` from the original `bond_month_panel.parquet` by keeping
19 of its 46 columns, dropping rows with a negative spread, and dropping the "gap" months.

**One row = one corporate bond on one month-end date** (a *bond-month*). The same bond appears once per month for
as long as it trades.

- **Period:** January 2024 to March 2026 (25 month-end dates after removing the 2 gap months)
- **Size:** 175,214 rows, about 14,000 bonds from about 880 companies, roughly 7,000 bonds per date
- **Bonds included:** plain fixed-coupon US corporate bonds, issued by a company with a listed stock, that traded on
  the month-end day, with 1 to 30.5 years left to maturity

## Sources

| Source | What it gives |
|---|---|
| TRACE (FINRA's record of every US corporate bond trade, via WRDS) | Each bond's yield, trades and volume |
| TRACE bond master file | Issuer, coupon, maturity, credit grade |
| US Treasury yield curve (treasury.gov) | The risk-free yield the spread is measured against |
| FRED | High-yield index spread, VIX |
| Stock prices and quarterly balance sheets | The issuing company's market value, debt, volatility and return, as known on each date |

## Columns

### Identifiers (not model inputs)

| Column | Type | Meaning |
|---|---|---|
| `snapshot_date` | date | The month-end date of the row (the last bond trading day of the month) |
| `cusip_id` | text | The bond's unique 9-character ID (CUSIP) |
| `issuer_ticker` | text | Stock ticker of the company that issued the bond, e.g. `MSFT`. Used to group a company's bonds together |
| `partition` | text | Which part of the time split the row belongs to: `train` (Jan 2024 to May 2025, 17 months), `valid` (Jul to Oct 2025, 4 months), `test` (Dec 2025 to Mar 2026, 4 months) |

### Target

| Column | Type | Unit | Meaning |
|---|---|---|---|
| `spread_bps` | number | basis points (1 bp = 0.01%) | **What we predict.** The bond's yield minus the US Treasury yield for the same maturity: the extra return investors demand for the risk that the company does not pay them back. Median about 85 bp for investment grade, 190 bp for high yield |

### Helper (not a model input)

| Column | Type | Meaning |
|---|---|---|
| `maturity_bucket` | category | `years_to_maturity` grouped into 1-3y, 3-5y, 5-7y, 7-10y, 10-20y, 20y+. Kept only to build the matrix-pricing baseline (the median spread of bonds with the same grade, maturity bucket and sector) |

### Features (the 13 model inputs)

| Group | Column | Type | Unit | Meaning | Expected effect on the spread |
|---|---|---|---|---|---|
| Bond | `years_to_maturity` | number | years | Time until the bond repays its face value | Longer = more time for things to go wrong = **wider** |
| Bond | `coupon_pct` | number | % per year | Interest the bond pays each year, as a % of face value. Riskier companies had to offer higher coupons when they borrowed | Higher = **wider** |
| Bond | `grade_bucket` | category | `IG` / `HY` | Credit grade. **IG** (investment grade) = safer companies; **HY** (high yield, "junk") = riskier ones. From TRACE's grade flag | HY much **wider** |
| Liquidity | `log_par_volume_month` | number | log(USD) | log(1 + face value of the bond traded during the month). How much it trades | More trading = slightly **narrower** |
| Liquidity | `trade_days_in_month` | integer | days (1 to 23) | Number of days in the month the bond traded at least once. How often it trades | More days = **narrower** |
| Company | `sector` | category | 12 values | The issuer's industry (GICS sector, e.g. Financials, Energy). `Unknown` where the company's stock could not be matched | Varies by sector |
| Company | `log_market_cap` | number | log(USD) | log of the company's stock market value. A measure of size | Bigger company = **narrower** |
| Company | `leverage` | number | ratio 0 to 1 | Total debt / (total debt + market value of shares). How much of the company is financed by debt | More debt = **wider** |
| Company | `vol_252d` | number | annualised, e.g. 0.25 = 25% | Volatility of the company's daily stock returns over the past year. How uncertain the stock market is about the company | More volatile = **wider** |
| Company | `ret_252d` | number | fraction, e.g. -0.10 = -10% | The company's stock return over the past year | Falling stock = **wider** |
| Market | `ust_10y_pct` | number | % | 10-year US Treasury yield: the general level of interest rates | Weak |
| Market | `hy_oas_bps` | number | bp | Average spread of the whole US high-yield bond market (ICE BofA index). The market's overall mood about credit risk | Higher = **wider** for every bond |
| Market | `vix` | number | index points | VIX: the expected volatility of the S&P 500, the "fear index" | Higher = **wider** |

Market features have **one value per date**: every bond on the same date shares them. They tell the model when the
whole market has moved.

**Missing values:** only the company features have gaps, mostly for companies whose stock could not be matched to
the bond issuer (`sector = Unknown`). Share of training rows missing: `leverage` 13%, `log_market_cap` 6%,
`vol_252d` and `ret_252d` 3%. They are left empty in the file and filled in inside each model.

**One fix made in `prepare_data.ipynb`:** Berkshire Hathaway's (BRK, BRK.A) market cap came out near $900
trillion. Its Class A share price (about $700,000) had been multiplied by the count of all its shares, which also
made its leverage close to 0. Any market cap above $5 trillion is blanked, together with that row's leverage. This
affects 2,888 rows, all of them Berkshire.

## Columns dropped from the original file

| Column(s) | Why dropped |
|---|---|
| `yield_pct`, `ust_yield_at_maturity_pct` | **Leakage**: the spread is computed from them (spread = yield minus Treasury yield) |
| `price` | **Leakage**: price and yield are two ways of stating the same thing |
| `spread_change_next_bps`, `widens_25bp` | **Future information**: next month's spread change. Used for a classification task we are not doing |
| `bond_age_years` | **Future information**: dated from the bond's latest master record, which can be written after the trade |
| `is_subordinated` | **Constant**: False on every row |
| `is_144a` | **Almost constant**: True on 177 of 190,000 rows |
| `grade` | **Duplicate**: the raw I/H letter behind `grade_bucket`, before a cleaning fix |
| `debt_type` | Raw TRACE code, 44 values, 18% `UNKNOWN`; almost all rows are senior notes |
| `issuer_name` | Identifier only; `issuer_ticker` already identifies the company |
| `n_trades`, `log_par_volume`, `has_inst_trade` | Trading on the single month-end day; the monthly liquidity features cover the same thing more steadily |
| `n_bonds_issuer`, `issuer_log_par_volume_month` | Company size and activity; overlap with `log_market_cap` |
| `sector_is_pit` | Technical flag about how the sector was sourced |
| `vol_20d`, `vol_60d` | Shorter-window versions of `vol_252d` (correlation up to 0.84) |
| `mom_12_1` | Almost the same as `ret_252d` (correlation 0.95) |
| `beta_252d` | Sensitivity to the S&P 500; weak link to the spread, overlaps `vol_252d` |
| `total_debt` | Already inside `leverage` |
| `naive_dd` | Distance to default: a formula built from leverage and volatility, which we keep (correlation with `leverage` -0.79); hard to explain |
| `ust_2y_pct`, `slope_2s10s_bps`, `sofr_pct` | Other interest-rate measures; `ust_10y_pct` is enough |
| `bbb_oas_bps` | BBB index spread; moves with `hy_oas_bps` (correlation 0.84) |

## Rows dropped from the original file

- **Negative spreads: 644 rows (0.3%)** in every partition (394 train, 105 valid, 87 test, 58 gap). A corporate
  bond should always yield more than the US Treasury, so a negative spread almost always means a bad yield, often
  a bank note the issuer can repay early, quoted to that date. Applied to every partition because it is a
  data-quality rule.
- **Gap months:** the rows in the two **gap** months (June and November 2025). They sit between train, valid and
test only to stop near-identical months leaking across the split, and are never used.

## Known limits

- Some bonds can be repaid early by the company (callable bonds). Their yield is quoted to the earliest repayment
  date, which adds noise. The worst cases (negative spreads) were dropped; milder ones remain.
- The grade is the bond's latest one, not necessarily its grade on each date.
- Two years of data, one interest-rate environment: results may not hold in a crisis.
