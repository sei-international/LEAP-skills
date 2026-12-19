---
name: leap-non-energy
description: Model emissions that do not come from burning fuel, in the Non Energy part of a LEAP area, through the LEAP MCP tools - industrial processes and product use, agriculture, waste, and land use and forestry. Use when the user mentions non-energy emissions, the Non Energy branch, a national greenhouse gas inventory, IPPU, AFOLU, LULUCF, cement or other process emissions, enteric fermentation, manure, rice, fertilizer, landfill or wastewater methane, forests and sinks, negative emissions, "economy-wide" or "all sectors" emissions, or an NDC or mitigation assessment that must cover more than energy. Covers switching the Non Energy part on, category and effect branches, the Non Energy Effect Loading and Effect Cost variables, activity data times an emission factor with Key Assumptions or user variables, sinks, a structure that follows the IPCC inventory sectors, adding the branches with AddBranch, scenarios, reading the results beside energy emissions, and checks.
metadata:
  author: Stockholm Environment Institute
  leap-version: "2027.0 or later"
  mcp-tools: leap_status, get_area, get_branches, find_branches, get_branch, get_expression, get_values, set_expression, set_expressions, set_notes, add_scenario, calculate, get_changes, api_describe, api_get, api_set, api_call, show_in_leap, read_view, search_help, read_help_topic
  tested-on: "LEAP 2027.0.0.13, Freedonia, 2026-12-18"
  status: draft for review
---

# Non-energy sector emissions in LEAP

LEAP's energy calculations give emissions as energy use times an emission factor. Everything
else in a greenhouse gas inventory (industrial processes, agriculture, waste, land use and
forestry) goes under the top-level **Non Energy** branch, where each branch holds the total
emission of one pollutant in each year, as an expression. The help topics are "Non Energy Sector
Effect Loading" (`read_help_topic` `Non-Energy/Non-Energy_Sector_Analysis.htm`), "Non-Energy
Sector Properties" and "Non Energy Sector Effect Cost". Emission factors at energy branches, GWP
sets and the environment results are in leap-emissions: read it first; this skill does not repeat
it.

## How the Non Energy part is organized

- **Switching it on.** The Non Energy Effects box on General: Settings: Scope & Scale. `api_get`
  `AreaSetting("IncNonEnergy")` says whether it is on. When it is on, the top-level branch
  appears in the tree (Freedonia calls it `Non Energy`; take the name from `get_branches` at
  depth 1). Switching it off hides the branches and leaves them out of the calculation; no data
  are deleted. If it is off, ask the user to tick the box, or, with their agreement and "add and
  edit anything" access, `api_set` `AreaSetting("IncNonEnergy")` to true.
- **Two kinds of branch**, and only two:

  | Kind | Name for `AddBranch` | BranchType number | What it holds |
  |---|---|---|---|
  | Category | `Non Energy Category` | 26 | Nothing of its own: it groups other branches, and its results are the sum of what is below it |
  | Effect branch | `Non Energy` | 27 | One pollutant (its **effect**) and the total emitted in each year |

  Categories may be nested to any depth. An effect branch sits under the top branch or under a
  category, and nothing goes below it. One source that emits two gases (manure: methane and
  nitrous oxide) is two effect branches under one category.
- **The effect** of a branch is chosen from the area's list of effects (General: Effects; see
  leap-emissions for listing them and for adding one that is missing). `get_branch` on an effect
  branch names its effect.
- **Order of calculation.** The Non Energy part is calculated after the energy system. The help
  topic "Indicators" says that for this reason a Non Energy expression may refer to result
  variables of the same year, and of another scenario, as indicator expressions do (see
  leap-tags-indicators for how a result reference is written). Other data variables cannot.

## The variables

Take exact names from `get_branch` on an effect branch; these are the names in LEAP's own list.

