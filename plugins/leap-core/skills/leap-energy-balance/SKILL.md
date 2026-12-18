---
name: leap-energy-balance
description: Read, check and use LEAP's Energy Balance through the LEAP MCP tools. Use when the user asks for the energy balance of a year or scenario, total primary energy supply (TPES), total final consumption, transformation losses, what a row or a negative number in the balance means, why the balance does not match the national energy balance or IEA statistics, to compare the base year with published statistics row by row, why a cell is wrong and which branch makes it, about the Unmet Requirements row, stock changes or statistical differences, fuel groups as balance columns, or a Sankey diagram of energy flows. Covers the layout and sign convention of the balance, its options, putting it on screen with show_in_leap and reading it with read_view, the result variables that match each row for get_values, a row-by-row check against statistics, tracing a wrong cell to the branch and variable behind it, and when to use stock changes and statistical differences.
metadata:
  author: Stockholm Environment Institute
  leap-version: "2027.0 or later"
  mcp-tools: leap_status, get_area, list_fuels, get_branches, get_branch, get_expression, get_values, show_in_leap, read_view, view_image, export_view, api_get, api_set, search_help, read_help_topic
  tested-on: "LEAP 2027.0.0.13, Freedonia, 2026-12-18"
  status: draft for review
---

# The Energy Balance in LEAP

The Energy Balance view sums up a calculated scenario in one year as a standard energy balance
table, in the form the IEA, Eurostat and national energy ministries publish: supply at the top,
conversion in the middle, final demand at the bottom, one column per fuel or fuel group. It is
the best single check that a model's base year reproduces the country's statistics, and the
quickest way to see a whole system in a future year. Help: section "Views", topics Energy
Balance View, Energy Balance Tables, Energy Balance Charts and Sankey Diagrams. It shows
results, so everything in leap-results about valid results applies.

## Layout and signs

Rows, from the top (the names are those LEAP writes in the first column):

| Section | Rows | Sign and meaning |
|---|---|---|
| Supply | `Production`, `Imports`, `Exports`, `From Stocks`, then `Total Primary Supply` | Production and imports positive. **Exports negative.** From Stocks is positive for a draw from stocks, negative for a build-up; it has numbers only when stock changes are switched on. |
| Transformation | one row per module, then `Total Transformation` | **Inputs to a module negative, outputs positive.** In the Total column a module's row is therefore its net loss (a negative number). Modules are listed in the reverse of their order in the tree. |
| Statistical Differences | one row, only when switched on | Added to demand: positive raises the demand to be supplied. |
| Demand | one row per top-level Demand branch (sector), then `Total Final Energy Demand` | Positive. |
| Unmet Requirements | one row, always last | **Positive: demand that supply did not meet. Negative: supply nobody used (a surplus).** Zero in a model that balances. |

For each column the accounting is: Total Primary Supply plus Total Transformation equals Total
Final Energy Demand plus Statistical Differences, less Unmet Requirements. So the Unmet
Requirements row is the remainder that shows whether the column balances.

Things that differ from a published balance:

- A published balance has no Unmet Requirements row; LEAP needs one because scenarios can have
  shortages or surpluses.
- **The sector rows are the top-level branches of the Demand tree.** There is no separate
  setting that assigns a demand branch to a balance sector: a branch counts under the top-level
  branch it sits below. If the statistics have "Commercial and Public Services" and the tree
  has "Services" and "Government", compare the sum. Non-energy use, own use and international
  bunkers appear only if the model has branches for them.
- In a multi-region area imports and exports each split in two rows: `Imports from Within
  Area` and `Imports from Beyond Area`, `Exports Within Area` and `Exports Beyond Area` (see
  leap-multi-region).
- When the area calculates useful energy for all demands, a toolbar option (Show Useful Energy)
  replaces the demand section with two: demand losses, and useful energy demand.

## Options of the view

| Option | Choices | How an assistant sets it |
|---|---|---|
| Scenario, year, region | any calculated scenario and region, any result year | `show_in_leap` `scenario`, `year`, `region` |
| Unit | any energy unit; LEAP chooses the scale (thousand, million) | `show_in_leap` `unit`, without a scale word |
| Columns | fuel groups (the default), detailed fuels, years, scenarios, regions, region groups | `api_set` `EnergyBalanceColumns`: 1 fuels, 2 years, 3 regions, 4 scenarios, 20 region groups, 30 fuel groups |
| Demand Detail | none (total only), sectors, sectors and subsectors, third level, fourth level | the user, in LEAP |
| Transformation Detail | None, Modules, Processes | the user, in LEAP |
| Table, Chart or Sankey | tabs of the view | `show_in_leap` `view` Energy Balance or Sankey; table versus chart is the user's tab |
| Decimals, zero values, primary resources first | toolbar | the user, in LEAP |

