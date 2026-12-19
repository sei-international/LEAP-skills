---
name: leap-fuels
description: "Work with the fuels of a LEAP area through the LEAP MCP tools: the list of fuels, their properties (energy content, density, carbon and other chemical composition, state, type, fuel groups) and how each branch is tied to a fuel. Use when the user asks which fuels a model has, what energy content or heating value LEAP uses for a fuel, how to add a new fuel (hydrogen, a biofuel, a blend, a new grade of coal), how to change the fuel a technology or a process uses, how to rename a fuel, why a fuel cannot be deleted, how fuels are grouped in the Energy Balance and Results, or why a number in tonnes or liters turns into the energy it does. Covers the Fuels screen, list_fuels and the fuel fields of get_branch, the Fuels and Fuel objects of the API (what api_set and api_call may do and what stays with the user), fuels at demand technologies, Transformation processes and Resources, electricity, heat and hydrogen as fuels, and the checks that catch the usual mistakes."
metadata:
  author: Stockholm Environment Institute
  leap-version: "2027.0 or later"
  mcp-tools: leap_status, get_area, list_fuels, get_branches, find_branches, get_branch, get_expression, get_values, set_expression, calculate, show_in_leap, read_view, get_changes, api_describe, api_get, api_set, api_call, search_help, read_help_topic
  tested-on: "LEAP 2027.0.0.13, Freedonia, 2026-12-18"
  status: draft for review
---

# Fuels in LEAP

A fuel in LEAP is any energy carrier the model counts: coal, crude oil, gasoline, wood, but also
electricity, heat, hydrogen, and resources such as hydro, wind and solar. Every area has its own
list of fuels, kept on the Fuels screen (General: Fuels), and every branch that consumes or
produces energy points to one fuel in that list. The help topics "Fuels", "Fuel Groups" and "Fuel
Group Set Names" (section Supporting Screens) are the reference; read them with `search_help` and
`read_help_topic` before explaining a property.

## How fuels are organized

- **One list per area.** LEAP ships a standard fuels list based on IEA, U.N. and other
  international sources; an area holds a copy that the user may edit. The Fuels screen shows by
  default only the fuels the area uses (Show: All Fuels shows the rest).
- **A fuel is used when a branch points to it**: as the fuel of a demand technology, as a
  feedstock, auxiliary, output or co-product fuel in Transformation. `Fuel.UsedInArea` says so.
- **Resources follow the fuels.** LEAP makes a Resources branch for each fuel the area uses and
  removes it when the fuel is no longer used; these branches are not added or deleted by hand.
  `get_branches` with `parent` Resources shows them, sorted by LEAP into primary and secondary.
- **Energy is the common measure.** LEAP calculates in energy. A number entered in tonnes, liters
  or cubic meters of a fuel is turned into energy with that fuel's energy content (and its density
  between mass and volume). See leap-units for units and scales in general.

## The properties of a fuel

