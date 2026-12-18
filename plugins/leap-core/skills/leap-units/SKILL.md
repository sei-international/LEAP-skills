---
name: leap-units
description: Units, scaling factors and unit conversion in a LEAP area through the LEAP MCP tools. Use when the user asks what unit a number is in, wants a result in another unit (GWh, ktoe, TJ, PJ, million tonnes, tonnes of CO2), asks how to change the unit or scale of a variable, how to add a unit or a currency, how LEAP converts tonnes or liters to energy, how MW relate to GWh, why a result is off by a factor of 1000, whether a percent is entered as 35 or 0.35, or what the unit in square brackets in an expression means. Covers the classes of units and the Units screen, the unit, scale and "per" unit each variable carries, what get_branch, get_expression and get_values report, how the unit argument of get_values and show_in_leap converts results, setting a variable's unit and scale through the API, what does and does not happen to numbers already entered, default units of the area, ConvUnits and ConvFuelUnits, units in references, and the checks for scale and unit errors.
metadata:
  author: Stockholm Environment Institute
  leap-version: "2027.0 or later"
  mcp-tools: leap_status, get_area, find_branches, get_branch, get_expression, get_values, set_expression, calculate, show_in_leap, read_view, get_changes, api_describe, api_get, api_set, api_call, search_help, read_help_topic
  tested-on: "LEAP 2027.0.0.13, Freedonia, 2026-12-18"
  status: draft for review
---

# Units, scales and unit conversion in LEAP

In LEAP a number means nothing without three things read beside it: its **unit**, its **scaling
factor** (thousand, million, percent) and, for intensities and rates, the unit it is **per**.
LEAP stores these for every variable at every branch and converts for you when results are shown,
so most unit errors are entry errors: the right number put into a cell that carries another unit
or scale. The help topics "Units" (section Supporting Screens), "Analysis View" (Scale and Units)
and "Referencing Data and Constants in Expressions" are the reference.

## How units are organized

- **One list of units per area**, on the Units screen (General: Units), grouped in classes. The
  screen shows mass, volume, energy, power, area, length, currency and "other" units. The API
  names the classes Mass, Energy, Volume, Length, Area, Power, Currency, Transport, Share,
  Saturation, Percent and Other; LEAP also keeps fuel economy units, which convert among
  themselves only.
- **Conversion happens within a class.** Each unit has a factor to the default unit of its
  class. "Other" units (Household, Person, Tonne of Cement and the like) have no factor: they are
  labels for Activity Level data and are never converted.
- **Between mass, volume and energy** LEAP converts only through a fuel: its energy content and
  its density (see leap-fuels). Pure energy forms such as electricity and heat take energy units
  only.
- **Standard units are locked.** The most common units cannot be changed or deleted
  (`Unit.ReadOnly`); units the user adds can.
- **Scaling factors**: none, Percent, Hundred, Thousand, Million, Billion, Trillion, and Lakh
  and Crore. In the API a scale is a power of ten: 0 none, -2 percent, 2 hundred, 3 thousand,
  5 lakh, 6 million, 7 crore, 9 billion, 12 trillion.
- **Unit and scale belong to the variable at the branch, not to the scenario.** They apply to
  Current Accounts and every scenario alike. In most Transformation screens they are chosen once
  for a group of neighbors (all processes of a module share the capacity unit).
- **Entry units and reporting units are independent.** Data may be entered in GJ and results
  read in ktoe; LEAP converts.

## What each variable carries

| Part | Examples | Where it comes from |
|---|---|---|
| Scale | Thousand, Million, Percent, or none | Chosen beside the variable in the Analysis view |
| Unit (numerator) | Household, Gigajoule, Megawatt, Tonne, U.S. Dollar, Share, Saturation | Chosen beside the variable; for key assumptions and indicators a free-text unit |
| Per (denominator) | per Household, per Gigajoule, per Megawatt | For an energy intensity, the activity unit of the branch above; for emission factors, costs, heat rates and auxiliary fuel use, a unit of their own |

Three special activity units: **Share** (percent of the parent; neighbors must sum to 100),
**Saturation** (percent that may sum to more than 100) and **No data** (energy projected
directly). Share and Saturation carry the percent scale. See leap-expressions and
leap-demand-modeling.

Some activity units have no time in them (households), some have (tonne-km per year). The
intensity is then energy per unit per year, or energy per unit: LEAP does not tell these apart.
Activity x intensity must come out as energy in a year.

## Reading units with the tools