- **Fuel groups** are the area's own (General: Fuel Groups): each fuel belongs to one group in
  each of up to four sets, for example all oil products in one column. A cell of a group column
  is the sum over its fuels, so a switch from gasoline to diesel does not show. Use detailed
  fuels (`EnergyBalanceColumns` 1) for a fuel-by-fuel check.
- **Years, scenarios or regions as columns** show each row summed over all fuels, one column per
  year, scenario or region, unless one fuel or fuel group is selected in LEAP. With years or
  scenarios as columns there is no Total column. In an area with one region, 3 and 20 fall back
  to fuel groups.
- **The chart** shows every year at once as stacked bars: above zero where energy comes from
  (indigenous production, imports, secondary production), below zero where it goes (final
  demand, exports, secondary requirements). A large chart for all fuels and small ones per fuel
  group, fuel or region.
- With Demand Detail at none, the source shows only `Total Primary Supply` in the supply
  section and only the total in the demand section. If `read_view` returns no Production,
  Imports or sector rows, ask the user to set Demand Detail to sectors.
- The Demand Detail and Transformation Detail choices are stored as area settings (the API
  names `BalanceLevelDetail` and `SankeyTransformationDetail`). `api_get`
  `AreaSetting("BalanceLevelDetail")` reads the present level (1 is sectors); writing an area setting needs "add and edit anything" access
  and changes the area, so leave these two to the user.

## How to: put the balance on screen and read it

1. `leap_status`: results up to date? If not, do not call `show_in_leap` yet: it would start a
   calculation by itself. Ask the user, then `calculate` (leap-results, Step 0).
2. `get_area`: scenarios with `hasResults`, the base year, regions. Current Accounts has no
   balance of its own: for the base year, show the base year of a calculated scenario.
3. `show_in_leap` with `view` "Energy Balance", `scenario`, `year`, `unit` (for example "Tonne
   of Oil Equivalent"), and `region` in a multi-region area. These four are the parameters the
   view uses; `branch`, `variable`, `x_axis`, `legend`, `select` and `chart_options` belong to
   other views. The answer gives back `view`, `scenario`, `region`, `year` and `unit`, the unit
   with the scale LEAP chose ("Thousand Tonne of Oil Equivalent"): use that wording for every
   number you quote.
4. For another set of columns: `api_set` `path` `EnergyBalanceColumns`, `value` 1 (or 30, 2, 4,
   3, 20). It works at every level of access, since it changes only what is shown. In the Sankey
   view only 1 and 30 are accepted.
5. `read_view` (raise `max_rows` for detailed fuels with many rows). The answer's `table` is
   comma-separated text as LEAP exports it: a few heading lines that say what is shown, then the
   header row of column names, then one line per row. It reads the table of the Energy Balance
   view even when the chart tab is in front, and the same table behind a Sankey diagram.
6. Check before quoting: the heading matches the scenario, year, region and unit you asked for;
   the columns are the ones you expect; the last row is Unmet Requirements.
7. Tell the user what is now on screen in LEAP. `view_image` is for your own look at the screen;
   `export_view` with `format` "csv" or "excel" writes the table to a file and returns its path.

## Single cells with get_values

When the user wants a few numbers, or a row over many years, read the matching result instead of
changing the screen. Take exact names from `get_branch` at the branch; `filter` `Fuel=<name>`
picks the column, and reading at a category sums its fuels.

| Balance row | Result variable | Read at |
|---|---|---|
| Production | `Indigenous Production` | `Resources`, or the fuel's resource branch |
| Imports, Exports | `Imports`, `Exports` | `Resources` or the fuel's resource branch |
| Total Primary Supply | `Primary Supply` | `Resources` |
| From Stocks | `Stock Changes` | the `Stock Changes` branch |
| A module's row | `Inputs` (negative in the balance) and `Outputs by Output Fuel` (positive); `Module Energy Balance` for the module's own account | the module |
| Statistical Differences | `Statistical Differences` | the `Statistical Differences` branch |
| A sector's row | `Final Energy Demand` | the sector branch; `Demand` for the total |
| Unmet Requirements | `Unmet Requirements` | `Resources` |

Signs: `get_values` returns exports and module inputs as positive amounts; the balance turns
them negative. A balance cell for a fuel group has no single `get_values` call: add the fuels of
the group, or read the table.

## How to: check the base year against a national energy balance

Calibration itself (what to change so that a bottom-up tree reproduces the statistics) is in
leap-demand-structures, sections 3 and "Calibration", and leap-data-from-spreadsheet, Step 6.
This is the check that comes before and after it.

1. Get the statistics from the user: the published balance for the model's base year, its unit,
   and whether it is by product or by product group. Do not use figures from memory.
2. Show LEAP's balance for the base year of the baseline scenario, in the unit of the source,
   with detailed fuels or fuel groups to match the source (steps above). `list_fuels` gives the
   area's fuel names; write down which source products map to which LEAP fuels or groups.
3. Compare in this order, because each level explains the next:
   1. **Final demand by sector and fuel.** Everything above is driven by it.
   2. **Transformation rows**: each module's outputs, then its inputs (so its efficiency or
      losses).
   3. **Production, imports, exports** by fuel.
   4. **Total Primary Supply** by fuel and in total.
   5. **Unmet Requirements**: should be zero everywhere.
