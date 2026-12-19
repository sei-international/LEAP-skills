---
name: leap-resources-trade
description: Understand or change the Resources part of a LEAP model, and its imports and exports, through the LEAP MCP tools. Use when the user asks where a fuel comes from, why a fuel is imported, how much is produced at home versus imported, about fossil reserves, depletion or additions to reserves, a limit on the yearly output of a renewable resource, what happens when a resource runs out, unmet requirements, forced imports or exports of a fuel, import cost or export benefit, energy security, import dependence or self-sufficiency. Covers primary and secondary resource branches, how requirements arrive at Resources from Demand and Transformation, reserves and yearly production limits, the Unmet Requirements rule, resource imports and exports and their costs, how a module's Import Target, Export Target, Shortfall Rule and Surplus Rule relate to trade at Resources, and the results that show production, imports, exports and self-sufficiency.
metadata:
  author: Stockholm Environment Institute
  leap-version: "2027.0 or later"
  mcp-tools: leap_status, get_area, list_fuels, get_branches, get_branch, get_expression, get_values, set_expression, set_expressions, calculate, show_in_leap, read_view, api_get, search_help, read_help_topic
  tested-on: "LEAP 2027.0.0.13, Freedonia, 2026-12-18"
  status: draft for review
---

# Resources, imports and exports in LEAP

Resources is the last step of LEAP's supply calculation. Whatever Demand and the Transformation
modules still need after every module has run arrives here, fuel by fuel, and is met from
indigenous production, from imports, or not at all. The help section "Resources" is the
reference (topics Resource Analysis, Base Year Reserves, Additions to Reserves, Resource Imports,
Resource Exports, Unmet Requirements, Resource Costs); read the topic of a variable before
explaining it. The module side of imports and exports is in leap-transformation.

## How Resources is organized

- The top branch `Resources` always has two categories, **Primary** (resources: coal, crude oil,
  natural gas, hydro, wind, solar, biomass, nuclear) and **Secondary** (fuels made by modules:
  electricity, oil products, charcoal). `get_branches` with `parent` Resources and `depth` 2
  gives the exact names.
- **LEAP makes the fuel branches itself.** There is one for every fuel that Demand or
  Transformation uses or produces, and the list changes as fuels are added or removed elsewhere.
  Do not add, delete, move or copy branches here (see leap-copy-move-branches).
- The **fuel's type** decides how a branch behaves and which variables it has. `api_get`
  `Fuels("Natural Gas").Fueltype` reads it: Coal, Crude Oil, Natural Gas, Other Fossil Resource
  and Nuclear are depletable (reserves); Hydro Power, Wind, Solar, Geothermal, Wave, Biomass,
  Wood and Other Renewable Resource are renewable (a yearly amount); Electricity, Oil Products,
  the hydrogen types and Other Secondary Fuel are secondary. The help counts uranium with the
  fossil resources.
- A secondary fuel is **never produced at its resource branch**: it is made by modules, and
  whatever is still required when it reaches Resources can only be imported or left unmet.

## How requirements arrive

1. Demand creates requirements for final fuels.
2. Each Transformation module, in tree order from the top, meets what it can of the requirements
   for its output fuels and adds requirements for its feedstock and auxiliary fuels. A module's
   own imports (Import Target, or the Shortfall Rule `ImportToMeetShortfall`) and exports
   (Export Target, or the Surplus Rule `SurplusExported`) are settled at the module.
3. What is left after the last module is the requirement at the resource branch of each fuel.
   LEAP meets it in this order: indigenous production up to what is available, then imports or
   unmet requirements according to the branch's Unmet Requirements rule.

So an import seen at Resources has one of three origins: a module imported it on purpose or to
fill a shortfall, no module makes enough of a secondary fuel, or a primary resource could not
cover the requirement.

## The variables at a resource branch

Take the exact names from `get_branch` on the fuel branch, with `scenario` (the list differs
between Current Accounts and scenarios, and between simulated and optimized scenarios). The
names below are LEAP's standard ones.