| At | Variable | Meaning |
|---|---|---|
| Effect branch | Non Energy Effect Loading | The **total** amount of the effect in each year, not a factor. Its unit must be of the same kind as the effect's own unit (a mass unit for a gas), and it has a scale; a new branch starts in its effect's unit. `get_branch` shows both. |
| Effect branch | Effect Cost | The total cost in each year of the measures that reduce this loading. Present only when Costs are in scope. A total, with its own currency unit and scale, not a cost per tonne. |
| Effect branch | (a geography variable) | Only for areas with grid-based mapping; leave it alone. |
| Category | none of LEAP's own | A user variable can be made visible at categories to hold activity data (below). |

The unit and scale of the two variables are branch properties, not expressions. `api_call`
`Branches("<full name>").PropertyNames()` lists them with their values (`ActivityUnitID` and
`ActivityScale` for the loading, `NonEnergyCostsUnitID` and `NonEnergyCostsScale` for the cost;
a unit is given by its ID); `api_set` `Branches("<full name>").Property("<name>")` changes
one, and so does `api_set` `Branches("<full name>").Variables("Non Energy Effect
Loading").DataUnitID`. Changing the unit does not convert the number: a loading of 1000 in
Kilogramme becomes 1000 in Metric Tonne. A unit that is not of the effect's kind stops the calculation with "Invalid unit
for non-energy branch".

## Activity data times an emission factor

The help says only that the loading is entered as a total and that "you can use LEAP's
expressions to calculate the total loading as a function of one or more independent variables".
It does not prescribe where the pieces go. The pattern most models follow is

    loading = activity (head of cattle, tonnes of cement, hectares of rice) x emission factor

with the activity and the factor kept where the user can read and change them, not typed into
the loading as one finished number. Three places, in order of preference:

1. **Key Assumptions**, for anything a scenario story is told through or that several branches
   share: production of cement, the cattle herd, waste per person, a factor used by many
   branches. The loading is then `Key\Cement Production * Key\Cement CO2 Factor`.
2. **A user variable** visible at Non Energy categories or effect branches, when the value
   belongs to one branch (the herd of one animal type, the factor of one source). Freedonia does
   this: its user variable `Livestock` (head) sits at the category
   `Non Energy\Agriculture and Other Land Use\Livestock`, and the branches below can refer to
   `Non Energy\Agriculture and Other Land Use\Livestock:Livestock`. See leap-user-variables:
   `BranchType` 26 shows a variable at categories, 27 at effect branches.
3. **Inside the expression**, for a short series or a constant that is used once:
   `Interp(2020, 120, 2030, 150)` or `0.52 * Key\Clinker Production`.

Rules for the expression (writing and checking expressions: leap-expressions):

- Work out the units before writing. The result of the expression is read in the branch's unit
  and scale. Head x kilograms per head gives kilograms: if the branch is in tonnes, divide by
  1000 in the expression, or set the branch's unit to kilograms.
- Enter Current Accounts first. A scenario inherits the Current Accounts expression; a
  historical series belongs there, and only the projection and the measures belong in scenarios.
- Give the branch notes with `set_notes`: the inventory category, the source of the factor (for
  example which IPCC guidelines and tier), the year of the data.
- A loading may refer to an energy result (for example a leak that follows the quantity of gas
  produced). Take the result's name from `get_branch`, and check that the same emission is not
  already counted by a factor in the energy tree.

## Sinks and negative emissions

The help topic "Environmental Results" says the direct GWP result "may also include sinks
(negative emissions)". A removal (forest growth, soil carbon, carbon capture not modeled in the
energy tree) is an effect branch whose loading is negative, for the effect carbon dioxide. Keep
removals in their own branches, apart from the emissions of the same sector (forest land
remaining forest: removals; deforestation: emissions), so that gross emissions, removals and the
net can each be read. A total at a category or at the root is the net. Tested: a loading of
-1000 Metric Tonne of methane is accepted and gives -1,000,000 Kilogramme in `Pollutant
Loadings` and -21,000 tonnes CO2 equivalent in the 100-year GWP result.

## A structure that follows the IPCC inventory

