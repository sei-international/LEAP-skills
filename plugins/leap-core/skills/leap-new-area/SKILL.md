---
name: leap-new-area
description: Start a new LEAP area (model) from nothing through the LEAP MCP tools, the first hour of work. Use when the user asks to "create a new model", "start a new area", "set up LEAP for my country", "build a model from scratch", "make a copy of this area to work in", or asks where to begin, which base year to choose, which parts of LEAP to switch on, or what data they need to start. Covers what to ask the user first, creating the area with create_area (empty or as a copy), the basic parameters (base year, end year, first scenario year, scope, country, energy unit and currency), the fuels, a first small Demand structure, a first Transformation module, a baseline scenario, the first calculation and a look at the Energy Balance to check it, and which decisions belong to the user.
metadata:
  author: Stockholm Environment Institute
  leap-version: "2027.0 or later"
  mcp-tools: leap_status, list_areas, create_area, get_area, get_branches, get_branch, list_fuels, get_expression, set_expression, set_expressions, add_scenario, set_notes, calculate, get_values, show_in_leap, read_view, save_area, save_version, api_describe, api_get, api_set, api_call, search_help, read_help_topic
  tested-on: "LEAP 2027.0.0.13, Freedonia, 2026-12-18"
  status: draft for review
---

# Starting a new LEAP area

A new area is a frame (years, scope, units), a list of fuels, a tree and one data set (Current
Accounts) before it is anything else. The aim of the first hour is a very small model that
calculates and whose base-year Energy Balance looks right, not a complete one. Detail is added
afterward, sector by sector. The help topics "Getting Started", "New Area", "Settings" (with its
tabs "Years" and "Scope & Scale") and "Data Requirements" are the reference; read them with
`read_help_topic` before explaining a choice.

This skill is the order of work. The neighbors hold the detail: leap-orientation (reading an
area), leap-demand-structures and leap-demand-modeling (Demand), leap-transformation (supply),
leap-fuels, leap-units, leap-scenarios and leap-build-scenario (scenarios), leap-expressions
(entering data), leap-data-from-spreadsheet (tables of data), leap-energy-balance (reading the
balance) and leap-versions-backup (saving, versions, backup).

## Ask the user first

Do not create anything until these are answered. They decide the whole design.

| Ask | Why |
|---|---|
| Which country or place, and is it one region or several? | Name, scale and country of the area; several regions is a bigger design (see leap-multi-region). |
| What questions must the model answer? | Decides the scope: demand only, supply too, emissions, costs. A demand forecast needs far less than a mitigation study with costs. |
| Base year, end year, and are there historical years of data? | The base year is normally the most recent year with a complete set of data. Historical series move the first scenario year later. |
| What data exist? An energy balance, population and GDP, surveys, power plant list? | The energy balance is the single most important item. What exists decides top-down or bottom-up (see leap-demand-structures). |
| Energy unit and currency of the reports? | The area's default units. |
| Name of the area; empty, or a copy of an area they have? | `create_area` takes both. |

**The user decides**: the name, the base year and the other years, the scope, the units, how
detailed Demand is, which fuels and plants to include, and every number. You propose, with
reasons, and wait for a yes. Never invent data to make the model run: where a number is missing,
say so and enter nothing, or enter a clearly labeled placeholder only if the user asks for one.

## What you need to be allowed

1. `leap_status`: LEAP is ready; note `assistantAccess` and `mayOpenOtherAreas`.
2. `create_area` works only when the user has ticked "AI assistants may open other areas" **and**
   chosen "Add and edit anything". Building the tree and changing settings also need "Add and edit
   anything". If either is missing, say what the user would have to change in Settings: Scripts &
   AI, and stop there. Do not look for another way.
3. If the user prefers, they create the area themselves (Area: New in LEAP, which can also set a
   password) and you work in it once it is open.

## Step 1: Create the area

`create_area` does three things only: makes the area, names it, and opens it.

| Parameter | Meaning |
|---|---|
| `name` | Name of the new area. It becomes a folder name: no `\ / : * ? " < > |`, no dot or space at the end. Refused if an area of that name exists. |
| `copy_of` | Name of an existing area to copy (as `list_areas` gives it). Omit for an empty area, which starts from LEAP's default data. A copy brings everything, the saved versions of the original included. |
| `unsaved` | What to do with unsaved changes in the area now open: `save` or `discard`. Only what the user chose. |

- It sets **no** years, units, scope, country or password. Those are the next steps.
- LEAP always has one area open, so the area that was open is left. If it has unsaved changes the
  call is refused until `unsaved` says what to do: ask the user, every time, and never choose
  `discard` yourself. When the only unsaved change is calculated results, the area is left
  without a question and the answer says so (`unsavedChangesNote`): tell the user.
- No tool deletes an area, so ask before creating one. A LEAP license can limit the number of
  areas; a refusal says so.
- Read the answer: `created`, `open` (must be the new name), `copyOf`.

Then read what you got, as in leap-orientation: `get_area` (years, units, scenarios, regions),
`get_branches` with `depth` 2 (the top-level branches present), `list_fuels`. An empty area is not
blank: it holds LEAP's default years, units, fuels and top-level branches. Do not assume what they
are; read them.

