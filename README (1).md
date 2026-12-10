# Polyethylene: Crude-to-Margin Screening Dashboard

A small, transparent model and Power BI dashboard that shows how oil and gas prices change the **cash cost of making polyethylene (PE)** for three producer groups, and who makes or loses money at a given market price.

**Producer groups**
- Middle East ethane (gas-based, cheapest feedstock)
- U.S. Gulf ethane (gas-based)
- Naphtha (Europe / Asia, crude-based)

## The idea in one line
One change (for example, crude oil rising) flows through feedstock cost, then PE cash cost, then margin, for each producer group.

## Dashboard preview
![Dashboard, Oct 2026](screenshots/dashboard_oct2026.png)
![Dashboard, Jan 2015](screenshots/dashboard_jan2015.png)

## Key result (screening level)
| Month | Brent (USD/bbl) | Reference PE price (USD/t) | Naphtha margin | U.S. ethane margin |
|---|---|---|---|---|
| Jan 2015 | ~48 | ~985 | about +175 | about +573 |
| Oct 2026 | ~124 | 1,150 | about -474 | about +809 |

When crude is cheap, naphtha-based producers are profitable. When crude spikes, they are squeezed while gas-based producers keep strong margins.

## How the model works
1. Convert market prices to feedstock prices in USD per tonne:
   - Ethane = Henry Hub gas (USD/MMBtu) x MMBtu per tonne x price multiple
   - Naphtha = Brent (USD/bbl) x bbl per tonne x price multiple
2. Feedstock cost per tonne of ethylene = feedstock price x tonnes of feedstock needed.
3. Subtract a co-product credit (valuable by-products of a naphtha cracker) and add a conversion cost.
4. Add polymerisation cost to get PE cash cost per tonne.
5. Margin = reference price - PE cash cost.

All assumptions sit on one sheet (`Assumptions`) so they can be changed and checked.

## Data sources
- Brent crude, monthly: FRED (MCOILBRENTEU)
- Henry Hub natural gas, monthly: FRED (MHHNGSP)
- U.S. thermoplastic resins price index: BLS via FRED (WPU06621201), used to move the price over time
- PE reference price: ECHEMI international PE price list (China CFR HDPE quote, Dec 2026). Some digits are hidden on the public page, so 1,150 USD/t is a working value.

## Limitations (please read)
- Screening-level model. Yields, conversion costs, co-product values and the Middle East gas price are estimates, not plant data.
- The PE price level is anchored to one partly hidden quote. The shape over time comes from a resin index that covers all thermoplastics, not only PE.
- Margins are cash margins, before depreciation, overheads and freight.
- Bars have equal width. Capacity data is not yet included, so this is not yet a full cost curve.

## Repository contents
- `PE_Cost_Model.xlsx` - Excel model (prices, assumptions, step-by-step cost build-up, cost curve)
- `PE_Dashboard.pbix` - Power BI dashboard
- `PE_Project_Brief.pdf` - one-page summary
- `screenshots/` - dashboard views for Oct 2026 and Jan 2015

## Skills shown
Energy and petrochemical economics, feedstock and cost-curve logic, Excel modelling with named assumptions, Power Query (unpivot), DAX measures, Power BI dashboarding.

## Next steps
- Add plant-level capacity to give the cost curve real widths
- Replace the ethane and naphtha proxies with sourced price series
- Add a supply and demand balance and a price outlook (Bear / Base / Bull)

Author: Nikhil Ranjan
