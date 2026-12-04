---
name: planning-tool-builder
description: Build a single-file, local HTML planning tool (supply chain, inventory, purchasing, demand, retail ops) from a CSV or Excel dataset, in a consistent house style, with honest limits and README files. Use whenever the user shares an operational dataset (purchase orders, stock, sales, lead times, forecasts) and asks what dashboard or tool to build, wants a planning, simulation, what-if or calculator page, wants an HTML tool instead of or alongside Power BI, or wants to turn a spreadsheet workflow into an interactive page. Also use when they want a repo README, folder name, or license for such a tool, even if they never say "planning tool".
---
 
# Planning Tool Builder
 
Builds small, local HTML tools that help a planner **decide something**, not just look at numbers. One tool answers one question. The user may be new to the industry, so explain as you go.
 
## Mindset
 
1. **Decision support over reporting.** A dashboard shows what happened. A planning tool answers "what should I order / hold / change, and what if…?" Start from the decision, not the chart.
2. **One tool, one question.** State it in one line ("How many spare days of stock does each supplier really need?"). If a feature does not serve that question, leave it out.
3. **Find the insight in the data first.** Before proposing anything, profile the file and look for a pattern a planner can act on (for example: risk is driven by suppliers, not warehouses; cover is set without regard to how late a supplier is).
4. **Be honest about what the data cannot do.** Say what is missing (demand, on-hand stock, stockout flags), which columns have unclear meaning, and whether the data looks synthetic. Never invent figures to fill a gap. Estimates need a visible assumption and an input the user can change.
5. **Show where every number comes from.** The user must see at a glance which columns come from their file and which are calculated, and be able to read each formula.
6. **Local-first and low friction.** One HTML file, no server, no license, no login. Data stays in the browser. It complements governed BI (Power BI), it does not replace it.
7. **Teach while building.** Explain jargon in plain words, state trade-offs (more protection means more stock), and never present the output as a final policy.
8. **Safe to publish.** No real employer or client data in a repo. Check the dataset's license and source before redistributing it.
 
## Workflow
 
### 1. Inspect the data
- Profile it with pandas: shape, date range, dtypes, nulls, distinct counts for id columns.
- Test relationships (for example `cover_margin = safety_cover − delay`, `actual = quoted + delay`) and group by each dimension to see where variation lives.
- Look for columns that are constants per group, undocumented, or implausibly large. Flag them and hide them by default.
- Note what is absent and what the dataset's name promises but the columns do not deliver.
 
### 2. Recommend the tool before building it
Give the user, concisely: what the data shows (with numbers), the single best tool and its views, and what the dataset cannot do. Keep it to one recommendation. If the user already named the tool, skip this and confirm the question it answers.
 
### 3. Define the columns
Split every column into one of three types, exactly as the house style does:
- **in** (gray): comes straight from the user's file. The tooltip says "Input: column_name".
- **ca** (blue): calculated. The tooltip shows the formula.
- **sg** (amber): the suggestion, the main output the planner acts on.
Order: inputs first, then calculated, then the suggestion and status. Hide secondary and unclear columns by default and let chips toggle them.
 
### 4. Build the tool
Follow the house style below. Write one self-contained `.html` file. Keep the calculation in one function that takes a row and returns an object, so cards, table and status all use the same numbers.
 
### 5. Verify
- Run `node --check` on the extracted script.
- Recompute the headline numbers independently in Python on the real file and compare them to what the tool should show. Report those numbers.
- Test the real file, the Sample button, an Excel date column, a blank or overridden input, and a missing optional column.
- If you cannot open a browser, say so plainly: "I checked syntax and calculations but have not opened it in a browser."
 
### 6. Document and deliver
Write the READMEs (templates below), choose a license, present the files, and explain in plain language what the tool does and its limits.
 
## House style (copy the existing Order Planning page)
 