The energy sector of an inventory (fuel combustion, and fugitive emissions where they are
entered as factors) is LEAP's Demand, Transformation and Resources. Under Non Energy, mirror the
other inventory sectors so that results line up with the national inventory tables:

```
Non Energy
  Industrial Processes and Product Use     (cement, lime, steel, chemicals, F-gases)
  Agriculture                              (enteric fermentation, manure, rice, soils, burning)
  Land Use, Land-Use Change and Forestry   (forest land, cropland, grassland, settlements)
  Waste                                    (solid waste disposal, wastewater, incineration)
```

Below each: a category per source, and under it one effect branch per gas. Use the names and
the level of detail of the user's own inventory, not this sketch; an area that already has a
structure (Freedonia has `Agriculture and Other Land Use`) keeps it. Ask before reorganizing
(moving branches: leap-copy-move-branches).

## Building it with the tools

Adding branches is a structural change: `leap_status` must show "add and edit anything" access.
Without it, describe the steps for the user to do in the tree (Add and Properties buttons in
the Analysis view; the dialog asks for a name, category or effect, and the effect). Say what you
will add and get a yes first.

1. `leap_status`, then `api_get` `AreaSetting("IncNonEnergy")`. `get_branches` with `parent`
   the Non Energy branch: what is there already. Do not add a second branch for a source that
   exists.
2. `api_describe` object `Branch`, filter `AddBranch`, and `api_call` `BranchTypeNames()` for
   the type names if in doubt.
3. Categories, top down: `api_call`
   `AddBranch("Non Energy", "Industrial Processes and Product Use", "Non Energy Category")`,
   then `AddBranch("Non Energy\Industrial Processes and Product Use", "Cement", "Non Energy
   Category")`. The parent is the top Non Energy branch or a Non Energy category, nothing else.
4. Effect branches: `api_call` `AddBranch("Non Energy\...\Cement", "CO2 from Calcination",
   "Non Energy", "Effect=Carbon Dioxide")`. `Effect` takes the effect's name as the area lists
   it, which is often longer than the everyday name: in Freedonia methane is `Methane
   (Combustion and Biogenic)`, and `Effect=Methane` is refused with "Invalid effect". Take the
   name from `api_get` `Effects` (`api_call` `Effects.Exists("...")` to check; with no
   `Effect` the branch is made for carbon dioxide). The type must be given: two types can go
   below a category. The branch starts in its effect's own unit.
5. `get_branch` on the new branch: its effect, the variables, the unit and scale of the loading.
   Change the unit or scale now if needed (properties, above), before entering data.
6. Activity and factor: Key Assumption branches (`AddBranch("Key Assumptions", "Cement
   Production", "Key Assumption", "Unit=Tonne")`; take the top branch's name from
   `get_branches`) or a user variable (leap-user-variables), then their expressions.
7. `set_expression` (or `set_expressions` for many) on `Non Energy Effect Loading`, scenario
   Current Accounts. `get_values` on the variable for the base year: is the number the size the
   inventory gives?
8. Many branches from a table: the user's own Tree: Create Branches from Excel in LEAP is
   quicker. Nothing is saved until the user saves; `get_changes` lists what was done.

## Scenarios for non-energy measures

A measure is a change to the activity, to the factor, or a factor applied to the loading, in a
scenario (creating scenarios, inheritance and comparison: leap-build-scenario).

- Change the piece the measure acts on, where it lives: a feed additive lowers the factor
  (`BaselineValue * Interp(2025, 1, 2040, 0.8)` on the factor); less clinker per tonne of cement
  lowers the activity or its ratio; landfill gas capture lowers the loading; reforestation makes
  a sink branch more negative.
- If the factor is a Key Assumption that other branches share, changing it changes them all.
  Say so, or give the branch its own factor.
- Leave Current Accounts alone in a scenario: the base year must stay the inventory's number.
- The measure's cost goes in **Effect Cost** on the same branch, in the scenario: the total
  spent in each year (read the currency unit and scale with `get_branch`). The help topic says
  these costs are included in LEAP's overall cost-benefit analysis. In results they are the
  cost category `Non Energy Sector` of Social Costs (`get_values` with `filter`
  `Cost Category=Non Energy Sector`). An externality cost entered for an effect is applied to
  non-energy loadings as well. Settings, discounting, the Cost-Benefit view and cost per tonne
  avoided: leap-costs.