| Tool | What it reports |
|---|---|
| `get_area` | `energyUnit` and `currency`: the area's default energy unit and currency. |
| `get_branch` | For each variable a `unit`. Data variable: scale, unit and, after a "/", the per unit, as one text (`Thousand Household`, `Gigajoule/Household`). Result variable: the default unit of its class; `Percent` for a share or ratio result. |
| `get_expression` | `unit`: the same text for that data variable. |
| `get_values`, data variable | Values **as the user sees them in LEAP**, with the scale named in `unit`: 51.2 with unit `Million People` is 51.2 million. A `unit` argument is refused: data come in the unit they were entered in. |
| `get_values`, result variable | Values in the default unit of the result's class unless `unit` is given; the answer's `unit` says which. Share and ratio results come back as percentages, unit `Percent`, and take no `unit`. |
| `read_view` | The table on screen; its heading carries the unit and the scale LEAP chose. |

Rules that follow:

- Read `unit` in every answer and repeat it with every number you give.
- The `unit` argument of `get_values` takes the name or abbreviation of a LEAP unit of the
  **same class** as the result, with an optional scale word in front: `GWh`,
  `Thousand Tonnes of Oil Equivalent`, `Million Metric Tonnes`. The scale words are Thousand,
  Million, Billion, Trillion, Lakh and Crore; `k` or `M` in front of an abbreviation also works
  (`ktoe`, `Mtoe`). Plurals and spelling variants are matched loosely. A unit of another class
  (tonnes for an energy result) or an unknown unit is refused, and the refusal lists the units
  that fit: pick from that list.
- `show_in_leap` `unit` takes the unit **without** a scale word; LEAP picks the scale, and picks
  it again when the years or items change. In the Energy Balance view it must be an energy unit;
  in the Results view a unit of the same class as the one shown. Read the heading from
  `read_view` afterward. `api_set` `ActiveUnit` does the same thing and is allowed at every
  access level, since it changes only the display.
- For emissions the unit names only the mass; whether it is one gas or CO2 equivalent comes from
  the variable and the filter (see leap-emissions and leap-results).
- To read a fuel result in physical units (tonnes, liters), look for a result variable in final
  units at the branch (`get_branch` lists them; Freedonia has `Energy Demand Final Units`), not
  for a mass unit on `Final Energy Demand`.
- In a script, `Variable.Value` gives a data value with its scale multiplied in (5 with scale
  Thousand gives 5000), unlike `get_values` (see leap-api-scripting).

The unit list itself: `api_get` `Units` → index, ID and name; `Units("Tonne of Oil Equivalent")`
→ `UnitClass`, `Abbreviation`, `ConversionFactor` (text: the number of the class's default units
in one of this unit, with both abbreviations), `ReadOnly`; `api_call` `Units.Exists("PJ")`.

## Entering a number in the right unit and scale

1. `get_branch` with the scenario → the variable's `unit` text and the present expression.
2. Convert the user's number to that unit and scale, or keep the user's unit visible in the
   expression: `1250 * ConvUnits(ktoe, GJ)`. `ConvUnits(From, To)` gives the factor between two
   units of one class; `ConvFuelUnits(From, To, Fuel)` goes between mass, volume and energy for
   a named fuel (`ConvFuelUnits(KG, GJ, Charcoal)`), and not for electricity or heat.
3. Scale: a cell in `Million People` takes `51.2`, not `51200000`. A Share or Saturation cell
   takes `35` for 35%. Inside arithmetic, `5%` is the number 0.05, as in `Growth(2%)`; do not
   write `35%` into a percent-scaled cell.
4. `set_expression`, then `get_values` for the same cell and compare with what the user said,
   in the unit shown.

Mapping a whole table to cells, with a factor column, is in leap-data-from-spreadsheet; follow it
and do not repeat its steps here.

## Changing a variable's unit or scale

A change of unit or scale is a change to the model: it needs "add and edit anything" access
(`leap_status` → `assistantAccess`) and the user's agreement. It applies to Current Accounts and
every scenario at once.

**What happens to the numbers already entered:**

- **Through the API, nothing.** Only the unit or scale is written. An intensity of 12 in
  Gigajoule becomes 12 in Megajoule: the model's meaning changes by the conversion factor. So
  either the unit was wrong and the numbers are right (that is the fix), or you must convert
  every expression of that variable yourself, in Current Accounts and in each scenario and
  region that has its own.