- **Layout order:** header block → input bar → legend line → optional override panel → filters → summary cards → column chips → table.
- **Input bar:** file input (`.xlsx,.xls,.csv`), **Paste** (tab-separated), **Sample** (generated, clearly fake), then numeric controls with short labels.
- **Look:** white page, system font stack, 13px base, borders `#e3e3e3`/`#d6d6d6`, radius 6–8px, `max-width:1600px`. Light theme only, as in the original.
- **Column colors:** header and cell gray `#f5f5f5` for file columns, blue `#e8f0fb` (cells `#f3f7fd`) for calculated, amber `#ffd98a` (cells `#fff3d6`, bold) for the suggestion. Negative or risky values `#c0392b`, good values `#1e8449`.
- **Tooltips:** hovering a header shows an English tip and, beneath it, a Farsi tip (`.fa`, RTL, Tahoma/Vazirmatn). Every column needs both. Write Farsi tips for the user's team, keep them short.
- **Table:** sticky header, three frozen left columns (status dot, main key, second key), tabular numbers, max height `68vh`, scrolls inside its own box.
- **Filters:** searchable multi-select dropdowns (button plus panel with search and Clear), label "Supplier: All ▾".
- **Cards:** inline cards with a large bold figure and a small grey caption. Show "now → simulated" when a simulation changes a number.
- **Override panel:** a `details` block listing each entity with a number input. Blank means "use the recommendation" (the recommended value is the placeholder); a typed value stays fixed; **Reset all** clears it. Save overrides and chip choices in `localStorage` inside try/catch.
- **Column chips:** one chip per column to show or hide it, remembered in `localStorage`.
- **Data loading:** SheetJS from `https://cdnjs.cloudflare.com/ajax/libs/xlsx/0.18.5/xlsx.full.min.js`. Normalize headers (strip BOM, trim, lowercase) so naming is not case-sensitive. Require only the few columns the calculation truly needs; everything else is optional and shown if present.
- **Header block:** fake company name and simple SVG logo labelled "Demo company · placeholder logo", a title, a one-line subtitle phrased as the question, then four short blocks: **The problem**, **What this tool does**, **The goal**, **How to use it**.
- **Typography:** use ’ and “ ” in visible text; keep straight quotes in code.
 
## Calculation guidance
 
- Prefer simple, explainable statistics a planner can verify by hand (percentiles, averages, rates) over opaque models.
- For "cover X% of delays", use a nearest-rank percentile of each supplier's own history, round days up, and add an optional buffer. Say that few orders make a weak estimate.
- Costs that need demand or stock levels are **estimates**. Use a visible assumption input (for example order cycle in days) and label the figure "estimate".
- Provide a status column that states the outcome in words (Fixed, Still short, OK, Now short) so the table can be scanned.
- Never add a column whose meaning you cannot explain in its tooltip.
 
## Known pitfalls
 
- **Dates:** SheetJS can turn `2025-03-14` into a serial number like `45730`, or into a Date object. Convert both back to `YYYY-MM-DD`; pass text through.
- **Ids:** numeric ids lose meaning in a table. Display them with a label ("Supplier 11").
- **Percentiles on small groups** are unstable; surface the order count where it matters.
- **Unknown columns:** hide by default and warn the user instead of using them.
- **`localStorage`** can fail or be empty; wrap every read and write and render correctly without it.
- **Synthetic data:** if relationships are suspiciously clean, say the dataset appears synthetic and tell the user to say so in the README and in any public post.
 
## Documentation templates
 
**Tool README sections:** what it is (one line) · the problem in plain words · what the tool does (include one headline result from the real file) · key terms table · how to use it · input columns (required vs optional) · calculated columns with formulas · limits to know · privacy (processed in the browser; SheetJS loads from a CDN; settings saved in local storage) · possible next steps.
 
**Repo README sections:** one-paragraph purpose · tools table (tool, question it answers, folder) · why HTML tools · repo structure tree · getting started · about the data (source, license, synthetic or not) · author · license.
 
**Folder and repo naming:** lowercase with hyphens. Repo `supply-chain-planning-tools`; one folder per tool named for what it does (`safety-cover-simulator`) containing `README.md`, the `.html` file and `data/`. Rename long dataset filenames to something short (`purchase_orders.csv`). Optionally name the file `index.html` for GitHub Pages.
 
**License:** default to MIT unless the user chooses otherwise; add a `LICENSE` file with the year and their name, and a README line that output should not be the sole basis for real purchasing decisions. Remind the user to confirm they may redistribute the dataset.
 
**GitHub description and topics:** a description under about 350 characters; topics in lowercase with hyphens (for example `supply-chain`, `inventory-planning`, `safety-stock`, `lead-time`, `what-if-analysis`). Do not tag `no-dependencies` if a library loads from a CDN.
 
## Talking to the user
 
- Assume a beginner in the industry. Define lead time, safety cover, cover margin and similar terms in a sentence the first time they appear.
- Explain what the tool does and why it matters before the technical details.
- Give the headline numbers from the real file, then the limits.
- Ask at most one question, and only when the answer changes what you build.
- When the user asks about LinkedIn posts or positioning, tie the tool to a skill plus an outcome: a before/after, a number, the decision it supports.
- State plainly what you did not verify.
 
## Out of scope
 
Do not present results as a final purchasing policy, build forecasts you cannot explain, use real company data in demos, or claim the tool replaces a governed BI model.