## Step 2: The basic parameters

All of these are settings of the area (Settings screen in LEAP). Read each before you change it,
change it with `api_set`, and tell the user. Changing them marks results out of date.

| What | Path for `api_get` / `api_set` | Rule |
|---|---|---|
| Base year | `BaseYear` | First year calculated; Current Accounts describes it. |
| End year | `EndYear` | Last year calculated. |
| First scenario year | `FirstScenarioYear` | First year in which scenario expressions are used. By default the year after the base year. Set it later only when Current Accounts will hold a historical series: with data for 2010 to 2022 and scenarios from 2023, base year 2010, first scenario year 2023. |
| Country | `AreaCountry` | By name or three-letter ISO code; only for an area of national or subnational scale (`AreaSetting("AreaScale")`). |
| Scope | `AreaSetting("ShowDemand")`, `("ShowLoadShapes")`, `("ShowTransformation")`, `("ShowCosts")`, `("ShowEnergyEffects")`, `("ShowNonEnergy")`, `("ShowIndicators")`, `("ShowStatDiffs")` | See the rules below. |
| Energy unit, currency | `AreaSetting("DefaultEnergyUnitID")`, `AreaSetting("DefaultMonetaryUnitID")` | The area's default units, as unit IDs; see leap-units for how a unit is named. |
| Years calculated | `AreaSetting("CalcYearsInterval")` | 1 calculates every year (needed for costs). |

Take the exact setting names, their present values and the choices each one takes from
`api_call` `AreaSettingNames()`: the names above are from LEAP's list of settings, but that call
is the authority, and `api_call` `IsAreaSetting("name")` checks one name.

Scope rules, from the help topic "Settings: Scope & Scale":

- Switch on only what the user's questions need. A part that is off hides its branches and
  variables and is not calculated; nothing is deleted, and it can be switched on later.
- Transformation & Resources needs Load Shapes, and Load Shapes needs Demand.
- Energy Effects needs Demand. Statistical Differences & Stock Changes needs Transformation.
- Costs are available only when every year is calculated. Leave Costs off until there are cost
  data (see leap-costs).
- A top-level branch appears in the tree when its part is switched on (Non Energy, Indicators,
  Load Shapes). Call `get_branches` again after a scope change.

Write the purpose of the model, its sources and conventions in the area's notes with `set_notes`
(no `branch`). It is the first thing the next reader, person or assistant, will look at.

## Step 3: Fuels

`list_fuels` lists the fuels used in the area, so in a new empty area it lists none; `api_get`
`Fuels` holds every fuel the area has.
Compare with the fuels of the user's energy balance. Most are there already under LEAP's own
names: match names, do not add duplicates (a "Diesel" beside an existing diesel fuel). Add a fuel
only when the user's fuel truly is not there, and take its energy content from the user's
statistics. How to add and describe a fuel is in leap-fuels.

## Step 4: Key assumptions and a first Demand structure

Start small: the sectors of the energy balance, one level of detail below them where the user has
data. The choice of structure (by fuel, by end use, hybrid) belongs to leap-demand-structures;
agree it with the user before adding a branch.

Branches are added with `api_call` and `AddBranch(Parent, Name, BranchType, Properties)`:

```
AddBranch("Key Assumptions", "Population", "Key Assumption", "Unit=Million People")
AddBranch("Demand", "Households", "Demand Category")
AddBranch("Demand\Households", "Electricity", "Demand Technology", "Fuel=Electricity")
```

- `Parent` is a full branch name as `get_branches` gives it (use the names this area returns for
  its top-level branches), or a branch ID.
- `BranchType`: `api_call` `BranchTypeNames()` lists the types and what may go below what. Read it
  once before the first call.
- `Properties` is `Name=Value; Name=Value`. `Fuel` names the fuel of a technology (a technology
  given no fuel gets Electricity, so always give it). A demand branch given no activity unit is
  made in Saturation and percent, or in Share if a neighbor uses Share: for an absolute activity
  (households, tonnes, value added) the unit and scale must be given. Take the property names
  from `api_call` `Branches("<a branch>").PropertyNames()` and `api_describe` with object `Branch`
  and filter `AddBranch`; see leap-demand-modeling and leap-units. Do not guess them.
- The whole call is checked first: on a mistake nothing is added and the error says why. Where
  LEAP refuses an arrangement, report it; do not force it.
- For many branches, `api_call` `BeginBulkUpdate()` before and `EndBulkUpdate()` after is faster.
  For a whole table of branches with data, the user's own Tree: Create Branches from Excel is
  quicker still: suggest it (see leap-data-from-spreadsheet).