## Reading the results

Results need a calculation (`leap_status`, `resultsUpToDate`; `calculate`). The result names
below are the ones leap-emissions gives; confirm them with `get_branch`.

- One gas, in mass: `get_values` `Pollutant Loadings` at an effect branch, a category or the Non
  Energy branch, with `filter` `Effect=<effect name>`, a named `unit`, and single years.
- All greenhouse gases, in CO2 equivalent: `One_Hundred Year GWP Direct At Point of Emissions`
  at the same branches. An effect with no global warming potential adds nothing to it.
- **The whole area**: the same result at the root branch (the area's name). It is energy plus
  non-energy. **By sector**: the root's children (`Demand`, `Transformation`, the Non Energy
  branch) and then the Non Energy categories, each read by its full name. Check that the parts
  add up to the root.
- The "Allocated to Demands" results leave Non Energy out, by design: never use them for an
  economy-wide total.
- Which GWP set and time horizon apply, CO2 versus carbon equivalent, and charts with
  `show_in_leap` and `read_view`: leap-emissions and leap-results.
- For an NDC indicator (net emissions against a base year, emissions per person), an indicator
  branch that reads the root's GWP result: leap-tags-indicators.

## Land use and LEAP's land-based resources

LEAP has a second, separate feature that sounds similar: **Land-Use Change & Land-Based
Resources** on the Scope & Scale screen (`api_get` `AreaSetting("LandUseModeling")`), described
in the help section "Land-Based Resource Calculations" (topics "Land-Based Resources",
"Land-Based Resource Calculations", "Setting Up a Land-based Resource Assessment", "Land
Types"). It accounts for land area by region and land type, conversions from one land type to
another, and the wood or other resource each hectare yields, so that wood demand (households,
charcoal kilns, non-energy uses of wood) can be compared with supply from woodlots, land
clearance, sustainable growth, imports and, last, cutting into the wood stock. It needs
Transformation & Resources in scope.

It is a **wood and biomass supply** tool. The help calls it "a foundation for future updates"
toward land-use change and forestry mitigation assessment: it reports wood supplies, stocks and
unmet requirements, not land-use emissions. Emissions and removals from land use are entered
under Non Energy as loadings. Do not promise the user that land conversions produce an emissions
result; if they want the two tied together, say that the tie must be written as an expression
and checked, and read the help topics first.

## Checks

- The Non Energy box is on, and Energy Effects too if energy emissions are wanted in the same
  total.
- Every effect branch: the right effect, a unit of the effect's kind, a Current Accounts
  expression, notes naming the source.
- Base year, sector by sector: `get_values` against the national inventory, same gas, same unit.
  A factor of 1000 or a million off is a unit or scale slip.
- In CO2 equivalent the comparison also depends on the GWP set: an inventory reported with one
  IPCC report's values will not match LEAP using another (leap-emissions).
- Sinks are negative, and the root total is lower with them than without.
- After adding a sector, the root's total rose by that sector's amount and no more.

## Common mistakes

- **A factor where a total belongs.** The loading is tonnes a year, not tonnes per head.
- **CO2 equivalent on a methane or nitrous oxide branch.** The loading is the mass of the gas
  itself; LEAP applies the global warming potential, so CO2e there counts it twice. If the user
  only has CO2e figures, divide by the potential the source used, or (second best, and say so)
  enter them on a carbon dioxide branch named for what it holds.
- **Double counting with the energy tree.** Fuel burned in a cement kiln, a steel works or on a
  farm is in Demand, with its factors. Non Energy takes only the process part (calcination, the
  chemistry, the animals, the soils). The same goes for waste burned for energy, and for
  fugitive emissions already entered as factors in Transformation or Resources.
- **Biogenic carbon dioxide.** CO2 from burning wood or other biomass for energy is a separate
  effect in LEAP, left out of the GWP totals by convention (leap-emissions). If the loss of
  carbon from forests is entered under land use, do not also count that wood's CO2 as fossil.
- **Forgetting Current Accounts.** A loading entered only in a scenario leaves the base year at
  zero, and the base year of every other scenario too.
- **Reading a mixed sum.** `Pollutant Loadings` at a category without an `Effect` filter adds
  different gases in mass. Use the filter, or the GWP result.
- **Reading the Demand branch as "total emissions".** The total is the root.
- **A unit of the wrong kind** on the loading (an energy or activity unit): the calculation
  stops at that branch (leap-troubleshooting). Fix the property.
- **Putting a measure's cost per tonne in Effect Cost.** It takes the total cost of the year.

## Worked example (Freedonia)

User: "Add CO2 from cement making: 2 million tonnes of cement in 2020, growing 3% a year, at
0.5 tonnes of CO2 per tonne. Then a scenario where clinker substitution cuts it 20% by 2040."
(The figures are the user's; never supply an emission factor from memory without saying where
it comes from.)

1. `leap_status`: ready, Freedonia open, "add and edit anything" access. `get_area`: base year,
   scenarios (take the baseline's name from here). `api_get` `AreaSetting("IncNonEnergy")`:
   true.
2. `get_branches` `parent` `Non Energy`: Freedonia has `Agriculture and Other Land Use`, with a
   `Livestock` category and manure branches below it; no industrial processes. `find_branches`
   "Cement": the cement industry's fuel use under Demand, if any, stays where it is. Tell the
   user what you will add and get a yes.
3. `api_call` `AddBranch("Non Energy", "Industrial Processes", "Non Energy Category")`, then
   `AddBranch("Non Energy\Industrial Processes", "Cement", "Non Energy Category")`, then
   `AddBranch("Non Energy\Industrial Processes\Cement", "CO2 from Calcination", "Non Energy",
   "Effect=Carbon Dioxide")` (the effect's name as `Effects.Exists` confirms it).
4. `get_branch` on the new effect branch, scenario Current Accounts: variable `Non Energy
   Effect Loading`, its unit and scale (say tonnes, no scale; if it is kilograms, the
   expression below needs `* 1000`, or change the unit property).
5. Two Key Assumptions (names of the top branch and of its categories from `get_branches`):
   `Cement Production` with `Unit=Tonne`, Current Accounts `2 Million`, baseline scenario
   `Growth(3%)`; `Cement CO2 Factor` with `Unit=Tonne CO2 per tonne`, Current Accounts `0.5`.
6. `set_expression` on the loading, Current Accounts:
   `Key\Cement Production * Key\Cement CO2 Factor`. `get_values` for the base year: 1 million
   tonnes. `set_notes` on the branch: source of the production figure and of the factor.
7. `add_scenario` under the baseline (leap-build-scenario), and in it `set_expression` on
   `Key\Cement CO2 Factor`: `BaselineValue * Interp(2025, 1, 2040, 0.8)` (write the reference
   to the baseline's value as leap-expressions describes, and read the values back).
8. `calculate`. `get_values` `One_Hundred Year GWP Direct At Point of Emissions`, unit Million
   Metric Tonnes, both scenarios, 2020, 2030 and 2040, at the new Cement category, at `Non
   Energy` and at the root. Cement: 1.0 in 2020 in both; in 2040 the scenario is 20% below the
   baseline; the root moved by the same amount.
9. Report: what was added and where, the base-year number against the user's figure, the saving
   in 2040, that the kiln's fuel emissions are counted under Demand and not here, and that the
   area is not saved until the user saves.

## Rules

- Never add a sector's emissions to a model without agreement, and never with a factor whose
  source you cannot name.
- Keep activity and factor readable; no finished totals typed in without a note of where they
  came from.
- Give every non-energy number with its gas, its unit and, for CO2 equivalent, the GWP set.
- Respect the user's access setting: if structure cannot be added, describe the steps instead.