4. Give the user a table: row, fuel, source, LEAP, difference, percent. List the cells that
   differ by more than a few percent, largest first, with the likely cause (next section).
5. Change nothing yet. Agree the fixes, make them in Current Accounts (leap-expressions,
   leap-data-from-spreadsheet), calculate, and read the balance again.

Differences that are not errors: a different accounting convention for the primary energy of
hydro, nuclear, wind and solar (a published balance may count them at an assumed efficiency;
LEAP counts what the model's processes take in); bunkers and non-energy use the model leaves
out; sectors grouped differently; rounding in the source.

## Tracing a wrong cell to its branch and variable

| The wrong cell | Look at | With |
|---|---|---|
| A sector's demand for a fuel | The technologies under that sector that use the fuel: activity levels and shares down the tree, intensity (or stocks, mileage, fuel economy) at the technology, their units and scales | `get_values` `Final Energy Demand` at the sector with `filter` `Fuel=`, then one level down at a time until the wrong branch shows; `get_branch` there with `scenario` (leap-demand-modeling) |
| A fuel appears under a sector that should not use it | A technology with the wrong fuel | `get_branch` on the technologies: the `fuel` field |
| A module's output | Requirements on the module, then dispatch: Historical Production in the base year, Import Target and Shortfall Rule at the output fuel, Output Shares | `get_values` `Requirements` and `Outputs by Output Fuel` at the module (leap-transformation) |
| A module's input, or its loss | Process Efficiency (or Heat Rate, or Losses), feedstock fuel shares, auxiliary fuel use | `get_values` `Inputs` with `filter` `Fuel=`; `get_expression` at the processes |
| Losses in the wrong place or twice | Module order in the tree; transmission and distribution losses also entered as demand | `get_branches` `parent` Transformation `depth` 1 |
| Production of a fossil fuel zero, all imported | Base Year Reserves empty at the resource branch | `get_expression` in Current Accounts (leap-resources-trade) |
| Hydro, nuclear or another primary fuel shown as an import | The fuel's type, or its place under Secondary | `api_get` `Fuels("<name>").Fueltype` (leap-resources-trade) |
| Imports of a secondary fuel too high | The module makes too little: capacity, availability, historical production; or no module makes the fuel | the module's results, as above |
| Exports missing | Export Target at the module's output fuel, or `Exports` at the resource branch | `get_expression` |
| Unmet Requirements positive | A fuel left unmet on purpose or by mistake: the Unmet Requirements rule at its resource branch, and the Shortfall Rule above it | `get_values` `Unmet Requirements` at `Resources` by fuel (leap-resources-trade) |
| Unmet Requirements negative | Surplus output: a module run at full capacity or making by-products, with Surplus Rule `SurplusWasted` | the module's `Module Energy Balance` |
| Every number off by a constant factor | The unit or scale of the view, or of the source | the `unit` in the `show_in_leap` answer and the table's heading |

After a calculation the Diagnostics page of the Results view lists fuels that demand uses and
nothing produces, outputs nobody requires, and modules in the wrong order (help topic
"Diagnostics"). Tell the user to look there; it often names the branch outright.

## Stock changes and statistical differences

Two top-level branches, `Stock Changes` and `Statistical Differences`, each with one branch per
fuel, exist only when the user has ticked "Statistical Differences and Stock Changes" on the
Scope & Scale page of Settings (`get_branches` with `depth` 1 shows whether they are there).

| Branch | Data variable | Sign | Effect |
|---|---|---|---|
| Stock Changes\fuel | `Stock Change` | Positive is supply from stocks (stocks fall); negative is an increase in stocks | Added to the fuel's primary supply; the From Stocks row |
| Statistical Differences\fuel | `Statistical Differences` | Positive raises the demand to be supplied; negative lowers it | Added to final demand; its own row between Transformation and Demand |

Rules for using them:

- Use them **only to make the historical years match the published balance exactly**, with the
  numbers the published balance itself gives in its stock change and statistical difference
  rows, converted to the branch's unit. Published balances differ in sign convention: check the
  source's definition before copying a sign.
- Enter them in Current Accounts for the historical years, and make them **zero in scenarios**:
  the help says both are normally assumed to be zero in forward-looking years. A value that
  carries into the projection is a permanent phantom supply or demand. Check with `get_values`
  `Stock Changes` and `Statistical Differences` over the scenario years.
- **Never use a statistical difference to hide a modeling error.** First trace the gap (previous
  section). What remains after the model is right, and matches the source's own statistical
  difference, is what belongs here.
- Switching the setting on or off is the user's decision in Settings; it adds or removes
  branches from the tree.

## Sankey diagram

The Sankey diagram is the same balance drawn as flows, from resources through each module to
demand, for one scenario and year: `show_in_leap` with `view` "Sankey", `scenario`, `year`,
`unit`. `read_view` returns the balance table behind it, and `export_view` with `format` "svg"
or "png" writes the drawing. Unmet requirements and surplus appear as two extra bars. See
leap-reporting for using it in a report.

## Checks

- Results are up to date, and the heading of the table names the scenario, year, region and
  unit you report.
- Unmet Requirements is zero in every column of the base year, and in scenario years unless a
  shortage is intended.
- Each module's Total is negative (a loss) and of a believable size: a power sector losing
  about two thirds of its thermal input, transmission and distribution a few percent to
  20 percent.
- Total Primary Supply is at least Total Final Energy Demand.
- Stock changes and statistical differences are zero from the first scenario year on.
- The base-year table has been compared with the user's statistics, not with remembered ones.

## Common mistakes

- Opening the view while results are out of date, and so starting a calculation unasked.
- Asking for the balance of Current Accounts instead of the base year of a scenario.
- Quoting a number without the scale LEAP chose, or comparing ktoe with TJ.
- Reading a fuel-group column as one fuel, or the Total column as primary energy.
- Reading a negative transformation or export cell as an error.
- Reading a table whose columns are years or scenarios as if it were for one fuel.
- Looking for a "balance category" setting to move a branch to another sector row: the row is
  the top-level Demand branch. Regrouping means moving branches (leap-copy-move-branches), which
  is a large change to agree with the user.
- Closing a base-year gap with a statistical difference before finding its cause.
- Leaving stock changes or statistical differences non-zero in scenarios.
- Changing the user's screen to read one cell that `get_values` would give.

## Example

User (Freedonia): "Does our base year match the national energy balance? Here is the published
table in thousand tonnes of oil equivalent."

1. `leap_status` → results up to date. `get_area` → base year, scenario "Baseline" has results.
   `list_fuels` → the area's fuels; map the published products to them with the user.
2. `show_in_leap` `view` "Energy Balance", `scenario` "Baseline", `year` the base year, `unit`
   "Tonne of Oil Equivalent" → the answer's `unit` says which scale LEAP chose.
3. `api_set` `EnergyBalanceColumns` 1 if the published table is by product, 30 if by group.
   `read_view` → rows Production to Unmet Requirements. If only totals come back, ask the user
   to set Demand Detail to sectors and read again.
4. Compare final demand by sector and fuel, then the rows of Electricity Generation and the
   other modules, then Production, Imports and Exports, then Total Primary Supply. Table of
   source, LEAP, difference and percent; Unmet Requirements all zero.
5. Suppose household electricity is 8 percent high and nothing else stands out: `get_values`
   `Final Energy Demand` at `Demand\Households` with `filter` `Fuel=Electricity`, base year, then
   at each branch below it, to find the end use that carries the excess; `get_branch` there
   with `scenario` "Current Accounts" for its activity, saturation and intensity.
6. Report the comparison and the branch found, propose the correction (leap-demand-structures on
   calibration), and say that statistical differences are not the remedy for it. After the
   user agrees and the data are changed: `calculate`, step 2 and 3 again, and confirm the cell.