After each group of branches: `get_branch` on a new branch to see the variables it really has and
their units, then enter Current Accounts data with `set_expressions` (scenario "Current
Accounts"): activity levels, shares that sum to 100, intensities. See leap-expressions. Give each
new branch a note with its source (`set_notes`).

## Step 5: A first Transformation module, if wanted

Only when the scope includes Transformation & Resources. Without it, LEAP is a demand model and
the Energy Balance shows demand only: say so to the user rather than adding supply by habit.

1. Modules are added under Transformation in order, the one nearest demand first (Transmission
   and Distribution above Electricity Generation). `AddBranch("Transformation", "Electricity
   Generation", "Module")`.
2. `get_branches` under the new module shows the folders LEAP made (Processes, Output Fuels). Add
   an output fuel under Output Fuels and a process under Processes, each with `Fuel=...`
   (`"Output Fuel"` and `"Process"` are accepted short type names; the type may be left out where
   only one type can go below the parent).
3. `get_branch` on the module and on a process for the variables present; enter efficiency,
   capacity or historical production in Current Accounts as leap-transformation describes. Module
   properties (whether capacities and costs are entered, how efficiency is expressed) decide
   which variables exist.

## Step 6: A baseline scenario

`get_area` lists the scenarios the area has. If there is none besides Current Accounts,
`add_scenario` with a `name` (the user's word: Baseline, Reference, Business as Usual), an
`abbreviation` of up to 8 characters, and `based_on` omitted (Current Accounts). Enter only what
changes over time: growth of the key assumptions and activity levels first (`Growth`, `Interp`).
Everything else is inherited from Current Accounts and stays constant. See leap-scenarios and
leap-build-scenario.

## Step 7: Calculate and check the Energy Balance

1. Tell the user, then `calculate`; call `leap_status` every few seconds until it has ended. An
   error names a branch and a variable: fix it there (leap-troubleshooting).
2. `show_in_leap` with `view` "Energy Balance", the base year and the user's unit; `read_view`
   for the table.
3. Compare the base-year column totals with the user's energy balance, fuel by fuel and sector
   by sector. This is the check that matters most. A difference of a round factor (1000, 3.6,
   41.868) is a unit or scale; a missing fuel is a technology without data or a module that does
   not produce it. See leap-energy-balance and the calibration part of leap-data-from-spreadsheet.
4. `get_values` on Demand, `Final Energy Demand`, the baseline scenario, first scenario year to
   end year: the projection should move the way the growth rates say, with no jump at the first
   scenario year.

## Step 8: Keep it

Nothing you did is saved until the area is saved. Ask the user, then `save_area`; at a point
worth returning to ("Current Accounts complete") offer `save_version` with that comment. See
leap-versions-backup.

## Checks

- `get_area`: years as agreed; the baseline scenario exists and is marked for calculation.
- Every demand technology has the right fuel (`fuel` in `get_branch`) and an intensity.
- Shares sum to 100 in every group; absolute activities are not left in percent.
- The base-year Energy Balance matches the user's statistics within what they accept, and the
  difference is written in the area's notes.
- The area's notes say what the model is for and where the data came from.

## Common mistakes

- Building detail before a small model calculates. Get one sector through to the Energy Balance
  first.
- Choosing a base year with incomplete data because it is the latest.
- Switching on every part of the scope "to be safe": each adds variables that need data.
- Leaving a new demand branch in percent Saturation when it should hold an absolute number.
- Adding a technology without `Fuel=...`, so it uses Electricity.
- Adding fuels that exist already under another name.
- Entering projections in Current Accounts, or base-year data in the scenario.
- Creating the area as a copy when the user wanted an empty one: a copy carries all of the
  original's data, scenarios and versions.

## Example

User (Freedonia is open): "Start a new model for the island of Maru. I have its 2022 energy
balance and population. Demand and electricity only, to 2050."

1. `leap_status` → ready, access "add and edit anything", `mayOpenOtherAreas` true. Ask: name
   ("Maru"), empty (yes), unit (terajoules), currency, which sectors the balance has.
2. `list_areas` → no "Maru"; `unsavedChanges` true for Freedonia. Ask the user: "save".
3. `create_area` `name` "Maru", `unsaved` "save" → `created` Maru, `open` Maru.
4. `get_area`, `get_branches` depth 2, `list_fuels` → the default years, branches and fuels.
5. `api_set` `BaseYear` 2022, `EndYear` 2050; `api_get` `FirstScenarioYear` → 2023, kept.
   `api_call` `AreaSettingNames()`; scope: Demand, Load Shapes and Transformation on, Costs off.
   `set_notes` (area): purpose and the source of the balance.
6. `AddBranch` Population under Key Assumptions; Households, Services, Industry, Transport under
   Demand; under each, one technology per fuel of the balance. `get_branch` on one technology,
   then `set_expressions` in Current Accounts with the 2022 energy by fuel.
7. `AddBranch` module Electricity Generation, its output fuel Electricity and two processes
   (Diesel, Solar); efficiency and 2022 generation in Current Accounts.
8. `add_scenario` "Baseline", abbreviation "BAS"; `Growth` on Population and the sector activity
   levels, as the user gave them.
9. `calculate`; `show_in_leap` Energy Balance, 2022, terajoules; `read_view` → totals against the
   user's balance: households 2% low, traced to kerosene left out; added.
10. Report what was built and what is still missing; ask, then `save_version` "Maru: first
    working model, 2022 balance matched".
