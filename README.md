# 1031 DST Portfolio Calculator

An interactive, single-file calculator that shows how a 1031 exchange into one or more Delaware Statutory Trusts (DSTs) can play out. Mix property categories, set loan-to-value, yield and appreciation, and see income, after-tax cash flow, appreciation, debt paydown and boot side by side. Part of [Post Millennium Renaissance](https://www.postmillenniumrenaissance.com/).

It is an educational illustration of how DST return mechanics work. It is not investment, tax or legal advice, and it does not describe any specific offering.

## What this tool does

- Splits a pool of exchange proceeds across any number of DSTs, each in a property category (multifamily, industrial, office, self-storage, senior living, student housing, medical office, retail, zero coupon).
- Projects each DST's distributions, appreciation and (for zero coupon) loan paydown over an assumed holding period, then blends them into a portfolio.
- Flags boot: unallocated cash and debt-relief boot when replacement debt falls short of the debt on the property sold, with an estimated tax.
- Estimates the tax an outright sale would have triggered, so the deferral is visible.
- Optionally simulates holding-period uncertainty with a Monte Carlo run.
- Stores every input in the page link, so a scenario can be shared exactly.

## Opening / hosting it

Double-click `index.html`. There is no build step and no install. The only external resource is the PMR background texture, a mask image loaded from postmillenniumrenaissance.com; opened as a local file it doesn't load, and the tool works the same without it. On the PMR site it runs inside an iframe.

## Views

A tab bar at the top switches between three views. The first two are built for filming: one idea per screen, large type, and layouts that hold up in both a 16x9 and a 9x16 frame. Left and right arrow keys (or a presentation clicker) step through either one.

**1031 paths.** Three illustrated structures, one at a time or all three together:
1. *Traditional 1031*: a rental house exchanged into another rental house. Landlord before, landlord after.
2. *1031 into a DST*: the house exchanged into a fractional share of a sponsor-managed brick apartment building (the investor's share is highlighted). Passive investor after, often for 5 to 10 years.
3. *DST, then a 721 into an UPREIT*: the DST, often about two years later, contributed to a REIT's operating partnership. The investor ends up holding operating partnership (OP) units, not REIT shares; converting them to shares or cash later is taxable, and further 1031 exchanges are generally no longer available.

Each path shows who manages, how much control the investor keeps, what comes next, and one caveat that keeps the simple picture accurate.

**Walkthrough.** Five steps, each with one headline number and the math behind "Show the work": the sale, the tax if sold outright (depreciation recapture first, then capital gain), the exchange instead (with the replacement value and debt needed to defer it all), illustrative income at the same assumed rate on both sides, and a side-by-side bar comparison. Three one-click hypothetical scenarios fill every input so nothing is typed on camera; "Edit the numbers" opens the fields. The walkthrough has its own inputs (it needs the sale price and mortgage, which the calculator does not ask for) but shares the calculator's recapture-then-capital-gains tax function.

**Full calculator.** Everything below.

Links made before the views existed carry calculator settings and no `v=` key, so they still open on the calculator. A link with no settings opens on 1031 paths.

## Interface

**Exchange proceeds**
- *Total 1031 proceeds*: the amount being placed into DSTs.
- *Debt on relinquished property*: drives the debt-relief boot check.

**Tax assumptions** (collapsible)
- *Cap. gains rate*: federal rate applied to any boot and to the "if you'd sold instead" comparison.
- *State tax* (default 0%, steps of 0.25%): a flat rate added on top of every federal rate (capital gains, recapture, distributions).
- *3.8% net investment income tax* (default off): when checked, adds 3.8 points on top of every federal rate.
- A line under the inputs shows the combined rates actually used.
- *Advanced: depreciation recapture*: splits boot into recapture (taxed first, at the recapture rate) and capital gain.

**Each DST card**
- *Allocated amount*: dollars committed to this DST.
- *Cash-on-cash (sets all years)*: one number that fills the whole yield schedule. Locked at 0% for zero coupon DSTs.
- *Loan-to-value (LTV)*: debt as a share of the property's value, the way offering documents quote it. Most categories allow 0–70%; zero coupon allows 60–90%.
- *Loan interest rate* and *Amortization term* (zero coupon only): the amortizing loan the rent pays down.
- *Year-by-year yield & tax shelter*: a collapsible ten-row table. For each year 1–10, set the yield (% of net equity) and the share of that year's distribution that is tax-sheltered (%). Rows beyond the holding period are dimmed but still used by the Monte Carlo. A fourth column shows each year's **taxable-equivalent yield**, with the after-tax yield beneath it. It is editable: type a target and that year's tax-sheltered % is solved to match (one decimal place). The reachable range runs from the yield itself (0% sheltered) to the 100%-sheltered figure, and typed values are clamped to it. With a 0% yield or a 0% tax rate the field is shown but can't be edited. After-tax = yield × (1 − unsheltered share × tax rate on distributions, plus state tax and NIIT). Taxable-equivalent = after-tax ÷ (1 − tax rate), the yield a fully taxed investment would need to leave the same cash. For example, a 5% yield with 50% sheltered at a 37% rate gives 4.07% after tax and 6.47% taxable-equivalent. Both ignore the later tax at sale caused by the basis reduction.
- *Appreciation rate*: annual, compounded on the full property value.
- *Assumed holding period*: 4–10 years, shown against an illustrative bell curve.

**Projected results**
- *Ordinary income rate* (now in Tax assumptions): applied to the part of each year's distribution that is not sheltered. It feeds the after-tax cash flow figure and the taxable-equivalent / after-tax yield column in each card's schedule.

**721 UPREIT** (optional, off by default)
- *Model a 721 exchange into an UPREIT*: in the chosen year of the DST hold (*721 in year*, default 2), the DST portfolio is contributed to a REIT operating partnership for OP units, tax deferred. The units start at the portfolio's equity value then (property value less debt).
- *REIT distribution yield*, *Unit value growth* (illustrative, 4.5% and 3%), and *Return of capital share* (default 0%): the share of each distribution that is return of capital.
- A 10-year projection: tiles, a stacked bar per year (after-tax income, return of capital, tax) and a year-by-year table.
- Taxable distributions use the *Ordinary income rate* from Tax assumptions, multiplied by 80% when the *20% Section 199A deduction* box is checked (made permanent by the 2025 tax law), plus state tax and the NIIT in full.
- Return of capital is untaxed but lowers basis; once basis hits zero, further return of capital is taxed as capital gain. Starting basis is the cost basis from "If you'd sold instead," less the DST's sheltered income. The embedded gain at year 10, and its tax at the capital gains rate, is what converting the units to REIT shares or cash would trigger.
- Not modeled: depreciation recapture, capital-gain dividends, liability shifts at the 721, and fees at the 721 or inside the REIT.

**Print**
- The printer icon at the top of Projected results prints (or saves as PDF) the results, plus the 721 UPREIT panel when it's on. The printout adds a disclosure box, the date, every assumption and the DST allocations, and keeps the footer disclaimer.

**Fiduciary**
- Off: an upfront fee and a placement fee are taken off the top before capital is invested. On: those two fees are removed. See "What this tool does not do" for the limits of that switch.
- *Gross up* (shown while Fiduciary is on): a load is charged on the offering price, so a no-load purchase at the net-of-load price covers *committed / (1 − load)* of the offering. At the default 5% + 1.5% load, $1,000,000 grosses up to about $1,069,519, or roughly $69,519 of additional principal. That is more than the $65,000 load on $1,000,000 because a load is charged on the larger gross amount. While it is on, the grossed-up amount flows into Projected results as net equity invested (distributions, leverage and appreciation all run on it), and profit and return are still measured against the dollars committed. The fee fields stay editable (in 0.25% steps) and everything updates live. Caveat: with Fiduciary off the tool deducts the load from equity instead, so the gap between the Fiduciary-off view and the grossed-up view counts the load's effect twice.

## Theory

### The return model

Leverage is loan-to-value. A DST with net equity *E* at LTV *L* controls a property worth *V = E / (1 − L)* carrying debt *D = V − E*. At sale the investor receives the sale price minus the remaining loan balance, which splits into:

- **Cash flow income**: the sum over the hold of equity × that year's yield. A part-year (for example the last half of a 6.5-year hold) counts pro rata.
- **Appreciation gain**: *V × ((1 + g)^years − 1)*, so leverage amplifies appreciation in both directions.
- **Debt paydown**: *D − remaining balance*. It is zero for interest-only debt (the usual DST case). For zero coupon DSTs it uses the standard level-payment monthly amortization formula.

Profit and annualized return are measured against the gross amount committed, so fees act as a drag on return.

### Tax

- **Boot**: unallocated proceeds plus any shortfall of replacement debt against relinquished debt, taxed at the capital gains rate (or the recapture-then-capital-gains split), each plus any state tax and NIIT.
- **After-tax cash flow**: total distributions minus (distributions − sheltered portion) × the tax rate on distributions.
- **"If you'd sold instead"**: the same rates applied to proceeds minus cost basis. It stays hidden until a cost basis is entered, so the tool never assumes a $0 basis.

### Model assumptions and their implications

- Non-zero-coupon debt is interest-only and stays flat until sale.
- Zero coupon DSTs pay no distributions. The rent is assumed to exactly cover debt service, so the return is appreciation plus principal paydown.
- The blended annualized return is the CAGR of the portfolio's ending multiple over the dollar-weighted hold. It is not an IRR, so it ignores when each distribution arrives.
- No disposition costs are deducted at sale.

## What each metric means

- **Net equity invested**: allocated dollars minus fees.
- **Cash flow income (year 1)**: year-1 distributions per year and per month.
- **After-tax cash flow**: distributions over the whole hold after tax on the unsheltered part, with the sheltered dollars shown underneath.
- **Appreciation gain**: the investor's share of the property's value growth.
- **Debt paydown**: principal repaid by exit (shown only when a zero coupon DST is in the portfolio).
- **Total profit**: everything returned minus the gross amount committed.
- **Projected sale value**: total cash returned over the hold, including distributions.
- **Blended annualized return**: see the assumptions above.

## Data source and confidence

All default figures are **illustrative placeholders**: cash-on-cash, LTV, appreciation, the zero coupon loan rate (6.0%) and term (20 years). They are plausible in magnitude but are not researched market data, not fitted to any index, and not a forecast. Real offerings vary widely.

- The category LTV defaults were converted one-for-one from an earlier debt-on-equity input (for example, 45% debt-on-equity became 31% LTV) so results didn't jump when the input changed. They read low next to typical offerings.
- The tax-sheltered share defaults to 0% on purpose. The real figure comes from an offering's own tax projections, and a typical-looking default would be the tool inventing a flattering input.
- Statutory defaults: a 20% capital gains rate, a 25% unrecaptured §1250 rate and a 37% top ordinary rate, all federal.

## Validation

The model was checked in a headless browser against hand calculations:

- $1M of equity at 75% LTV, 6% over 20 years, held 6.5 years: a $4M property, $3M of debt and $617.5K of principal repaid.
- A 5%/6% yield schedule over 6.5 years: $330K of distributions, of which $255K is sheltered at 80%/50%.
- Shared links round-trip exactly, and pre-LTV links still load and convert.

That shows the code computes what this README describes. It does not show the model is right about any real DST.

## Known structural quirks

- Links made before the LTV change carry the DST list under `d` with debt-on-equity leverage. They are converted on load (LTV = DE / (1 + DE)). An old zero coupon record lands below today's 60% LTV floor and is clamped up to it. New links use `l`; the `d` key must never be reused.
- Yield and sheltered schedules ride in the `ys` and `sh` keys. A record is left empty when it holds the default.
- View keys: `v` (view), `p` (path), `wp` (walkthrough preset) or `w` + `wn` (edited walkthrough values, in `WALKTHROUGH_FIELDS` order, and NIIT), `ws` (step). Append new walkthrough fields; never reorder them.

## What this tool does not do

- It treats state tax and the 3.8% NIIT as flat add-ons. It does not model local tax, the deductibility of state tax, the NIIT's income thresholds, passive-activity or at-risk limits, or the tax on zero coupon phantom income.
- It does not model the basis reduction from sheltered distributions, which raises the gain taxed at sale.
- It does not deduct disposition costs or sponsor promotes, or compute an IRR.
- It does not model the sponsor-level fees (acquisition, financing, asset management, disposition) or advisory fees that apply even with the Fiduciary switch on.
- It does not include data on any specific sponsor, program or offering.

## Files in this repository

- `index.html`: the whole tool (markup, styles, script and data).
- `README.md`: this file.

## Working with Claude on this file

Start a new chat with the current `index.html` and ask for the change, following the PMR build standard. Two rules apply:

- To add a property category, add one line to `CATEGORY_DEFAULTS` and one `--cat-*` CSS color.
- To add a portfolio-wide input, add one line to `SCALAR_FIELDS`.
- To add a 1031 path, a walkthrough scenario or a view, add one entry to `EXCHANGE_PATHS`, `WALKTHROUGH_PRESETS` or `VIEWS`.

Never change a category `code` or a URL key once shipped, because that breaks every shared link. Any new default figure must be labeled illustrative or cited.

## License and attribution

Built by Post Millennium Renaissance.

© 2026 Post Millennium Renaissance. All rights reserved. Patent documents and third-party images are not covered.

Code, data, studies and images by others stay with their owners, under their own licenses. See [LICENSE](LICENSE).

## Contact and corrections

Corrections are welcome through [postmillenniumrenaissance.com](https://www.postmillenniumrenaissance.com/) or a GitHub issue on this repository.