- **On the screen**, when the user changes the unit of a demand energy variable (or a
  statistical difference) whose expression is a plain number, LEAP asks whether to convert the
  number to the new unit: Yes converts, No keeps the number under the new unit, Cancel puts the
  unit back. An expression that is a formula is not converted ("Only simple numeric expressions
  can be converted"). Expressions in other scenarios should be checked afterward.
- The Units and per buttons above the chart and table in the lower pane of the Analysis view
  change only what is displayed, never the data.

**Steps through the tools:**

1. `get_branch` with a scenario → `unit` and expression now. `get_expression` in the other
   scenarios (and regions) that have their own expression: you need the full list before
   changing anything.
2. Find the member. `api_describe` `object` `Variable` shows `DataUnitID`, `DataUnit`, `Scale`
   and `DataUnitText` (read only). With `api_set` use the two that take numbers:
   - `Branches("...").Variables("Final Energy Intensity").DataUnitID` ← a unit ID, from
     `api_get` `Units("MJ").ID`. LEAP does not check that the unit suits the variable.
   - `Branches("...").Variables("Activity Level").Scale` ← 0, 3, 6, 9, -2 and so on. Percent on
     a real unit may be refused (the area setting `DisallowPercentWithOtherUnits`), and a Share
     or Saturation activity stays in percent.
3. Variables that keep one unit change together: Stock and Sales; the energy intensities;
   average and marginal fuel economy, mileage, or emission factor; a resource's stock and
   additions. For a process's capacity, maximum build size and historical production the unit
   and scale are set on the module, for every process in it.
4. Where LEAP answers that the unit cannot be set this way, and for every **per** unit, use
   the branch's properties: `api_call` `Branches("...").PropertyNames("json")` lists the unit
   and scale properties that apply with their present values (names such as
   `ActivityUnitID`, `ActivityScale`, `FuelEconomyUnit`, `StockScale`, `SalesScale`,
   `EffectNumUnitID`, `EffectDenomUnitID`, `EffectScale`, `CostUnitID`; take the names from
   the list, since they differ by kind of branch); write one with `api_set` `Branches("...").Property("name")`, giving the
   value in the form the list shows.
5. Convert the expressions if the numbers are to keep their meaning (`set_expressions`, one
   call), then `get_branch` and `get_values` to confirm unit and values together.
6. `calculate` when the user wants results and compare a headline result with its value before.
   `get_changes` lists the writes. Nothing is saved until the user saves.

For many branches at once the user has a route of their own: export the variable to Excel, edit
the scale and unit columns and import it again (help: "Import from Excel"). LEAP reads scale and
unit edits only from Current Accounts in the first region.

## Adding a unit

Usually a currency, or an "other" unit for an activity level. With "add and edit anything"
access, after asking:

- `api_call` `Units.Exists("Kwacha")` first; names and abbreviations must be unique.
- `api_call` `Units.Add("Zambian Kwacha", "Currency", 0.05, "ZMW")`: name, class (as the Units
  screen names it), conversion factor (the number of the class's default units in one of the new
  unit, greater than zero), abbreviation. Read the class's default from an existing unit's
  `ConversionFactor` text before working out the factor, and state the exchange rate and its
  year to the user: LEAP holds one fixed factor, not a rate per year.
- Later changes: `api_set` `Units("Zambian Kwacha").Conversion`, `.Abbreviation`, `.Symbol`,
  `.Name`, `.Inverse`, for user-added units only. `Units.Delete` works only for a user-added
  unit that nothing uses.
- Changing a conversion factor marks results out of date and changes every value entered or
  shown in that unit.

## Area-wide defaults

- `get_area` → `energyUnit`, `currency`. The Default Units screen (opened from the Units screen)
  sets the default energy, distance, currency and fuel economy units. They are what a **new**
  branch gets; changing them does not change existing branches.
- `api_call` `AreaSettingNames("json")` lists the area settings, among them
  `DefaultEnergyUnitID` and `DefaultMonetaryUnitID`; read one with `api_get`
  `AreaSetting("DefaultEnergyUnitID")`, which gives the unit's ID (`api_get` `Units(7)` names
  it). The default distance and fuel economy units are not in that list: the user sets them on
  the Default Units screen.
- The Energy Balance and Results views each show a unit the user last chose; `show_in_leap`
  `unit` sets it. A result read with `get_values` and no `unit` comes in the default unit of
  its class, which need not be what the screen shows.
- Money: all costs are in real currency of the monetary year; one currency unit does not make
  mixed price years comparable. See leap-costs.

## Conversions that go through something else

- **Physical to energy**: energy = quantity x the fuel's net energy content; mass to volume
  through density. Read both from the fuel (`api_get` `Fuels("Wood").EnergyContent`,
  `.Density`); see leap-fuels. LEAP's energy contents are net (lower heating) values, so
  statistics on a gross basis need adjusting first.
- **Power to energy**: energy = power x hours. LEAP's year has 8760 hours, so 1 MW running all
  year is 8.76 GWh, and capacity (MW) x availability x 8760 is the most a plant can generate.
  By time slice, energy = average power x the slice's hours. Capacity is in power units,
  generation in energy units; never add them. See leap-load-shapes and leap-transformation.