| Property | Meaning and use | API member (`Fuels("name").…`) | Through the tools |
|---|---|---|---|
| Name | Unique; some names are reserved (function names). Resources branches carry it. | `Name` | read, write |
| State | Solid, Liquid, Gas or Energy. Sets the fuel's physical unit. Fixed once the fuel exists. | `State` | read only |
| Type | Coal, Crude Oil, Oil Products, Natural Gas, Other Fossil Resource, Biomass, Wood, Hydro Power, Wind, Solar, Geothermal, Wave, Nuclear, Other Renewable Resource, Electricity, Blue Hydrogen, Green Hydrogen, Other Secondary Fuel, Non Energy. LEAP uses it to decide how the fuel is handled (a primary resource or a secondary fuel, renewable or not). | `Fueltype` | read only |
| Net Energy Content | Energy per physical unit. Always net (lower heating value) in LEAP. Electricity and heat are 1 GJ/GJ by definition. Converts every physical quantity of the fuel to energy and back. | `EnergyContent` (text: number, energy unit "/" physical unit) | read only |
| Low/High Heating Value Ratio | Ratio of lower to higher heating value, such as 0.95. | `LhvHhvRatio` | read, write |
| Density | kg per liter; needed to convert between mass and volume. Solid and liquid fuels need a positive value. | `Density` | read, write |
| Chemical composition | Percent by weight of carbon, sulfur, nitrogen, ash, lead, moisture. Emission factors can be written as functions of them (see leap-emissions). | `PercentCarbon`, `PercentSulfur`, `PercentNitrogen`, `PercentAsh`, `PercentLead`, `PercentMoisture` | read, write |
| Percent oxidized | Share of the fuel oxidized in combustion, by energy content (99 means 99%). | `PercentOxidized` | read, write |
| Fuel group | The group the fuel belongs to in each of up to four fuel group sets; results can be summed by group. | `Group(n)` | read; see below |
| Has Load Shape | Whether the fuel has its own branch under Load Shapes (see leap-load-shapes). | `HasLoadShape` | read, write |
| Used in area | True when any branch uses the fuel. | `UsedInArea` | read only |

The Fuels screen has further columns the API does not expose: Resource By Land-Type, Trade Among
Regions (multi-region areas), and Carbon Stored When Fuel Consumed for Non Energy Purposes. Those,
and the State, Type and Net Energy Content of an existing fuel, are changed by the user on the
Fuels screen. Say so; do not look for a way round.

Percentages are written as percent (2 means 2%) and are not range-checked by LEAP: keep them
between 0 and 100. Writing a property other than a name marks results out of date.

**Fuel properties in expressions.** At a branch that has a fuel, an expression can use the fuel's
properties by name: among them `CarbonContent`, `SulfurContent`, `NitrogenContent`, `AshContent`,
`MoistureContent`, `EnergyContent`, `NetGrossRatio` and `Density`. Emission factors written this
way follow the Fuels screen (help: "Referencing Data and Constants in Expressions", Fuel
Variables). Look the names up in the help before writing one.

## Reading the fuels of an area

1. `list_fuels` (no parameters) → the fuels **used** in the area, each with `id`, `name`, `state`
   and `type`. Use these exact names in filters (`Fuel=Electricity`) and in the API.
2. Every fuel in the list, used or not: `api_get` `Fuels` → index, ID and name of each;
   `api_call` `Fuels.Exists("Hydrogen")` → true or false.
3. One fuel: `api_get` `Fuels("Wood")` → its simple properties in one answer; or one property,
   `Fuels("Wood").EnergyContent`, `Fuels("Wood").PercentCarbon`. Read the unit in the
   EnergyContent text every time (gigajoules per tonne is common, but not the rule).
4. `get_area` gives the area's default energy unit (`energyUnit`) and currency, not the fuels.
5. The fuel of a branch: `get_branch` → `fuel` (a demand technology, a feedstock, auxiliary or
   output fuel branch, a resource, and an effect branch under one of them); for a Transformation
   process, `feedstockFuels` and `auxiliaryFuels`. `get_branches` also gives `fuel` for each
   branch that has one. Never infer the fuel from the branch name or from the unit.
6. Who uses a fuel: `get_branches` on Demand and on Transformation (`depth` 0, in pages) and pick
   the branches whose `fuel` is the one asked about. After a calculation, `get_values` at the
   `Demand` branch, `Final Energy Demand`, `filter` `Fuel=<name>` gives its total demand, and the
   Energy Balance view shows the fuel's whole column (see leap-results).

## Where a branch gets its fuel

