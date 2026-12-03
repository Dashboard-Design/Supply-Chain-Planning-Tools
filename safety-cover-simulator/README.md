# Safety Cover Simulator

A single-file HTML tool that answers one planning question:

> **How many spare days of stock does each supplier really need?**

Upload your purchase-order history, choose how much protection you want, and see how many orders would have been protected, what is still at risk, and roughly what the extra stock would cost. Nothing to install, no server, no license: open the file in a browser.

## The problem (in plain words)

Suppliers promise a lead time, for example "30 days". In reality, some deliver late. To protect against late deliveries, planners hold **safety cover**: extra days of stock, so the shelves do not run empty while waiting.

The common mistake is setting the same safety cover for every supplier without checking how late each one actually is. Then:

- reliable suppliers get too much cover, so money is tied up in stock you do not need
- unreliable suppliers get too little, so you run short

In the sample dataset, 31% of orders arrived later than the safety cover could absorb, and the amount of cover held had almost no relationship to how late the supplier actually was.

## What the tool does

1. Reads your purchase orders (CSV or Excel).
2. Measures each supplier's real delays from `delay_days`.
3. Recommends the safety cover each supplier needs to cover your chosen share of past delays (default 90%).
4. Replays your history with the new cover and shows how many orders would no longer have been short.
5. Lets you override any supplier by typing your own number.
6. Estimates the extra stock value the new cover would add.

On the included dataset at the 90% target, orders under cover go from **31% to 6%**, and average cover goes from 7.5 to 15.2 days. The cost is more stock, which the "Extra cover value" column estimates. Cover is added where it is needed and could be reduced where it is not.

## Key terms

| Term | Meaning |
|---|---|
| **Quoted lead time** | Days the supplier promised, from order to arrival |
| **Delay days** | How many days later than promised the order arrived |
| **Safety cover** | Spare days of stock you hold to absorb delays |
| **Cover margin** | Safety cover − delay days. Negative means the delay was longer than the cover, so the order was short |
| **Delay at target** | The delay that your target % of a supplier's orders stayed within. At 90%, 9 of 10 orders were no later than this |
| **Order cycle** | Days one order is meant to last. Used only for the cost estimate |

## How to use it

1. Open `Safety_Cover_Simulator.html` in a browser (it needs internet once to load the Excel reader).
2. Press **Sample** to try it, or upload your own CSV/Excel file. **Paste** also works with tab-separated data.
3. Set **Cover this % of delays**. Higher means fewer short orders but more stock.
4. Optionally set an **extra buffer** in days and your **order cycle**.
5. Open **New safety cover by supplier** to override any supplier. Blank means "use the recommendation".
6. Use the Supplier and Item filters, the column chips, and **Only rows still short** to explore. Hover a column header for its definition (English and Farsi).

Colors show where each column comes from: **gray = from your file**, **blue = calculated**, **amber = the suggestion**.

## Input columns

Required: `supplier_id`, `item_id`, `delay_days`, `safety_cover_days`.

Optional (shown if present): `id`, `ordered_on`, `warehouse`, `quantity`, `unit_cost`, `order_value`, `quoted_lead_days`, `expected_delay_days`, `delay_share`, `actual_lead_days`, `cover_margin_days`. If `cover_margin_days` is missing it is calculated. `order_value` is needed for the value cards. Header names are not case-sensitive.

## Calculated columns

| Column | Formula |
|---|---|
| Delay at target | Percentile of the supplier's `delay_days` (nearest rank) at your target % |
| New safety cover | Delay at target rounded up + extra buffer, unless you typed a value |
| New margin | New safety cover − delay days |
| Extra cover days | New safety cover − current safety cover |
| Extra cover value | Extra cover days × order value ÷ order cycle |
| Status | Fixed, Still short, OK, or Now short |

## Limits to know

- **The data is one year of history.** Suppliers with few orders give weak percentiles. Treat the output as a starting point, not a final policy.
- **There is no demand or on-hand stock in the data,** so the tool measures lead-time risk, not true stockouts. The cost figure is an estimate that assumes each order covers the order cycle you enter.
- **`expected_delay_days` has no documented meaning,** so it is hidden by default and unused.
- **Past delays do not guarantee future ones.** Re-run the tool as new orders arrive.

## Privacy

Files are processed in your browser and are not uploaded anywhere. Your supplier overrides and column choices are saved in your browser's local storage. The Excel reader (SheetJS) is loaded from a CDN, so the first load needs internet.

## Possible next steps

- Cover by supplier and warehouse, not just supplier
- Add demand and on-hand stock for true stockout and reorder-point calculations
- Export the recommended cover to CSV