| Variable | Where | Meaning |
|---|---|---|
| Base Year Reserves | fossil resources, Current Accounts only | Reserves in the base year (proven or ultimately recoverable: the user's choice). Not entered for later years. |
| Additions to Reserves | fossil resources | Reserves added (or removed) in years after the base year. |
| Maximum Production | primary resources | The most that can be produced in a year. Default Unlimited. For a renewable resource this is the yearly energy available. It limits production in a simulated scenario too (tested: Hydro capped at 5 million GJ produced exactly that, and the rest was imported). |
| Minimum Production | primary resources | Least yearly production. Default 0. The help says it is used only in full energy system optimization. |
| Imports | each fuel (hidden when every module is optimized) | Extra imports forced on top of what the calculation needs. Usually left at zero. |
| Exports | each fuel | Extra exports not already given as a module's Export Target. Usually left at zero. |
| Unmet Requirements | each fuel | The rule: `MeetWithImports` (default), `RequirementsUnmet` or `MeetWithUpstreamModules`. |
| Minimum Imports, Maximum Imports | each fuel, full energy system optimization only | Limits on imports. Defaults 0 and Unlimited. |
| Production Cost, Import Cost, Export Benefit, Cost of Unmet Requirements | each fuel, when costing is on | See "Costs" below and leap-costs. |
| Regional Trade Allowed, In Area Import Fraction, In Area Export Fraction | multi-region areas only | Trade between the regions of the area: see leap-multi-region. |

Each variable has its own unit and scale (reserves in one, yearly production in another, costs
per unit of fuel). Read `unit` and `scale` from `get_branch` or `get_values` before writing.

## Reserves, depletion and running out

- **Fossil resources.** Remaining reserves start at Base Year Reserves, grow by Additions to
  Reserves and fall each year by indigenous production. Production in a year is the requirement,
  capped by what remains in the ground (and by Maximum Production). The result `Reserves` shows
  what remains. When reserves reach zero, production stops and the whole requirement falls to
  the Unmet Requirements rule.
- **A fossil resource with no reserves is all imported.** A base-year balance that shows crude
  oil or coal as 100% imports in a producing country usually means Base Year Reserves was never
  entered. Read it with `get_expression` in Current Accounts.
- **Renewable resources.** There is no stock: the requirement is met each year up to Maximum
  Production. Left at Unlimited, hydro, wind and solar are always "produced" in whatever amount
  the power plants ask for, which is the usual and correct setup when plant capacity and
  availability already limit generation.
- **Hydro, nuclear or hydrogen shown as an import.** This is a fuel-type matter, not a data
  error in Resources: a fuel that sits under Secondary, or a module that never produces it,
  cannot be produced at Resources, so it is imported. Check `Fueltype` and which category the
  branch sits in; the user changes a fuel's type in General: Fuels. LEAP's help has an FAQ on
  it (`search_help` "shown as imports").

## The Unmet Requirements rule

`get_expression` at the fuel branch, variable `Unmet Requirements`:

| Value | Effect |
|---|---|
| `MeetWithImports` (default) | Imports from outside the area cover whatever indigenous production does not. Supply always equals demand. |
| `RequirementsUnmet` | The gap stays unmet. It appears in the result `Unmet Requirements` and in the bottom row of the Energy Balance. Use it to study a supply constraint (no import infrastructure, an embargo). |
| `MeetWithUpstreamModules` | LEAP runs the Transformation calculation again so that modules higher in the tree can supply a fuel that a lower module needs (a feedback loop, such as electricity used by a refinery). Slower; for simulated scenarios. |

The value is one of these three words written as the expression. Write it with `set_expression`
in a scenario, never as a number, and say to the user that supply will no longer balance if
`RequirementsUnmet` is chosen.

## How module rules relate to trade at Resources

leap-transformation covers the module's Output Fuels variables. What matters here:

| At the module's output fuel | What reaches Resources |
|---|---|
| Import Target | That amount is imported before the module runs, so the module produces less and asks for less feedstock. It counts as an import of the output fuel. |
| Shortfall Rule `ImportToMeetShortfall` | The module's shortfall is imported at the module. Nothing of it is left for later modules. |
| Shortfall Rule `RequirementsRemainUnmet` | The shortfall passes down the tree. If no later module makes the fuel it reaches the fuel's resource branch, where the Unmet Requirements rule decides: imported after all (the default), or truly unmet. |
| Export Target | Added to the module's requirements, so the module produces for export and asks for more feedstock. |
| Surplus Rule `SurplusExported` | Output above requirements is exported. `SurplusWasted` drops it; `SurplusAvailable` offers it to earlier modules. |

Two consequences worth saying to a user:

- "Requirements remain unmet" at a module does not by itself mean a shortage. With the default
  `MeetWithImports` at Resources the fuel is imported anyway. A real shortage needs both rules
  set to leave it unmet.
- Exports of a secondary fuel belong at the module (Export Target), as the help advises. The
  resource branch's `Exports` variable is for extra exports of a fuel that no module's target
  covers, typically a primary resource such as crude oil or coal: LEAP then produces (or
  imports) that much more.

Trade with the rest of the world is what all of the above describes. **Trade between the regions
of a multi-region area** is separate: the root variable `Regional Trade Allowed` switches it on,
and `In Area Import Fraction` and `In Area Export Fraction` at the resource branches (or `Has
Regional Imports` at a module's output fuel) say how much of a region's imports come from the
other regions. Imports and exports then split into within-area and beyond-area parts. See
leap-multi-region, section 7.

## Costs

`Production Cost` (per unit of indigenous production), `Import Cost` (the help says CIF prices),
`Export Benefit` (FOB prices; a negative cost) and `Cost of Unmet Requirements` (the damage of
not supplying energy; zero means not valued) sit at each resource branch when costing is
switched on. Which of them count, and when the production cost is read as a delivered cost,
depends on the costing boundary: see leap-costs. A Production Cost at a secondary fuel is never
charged (LEAP produces none there); it is a place to keep a price that other expressions refer
to.

## Reading where a fuel came from

Results exist after a calculation (`leap_status` → `resultsUpToDate`; see leap-results). Read
them with `get_values` at `Resources`, at Primary or Secondary, or at one fuel branch; at a
category the answer is the sum over its fuels, and `filter` `Fuel=<name>` picks one. Take the
names from `get_branch`; LEAP's standard ones:

| Result | Shows |
|---|---|
| `Indigenous Production` | Energy produced within the area (primary resources). |
| `Imports`, `Exports` | Imports into and exports from the area, primary and secondary. In multi-region areas also `Imports from Beyond Area` and `Exports to Beyond Area`. |
| `Primary Supply` | Production plus imports minus exports (plus supply from stocks, when stock changes are in use). |
| `Primary Requirements` | What the area needs of each fuel: primary supply plus what stays unmet. |
| `Reserves` | Remaining reserves of the depletable resources. |
| `Unmet Requirements` | What ultimately stays unmet after all modules and all trade. |
| `Self-sufficiency` | Indigenous production as a percent of total requirements (primary supply plus unmet). Read it with no `unit`. |

- **`Imports`, `Exports` and `Unmet Requirements` are each the name of a data variable and of
  a result.** Give `get_values` the argument `kind`: `result` for what LEAP calculated, `data`
  for what the user entered. Without it the tool follows the view LEAP is showing (the result in
  the Results view, the data variable otherwise) and says so in `kindNote`. In LEAP before
  2027.1 there is no `kind`: call `show_in_leap` with `view` Results first, and check `kind` in
  the answer.
- `Self-sufficiency` at `Resources`, `Resources\Primary` or `Resources\Secondary` is the ratio
  for that whole category: its production divided by its requirements (Freedonia: about 55% at
  `Resources` in 2020). Read for several regions together (Regions=All in the Results view),
  it is the regions' production divided by the regions' requirements, and a region group on an
  axis shows the same for its regions. With regions on the chart's legend or axis each region
  shows its own figure, and the table has no Total there: for this result LEAP totals only
  across fuels, since percentages do not add across regions, years or scenarios. In LEAP before 2027.1 a
  category gave the fuels' percentages added together, regions were added too, and `Primary
  Requirements` read 0; there, divide `Indigenous Production` by `Primary Supply` yourself.
- At a **module**, `get_branch` lists the module's own import, export and unmet results (named
  `Imports into Module`, `Exports from Module` and `Unmet Requirements` in LEAP's list of
  results) and `Module Energy Balance`. A module's unmet requirements may still be met lower
  down; only the Resources result is final.
- The demand-side result `Primary Requirements: Allocated to Demands` traces final demand back
  to primary fuels by the average supply mix. The help warns that it ignores imports and
  exports of secondary fuels, so it need not equal `Primary Requirements` at Resources.
- For the whole picture in one year use the Energy Balance (rows Production, Imports, Exports,
  Total Primary Supply, Unmet Requirements): see leap-energy-balance.
- **Import dependence** is what users usually mean by energy security: read `Imports` and
  `Primary Supply` at Resources in the same unit and divide, by fuel or in total, and say which.
  `Self-sufficiency` is LEAP's own ratio; with exports it can exceed 100.

## How to: answer "why is this fuel imported?"

1. `leap_status` (results up to date?), `list_fuels`, and `api_get` `Fuels("<fuel>").Fueltype`.
2. `get_branches` `parent` Resources `depth` 2: is the fuel under Primary or Secondary?
3. `get_values` at the fuel branch: `Indigenous Production`, `Imports`, `Exports`, `Unmet
   Requirements`, the scenario and years asked about, one unit.
4. Secondary fuel: find the module that makes it (`get_branches` `parent` Transformation, then
   each module's Output Fuels). Read the module's requirements and outputs, its import results,
   and Import Target and Shortfall Rule at the output fuel (leap-transformation). No module at
   all means every unit is imported.
5. Primary fossil fuel: `get_expression` Base Year Reserves (Current Accounts), Additions to
   Reserves and Maximum Production (the scenario); `get_values` `Reserves` over the years. The
   year reserves reach zero is the year imports take over.
6. Primary renewable: `get_expression` Maximum Production; a finite value below the requirement
   explains the import.
7. In every case read the branch's `Imports` data variable: a forced import adds to the total.
8. Report the origin with the variable names and values, and what would change it.

## How to: change supply

All of these are data changes: agree them with the user, prefer a new scenario (see
leap-build-scenario), write with `set_expression` or `set_expressions`, then `calculate` and
compare.

- **A resource limit or a new discovery**: Additions to Reserves in the scenario, as a series
  (`Step` or `Interp`, see leap-expressions), in the unit of the reserves. Base Year Reserves is
  a Current Accounts value and changes every scenario.
- **A ceiling on a renewable resource** (sustainable wood supply, hydro potential): Maximum
  Production in the scenario. The help describes this variable as an optimization constraint;
  LEAP's calculation code also applies it as the cap on yearly production in simulated
  scenarios. Check the effect in `Indigenous Production` after calculating.
- **No imports available**: Unmet Requirements `RequirementsUnmet` at the fuel, then read
  `Unmet Requirements` at Resources and the Energy Balance's bottom row.
- **An export scenario**: Export Target at the module's output fuel for a secondary fuel; the
  `Exports` variable at the resource branch for a primary resource.
- **Import or export prices**: Import Cost and Export Benefit at the fuel (leap-costs).
- **Import limits** (Minimum Imports, Maximum Imports) act only under full energy system
  optimization: see leap-optimization.

## Land-based resources

When the area's Scope & Scale settings include "Land Use Change and Land-based Resources", a
resource (wood, other biomass, or a spread-out renewable such as wind or solar) can be broken
down by land type: its supply is then calculated from land areas, land conversions and yields
per unit of land instead of from reserves or a yearly maximum, and its resource branch has
land-type branches below it with their own variables. This skill does not cover it. Read the
help section "Land-based Resource Calculations" (topic "Land-Based Resources") and take
variable names from `get_branch`.

## Checks

- Every primary fuel the model uses sits under Primary, with a fuel type that matches.
- Each depletable resource the country produces has Base Year Reserves; `Reserves` does not hit
  zero in a year the user would not expect.
- Base-year `Indigenous Production`, `Imports` and `Exports` by fuel match the national energy
  balance (leap-energy-balance).
- `Unmet Requirements` at Resources is zero in every year, unless the scenario is meant to show
  a shortage.
- Forced `Imports` and `Exports` at resource branches are zero or deliberate, and exports of
  secondary fuels are not entered both at the module and at the resource branch.
- With costing on, Import Cost and Export Benefit are in the unit and monetary year the area
  uses, and are not left at zero for fuels that are traded in quantity.

## Common mistakes

- Calling a module's unmet requirements a shortage without reading the Resources result.
- Reading large imports of a fossil fuel as a finding when Base Year Reserves is empty.
- Entering reserves or additions in a production unit, or a yearly maximum in a reserves unit.
- Changing Base Year Reserves to model a scenario (it is Current Accounts data): use Additions
  to Reserves.
- Setting `RequirementsUnmet` in Current Accounts or the baseline to "see what happens": every
  scenario inherits it.
- Using the resource `Imports` variable to say how much is imported. It only adds imports; the
  amount imported is a result.
- Treating Minimum Imports or Maximum Imports as active in a simulated scenario.
- Treating Import Target or the resource `Imports` as trade between regions.
- Adding up fuels in mixed units, or a ratio from two results read in different units.

## Example

User (Freedonia): "How dependent is Freedonia on imported energy in 2040, and what if the gas
reserves turn out a third larger?"

1. `leap_status` → results up to date. `get_area` → scenarios, base and end year.
   `get_branches` `parent` Resources `depth` 2 → the Primary and Secondary fuel branches.
2. `get_values` at `Resources`, scenario "Baseline", 2020 to 2040, `unit` `Thousand Tonnes of
   Oil Equivalent`: `Indigenous Production`, `Imports`, `Exports`, `Primary Supply`, `Unmet
   Requirements`; then `Self-sufficiency` with no `unit`. Repeat `Imports` at Primary and at
   Secondary to see which fuels carry the imports (`filter` `Fuel=<name>` for the largest).
3. `get_branch` on the natural gas branch under Primary, `scenario` "Current Accounts" → Base
   Year Reserves with its unit and scale; `get_values` `Reserves` there for Baseline: note the
   year it reaches zero, and `Imports` of gas from that year.
4. Agree the change. A new scenario under Baseline (leap-build-scenario), then `set_expression`
   Additions to Reserves at the gas branch: a `Step` in the first scenario year equal to one
   third of the base-year reserves, in the unit read in step 3.
5. `calculate`; `get_values` `Reserves`, `Indigenous Production` and `Imports` at the gas
   branch for both scenarios; `Imports` and `Primary Supply` at `Resources` for 2040.
6. Report: imports as a share of primary supply in 2040 in each scenario, the year gas runs out
   in each, the fuels that make up the imports, and that the Unmet Requirements rule is
   `MeetWithImports`, so the model assumes imports are always available.