| Branch | Fuel role | Notes |
|---|---|---|
| Demand technology | The fuel it consumes | Chosen in Demand Branch Properties. Its energy intensity may be in energy, mass or volume units; for a pure energy form such as electricity it must be an energy unit. A useful-energy technology may also have a co-product fuel. See leap-demand-modeling. |
| Feedstock fuel branch (under a process) | Converted in the process | A process may have several; each has a Feedstock Fuel Share (percent of the process's energy input), 100% when there is one. Process efficiency is output energy over feedstock energy. |
| Auxiliary fuel branch (under a process) | Own use, not converted | Entered as energy per unit of energy consumed or produced; not part of efficiency. It creates a requirement for that fuel like any other use. |
| Output fuel branch (under a module's Output Fuels) | What the module produces | All processes of a module produce the same output fuels in the same proportions. |
| Resources branch | The fuel itself | Made by LEAP for each fuel in use; holds reserves, yields, imports, exports and costs. See leap-resources-trade. |

Emission factor (effect) branches sit below the technology or fuel branch and take its fuel; see
leap-emissions. Transformation structure is in leap-transformation.

## Changing which fuel a branch uses

This is a change to the model's structure: it needs "add and edit anything" access
(`leap_status` → `assistantAccess`) and the user's agreement.

1. `get_branch` on the branch, with a scenario: note the present `fuel`, the unit of its intensity
   or fuel-use variable, its expressions, and the effect branches listed under `children`.
2. Get the new fuel's ID: `list_fuels`, or `api_get` `Fuels("Natural Gas").ID` for a fuel not yet
   used.
3. `api_set` `Branches("Demand\...\Cooking\Kerosene").FuelID` with the ID as `value`. (The API
   also has `Fuel`, which takes a fuel object; `FuelID` is the one to use with `api_set`.) LEAP
   refuses a branch type that carries no fuel.
4. Nothing else is adjusted. Check and fix, in this order:
   - **The unit.** An intensity in liters or tonnes now means liters or tonnes of the new fuel,
     with a different energy content. A pure energy form needs an energy unit (leap-units).
   - **The numbers.** The intensity or efficiency that suited the old fuel rarely suits the new.
   - **Emission factors.** The effect branches below still hold the old fuel's factors. Replace
     them (leap-emissions).
   - **The branch name**, if it was named after the old fuel (`api_set` `...Name`).
   - **Supply.** A fuel new to the area needs a module that produces it or imports on its
     Resources branch (leap-transformation); LEAP adds the Resources branch itself.
5. `get_branch` again → `fuel` shows the new one. `calculate` when the user wants results, and
   compare `Final Energy Demand` by fuel before and after.

Often a better model is a **new technology beside the old one**, with shares moving between them
over time, instead of changing the fuel of an existing branch: the old fuel's history stays intact
(leap-demand-modeling, leap-build-scenario). Ask which the user means.

## Adding a fuel

First check the standard list: hydrogen, biofuels and many coal grades are already there, unused.
`api_call` `Fuels.Exists("Hydrogen")`; if true, the fuel only needs a branch that uses it.

To add one (with "add and edit anything" access, after asking):

1. Choose an existing fuel to copy from, as close as possible in state, type and energy content,
   and read it: `api_get` `Fuels("Coal Bituminous")`.
2. `api_call` `Fuels.Add("Coal Local Lignite", "Coal Bituminous")`. The copy takes every
   characteristic of the source: state, units, energy content, composition, fuel groups, load
   shape setting and notes. LEAP refuses a blank, invalid or duplicate name
   (`api_call` `CheckLegalName("...")` tests a name first) and switches to the Analysis view.
3. Without a fuel to copy, `Fuels.Add("name", "", state)` with state 0 solid, 1 liquid, 2 gas,
   3 energy gives defaults that are almost never right: type Other Fossil Resource, energy
   content 1 gigajoule per physical unit, density 1, heating value ratio 0.95, every percentage 0.
   **Prefer copying**: type, state and energy content cannot be set through the API afterward.
4. Set what the API can: `api_set` `Fuels("Coal Local Lignite").PercentCarbon`, `PercentSulfur`,
   `PercentMoisture`, `PercentAsh`, `Density`, `LhvHhvRatio`, `PercentOxidized`.
5. Ask the user to set the rest on the Fuels screen (General: Fuels, Show: All Fuels): the **Net
   Energy Content**, the Type if the source's type is wrong, and the fuel group. Give them the
   values and their sources. Then read back `Fuels("...").EnergyContent` to confirm.
6. A new fuel does nothing until a branch uses it: add the technology, feedstock or output fuel
   (`AddBranch` with `Fuel=<name>` in its properties; see leap-demand-modeling and
   leap-transformation), then data, emission factors, supply and costs.
7. `get_changes` lists what was done. Nothing is saved until the user saves.

What to fill in for a new fuel: name, state, type, net energy content with its unit, density
(solids and liquids), carbon content and the other composition values the area's emission factors
use, fuel group in each set, and a note with the source.

**Blends.** The fuel help pages describe no blend feature. Two honest ways to model one, to offer
the user: a new fuel whose energy content, density and carbon content are the blend's weighted
values (simple, but the fossil and biogenic parts are no longer separate in results); or the two
component fuels as separate technologies or feedstock fuels with shares that follow the blend
ratio (keeps biogenic and fossil carbon apart). Say which you used.

**Electricity, heat and hydrogen.** Electricity and heat are pure energy forms: state Energy,
energy content 1 by definition, energy units only, no combustion emissions at the point of use
(their emissions arise in the modules that make them; see leap-emissions). Hydrogen is in the
type list as Blue Hydrogen and Green Hydrogen; like any secondary fuel it needs a module that
produces it or an import.

## Changing a fuel's properties

- **Energy content** (user, on the Fuels screen). It changes the energy LEAP computes from every
  number entered in mass or volume units of that fuel, in every scenario and in Current Accounts,
  and so demand, requirements, and emissions from factors per unit of energy. Data entered in
  energy units keep their energy but change when shown in physical units. Before the user changes
  it: `get_values` for the fuel's demand and the base-year Energy Balance; after: `calculate` and
  compare. A base year calibrated to statistics will need recalibrating (see
  leap-data-from-spreadsheet).
- **Composition and density** (`api_set`). Carbon, sulfur and the rest matter only where emission
  factors refer to them; read a few factor expressions first (`get_branch` on an effect branch)
  to see whether they do. Density matters where data are in volume units.
- **Renaming** (`api_set` `Fuels("Old name").Name`). The Resources branches follow. Afterward
  use the new name in filters and in the API. Technology branches named after the fuel keep
  their own names. Expressions that name the fuel in text (a `Fuel=` filter in a result
  reference, the third argument of `ConvFuelUnits`) should be read back and checked.
- **Deleting.** LEAP refuses to delete a fuel that any branch uses, on the screen and through
  `api_call` `Fuels.Delete("name")`; the help adds fuels in use in the Technology Database (TED),
  and advises against deleting fuels from the list at all. To retire a fuel, change or delete
  the branches that use it; an unused fuel is hidden from the default view and costs nothing.
  Never delete branches just to free a fuel without the user's explicit agreement.
- `Area.CopyFuelsFrom` (replace the whole fuel list with another area's) is refused by the tools:
  whole-area operations stay with the user.

## Fuel groups

A fuel group gathers fuels for reporting (all oil products as one column). An area has up to four
named sets of groups; each fuel has one group in each set.

- Read: `api_get` `NumFuelGroupSets`; `FuelGroupSets(1)` → the groups of set 1;
  `Fuels("Kerosene").Group(1)` → the fuel's group in set 1.
- Show results by group: `show_in_leap` `view` Energy Balance, then `api_set`
  `EnergyBalanceColumns` to `30` (fuel groups; `1` is fuels), then `read_view`. In the Results
  view the user can filter fuels by group in the fuels selection box.
- Change: `api_call` `FuelGroupSets(1).Add("Biofuels")` adds a group; a group that fuels still
  belong to cannot be deleted. Assigning a fuel to a group (`Fuel.Group(n)`) takes a group
  object, which `api_set` may not be able to supply from text: try it once and, if it is refused,
  ask the user to set the group on the Fuels screen. Set names are changed on the Fuel Groups
  screen only.

## Fuel prices and costs

A fuel has no price on the Fuels screen. Costs are data at branches: Production Cost, Import Cost
and Export Benefit at the fuel's Resources branch, and Fuel Cost at feedstock and auxiliary fuel
branches (by default equal to the resource's production cost). See leap-costs for how they enter
cost results and leap-resources-trade for the Resources side.

## Checks

- Every demand technology and every feedstock, auxiliary and output fuel branch has the fuel the
  user expects (`get_branches`, field `fuel`), not the default Electricity left by a hasty add.
- Each fuel in use is produced by a module or can be imported; a fuel nobody supplies shows up
  as unmet requirements or imports (leap-transformation).
- Energy content of coal, wood and other biomass matches local conditions; the defaults are
  typical values. The fuel's notes on the Fuels screen give guidance for coal by country.
- A fuel entered in volume units has a positive density.
- Electricity and heat have energy content 1 and energy units everywhere.
- Base-year arithmetic: activity x intensity x energy content gives the energy LEAP reports.

## Common mistakes

- Reading a fuel from a branch's name or unit instead of the `fuel` field.
- Using a fuel name from memory in a filter; names differ between areas and languages.
- Expecting `list_fuels` to show every fuel: it lists the ones in use.
- Adding a fuel from scratch and leaving energy content 1 and type Other Fossil Resource.
- Adding a fuel and stopping: with no branch using it, nothing changes.
- Changing a branch's fuel and leaving the old unit, intensity and emission factors.
- Treating LEAP's energy content as gross (higher) heating value. It is net.
- Changing energy content to "fix" a result, and so shifting every scenario and the calibration.
- Trying to delete a fuel that is in use, or working round the refusal.
- Looking for a fuel price on the Fuels screen.

## Example

User (Freedonia): "What energy content does the model use for wood and charcoal? Our wood is
wetter than the default. And add a local lignite so we can model a new power plant."

1. `leap_status` → ready, access level. `list_fuels` → the fuels in use (in Freedonia they
   include Electricity, Natural Gas, Kerosene, LPG, Charcoal, Wood, Coal Bituminous, Crude Oil
   and Residual Fuel Oil; use the list the tool returns, not this one).
2. `api_get` `Fuels("Wood")` and `Fuels("Charcoal")` → EnergyContent (number and unit),
   PercentMoisture, PercentCarbon, Density. Report them with units, and that they are net values.
3. Who uses wood: `get_branches` `parent` Demand, `depth` 0 → branches with `fuel` Wood;
   `get_branches` `parent` Transformation → the feedstock fuel branch of charcoal making.
   `get_branch` on one technology with the baseline scenario → the unit of its intensity. If it
   is an energy unit, a new energy content leaves demand unchanged in energy terms; if a mass
   unit, demand in energy moves in proportion.
4. Tell the user the energy content is changed on the Fuels screen, what will move, and offer the
   before and after: `get_values` `Demand`, `Final Energy Demand`, `filter` `Fuel=Wood`, base
   year and end year, now and again after they change it and `calculate` has run.
5. Lignite: `api_call` `Fuels.Exists("Lignite")`; if it is in the standard list, use it.
   Otherwise, with agreement, `api_call` `Fuels.Add("Lignite Local", "Coal Bituminous")`, then
   `api_set` PercentCarbon, PercentSulfur, PercentMoisture and PercentAsh from the user's
   analysis, and ask the user to enter the net energy content on the Fuels screen.
6. `api_get` `Fuels("Lignite Local")` → confirm. Then the plant: a new process with
   `Fuel=Lignite Local` (leap-transformation), emission factors (leap-emissions), and a look at
   the new Resources branch for reserves, imports and cost (leap-resources-trade).
7. Report what was added and set, what the user still has to enter, that results are out of
   date, and that nothing is saved yet.