- **Energy units**: `ConvUnits(GWh, GJ)` is 3600. For any pair, divide the two units'
  `ConversionFactor` values rather than quoting a factor from memory.
- **Percent and shares**: see leap-expressions (shares, saturations, `Remainder`).

## Units in references inside expressions

A reference to another variable is written `Path\Branch:Variable[Scale Unit]`.

- When a reference is entered without brackets, LEAP appends the referenced variable's own scale
  and unit: `Households:Activity Level` becomes `Households:Activity Level[Million Person]`.
- Editing the bracket converts the value returned: `[Thousand Person]` or `[Person]`. The unit
  must be of the same class as the referenced variable's (a mass unit for a mass unit); another
  class is an error. Long names and abbreviations both work.
- Scale words allowed in the bracket: `%`, Hundred, Thousand, Million, Billion, Trillion, Lakh,
  Crore. Emptying the bracket resets it to the referenced variable's own scale and unit.
- So `Key\Population[Million People] * 3` and `Key\Population[People] * 3` differ by a million.
  When you read an expression with a reference, read the bracket; when you write one, write the
  scale you mean.
- A result reference takes a unit and filters in the bracket as well; see leap-expressions and
  the help topic "Referencing Results in Expressions".

## Checks

- **Factor of 1000 or a million**: thousand tonnes read as tonnes, MW as GW, GJ as TJ, a value
  typed in full into a cell scaled Million. Compare the base year with a published total.
- **3.6 or 3600**: GWh against TJ or GJ. **41.868 or 41868**: toe against GJ, ktoe against TJ.
- **100**: a percent entered as a fraction (0.35 in a Share cell is 0.35%), or the reverse.
- **8760 or 8.76**: power read as energy.
- **Per unit mismatch**: an intensity per household under an activity counted in thousand
  households is fine (LEAP applies the scale); an intensity per person under an activity in
  households is not. The activity unit above must be what the intensity is per.
- **Physical units**: an intensity in liters or tonnes depends on the fuel's energy content and
  density; check them for that fuel.
- **Arithmetic check**: activity x shares down the tree x intensity, with every scale applied,
  should equal `Final Energy Demand` at the branch in the base year (leap-demand-modeling).
- **Neighbors**: a branch whose unit or scale differs from its siblings is worth a question.

## Common mistakes

- Quoting a number without its unit and scale, or assuming the default unit.
- Giving `unit` to `get_values` for a data variable or a percent result.
- Putting a scale word in the `unit` of `show_in_leap`, or trusting the scale of the last view.
- Changing a unit through the API and forgetting that the numbers were not converted, or
  converting them in one scenario only.
- Changing the area's default unit and expecting existing data to change.
- Writing `35%` or `0.35` in a percent-scaled cell.
- Converting mass to energy with a textbook heating value instead of the area's fuel.
- Mixing net and gross heating values, or currencies of different years.
- Editing or removing the bracket in a reference without noticing what it did to the value.
- Adding a unit that already exists under another name or abbreviation.

## Example

User (Freedonia): "What was household electricity use in 2030 in GWh and in ktoe? And the
lighting intensity looks 1000 times too big: is it in the wrong unit?"

1. `leap_status` → results up to date. `get_area` → scenarios (use the baseline's real name),
   `energyUnit`.
2. `get_values` `Demand\Household`, `Final Energy Demand`, the baseline, `first_year` and
   `last_year` 2030, `filter` `Fuel=Electricity`, `unit` `GWh`; again with `unit`
   `ktoe`. Read `unit` in each answer (the second should say `Thousand Tonne of Oil
   Equivalent`, or the tool lists the units that fit). Cross-check: the two numbers should be
   in the ratio of the units' factors (`api_get` `Units("GWh").ConversionFactor` and
   the same for the tonne of oil equivalent).
3. `find_branches` "Lighting" → the technology branches; `get_branch` on one with the baseline
   scenario → `fuel` Electricity, the intensity variable, its `unit` (for example
   kWh per household) and its expression; `get_branch` on the branch above → the
   activity unit and scale it is per.
4. Decide what is wrong: compare the intensity with its siblings and with common sense (a few
   hundred kWh per household per year for lighting). If the number is right for kWh but the
   unit says MWh, the unit is wrong; if the unit is right, the number is.
5. Report both readings to the user with the evidence, and propose one fix: either `api_set`
   `...Variables("Final Energy Intensity").DataUnitID` to the right unit's ID (numbers
   untouched), or `set_expression` with the corrected number in Current Accounts, plus every
   scenario that has its own expression. Apply only with agreement.
6. `get_branch` again, then `calculate` if the user wants, and repeat step 2 to show the
   effect. Say that nothing is saved yet.
