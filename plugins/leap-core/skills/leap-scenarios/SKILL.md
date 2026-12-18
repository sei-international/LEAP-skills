---
name: leap-scenarios
description: Manage the whole set of scenarios in a LEAP area through the LEAP MCP tools. Use when the user asks "what scenarios are in this model", "how are the scenarios related", "which scenario does this inherit from", "where does this value come from", wants to organize, restructure, rename, delete or clean up scenarios, combine several measures into one mitigation or policy package, asks about additional scenarios or multiple inheritance, or wants to switch scenarios on or off for calculation. Covers Current Accounts versus scenarios, the order in which LEAP searches scenarios for an expression, reading the tree, adding, renaming and deleting scenarios, additional scenarios, the calculation mark, housekeeping and checks. For building one policy scenario and comparing it with its baseline, use leap-build-scenario.
metadata:
  author: Stockholm Environment Institute
  leap-version: "2027.0 or later"
  mcp-tools: leap_status, get_area, get_branch, get_expression, get_values, add_scenario, rename_scenario, delete_scenario, set_expression, set_expressions, clear_expression, api_describe, api_get, api_set, api_call, calculate, get_changes, save_version, show_in_leap
  tested-on: "LEAP 2027.0.0.13, Freedonia, 2026-12-18"
  status: draft for review
---

# Managing the scenarios of a LEAP area

This skill is about the set of scenarios as a whole: how they hang together, how to design the
set, and how to keep it in order. Making one policy scenario and comparing it with its baseline
is leap-build-scenario; writing the expressions is leap-expressions. In LEAP's help, read
"Scenarios" and "Understanding Expression Inheritance" (section Concepts) and "Scenarios"
(the Manage Scenarios screen, section Supporting Screens): `search_help`, `read_help_topic`.

## 1. How scenarios are organized

- **Current Accounts** holds the data of the base year, and of the other historical years when
  the area has them. Every scenario shares it. It has ID 1, no parent, and cannot be renamed
  or deleted.
- **First scenario year** (`firstScenarioYear` in `get_area`; General: Settings: Years). From
  the base year up to the year before it, results come from the Current Accounts expressions
  in every scenario. From that year on, each scenario uses its own expressions. By default it
  is the year after the base year. So scenarios cannot differ before it: compare them from the
  first scenario year on.
- **The scenario tree.** Every scenario has one parent ("Based on" in the Manage Scenarios
  screen), back to Current Accounts. A scenario holds an expression only where it differs;
  everywhere else it inherits.
- **Additional scenarios.** Besides its parent, a scenario may list other scenarios it also
  inherits from (the "Additional Scenarios" box, Inheritance tab of Manage Scenarios). This is
  how a package scenario picks up several measures without re-entering them.
- **Sensitivity scenarios.** A scenario ticked "Sensitivity (Overrides Current Accounts)" in
  Manage Scenarios may override Current Accounts values, which an ordinary scenario cannot.
  The tools do not show or set this box: ask the user when base-year numbers differ between
  scenarios.

### The order in which LEAP looks for an expression

For one branch, variable, scenario and region LEAP takes the first non-blank expression it
finds, searching in this order:

1. The scenario itself.
2. Its additional scenarios, in the order listed. For each one LEAP also searches that
   scenario's own additional scenarios (a package of packages) before going to the next.
3. The parent, then its parent, up to Current Accounts.
4. If nothing is found, the variable's default (zero for most variables).

Three consequences, which decide how a package behaves:

- **Additional scenarios come before the parent.** A measure's expression wins over the
  baseline's expression in the same cell. The parent supplies every cell that neither the
  package itself nor any of its additional scenarios sets.
- **When two additional scenarios set the same cell, the one higher in the list wins.** The
  other's expression for that cell is ignored without any message. Nothing is added or merged.
- **A cell entered in the package itself hides them all.**

Read from LEAP's source and not yet tried in a running LEAP: where an additional scenario's own
parents are not also ancestors of the package (a measure built under a different baseline),
those parents are searched right after that measure and before the package's own parent. Keep
every measure and the package under the same baseline and this never arises.

**Regions.** In a multi-region area, at each step LEAP looks in the region asked for and then,
where that region inherits from a parent region, in the parent region, before moving to the
next scenario. See leap-multi-region (sections 3 to 5) and leap-expressions (section 9).

## 2. Reading the scenario tree

1. `leap_status`: which area, whether results are up to date, and `assistantAccess`.
2. `get_area`. For each scenario it gives:

| Field | Meaning |
|---|---|
| `id`, `name`, `abbreviation` | any of the three names the scenario in the other tools |
| `parentId` | the parent in the main tree (null for Current Accounts) |
| `isCurrentAccounts` | true for Current Accounts |
| `includedInResults` | marked for calculation and shown in results (section 5) |
| `hasResults`, `needsCalculation`, `lastCalculated` | state of its results |
| `selectedInLEAP` | the scenario the user has on screen |
| `assistantMayEdit`, `assistantMayDelete` | what the user's access setting lets you do to it |

3. Draw the tree from `parentId` and show it to the user as an indented list, with the
   abbreviation and whether each scenario is calculated.
4. `get_area` does **not** list additional scenarios. For each scenario that may be a package
   (a name such as Mitigation, Combined, All Measures, or one that inherits everything yet
   differs in results), `api_get` with path `Scenarios("name").AdditionalScenarios`: the items
   come in the order LEAP searches them. An empty list means the scenario inherits from its
   parent only.

### Where an expression comes from

`get_expression` (branch, variable, scenario, region) returns the expression LEAP uses and
`inherited` true or false. It does not name the scenario the expression was found in.

- `inherited` false: entered in that scenario (and region).
- `inherited` true: walk the search order of section 1. Ask `get_expression` for each
  additional scenario in turn, then the parent, then its parent; the first one that answers
  `inherited` false is the source. In a multi-region area repeat with the parent region
  (leap-multi-region, section 3).
- `get_branch` with `scenario` gives every variable of a branch with the same flag in one call.

Tell the user the source by name ("inherited from Efficient Lighting, which Mitigation lists
as an additional scenario"), not just "inherited".

## 3. Designing a set of scenarios

The pattern LEAP's help recommends, and the one that keeps a model easy to check:

1. **One baseline** below Current Accounts: the future without new policies. All projections
   that are not policy (population, GDP, activity growth) belong here.
2. **One scenario per measure**, each a child of the baseline and each changing only the cells
   of that measure (leap-build-scenario makes one). Each can be compared with the baseline on
   its own, and these are the scenarios to include in a marginal abatement cost curve (see
   leap-costs).
3. **A package scenario**, also a child of the baseline, with no expressions of its own and
   the measures listed as its additional scenarios. Changing a measure later changes the
   package too.
4. **Sensitivities** (a different GDP or price path) change the socioeconomic assumptions, so
   the help warns to compare costs and benefits only between scenarios with the same
   assumptions. Build a second baseline for the sensitivity and hang its measures below that.

Before building a package, check that the measures fit together:

- **Overlap.** List the cells each measure sets (section 6). If two measures set the same
  cell, only the first in the list counts. Decide the order with the user, or write the
  combined value into the package's own cell, and say so.
- **Shares.** Two measures that each change shares within the same group (one raises electric
  stoves, another raises LPG stoves) each sum to 100 on their own, but the package takes some
  cells from one and some from the other and may not. Read the whole group in the package with
  `get_values` and check the sum (leap-expressions).
- **Interaction is not double counting.** Efficient appliances and a cleaner grid together save
  less than the sum of the two alone. The package's own result is the right number; do not add
  up the single-measure savings.

### Building the package

Needs "add and edit anything" access for the API calls (`add_scenario` alone works with access
to the assistant's own scenarios). All of these switch LEAP to the Analysis view or need it;
none is saved until the user saves.

1. `add_scenario` with `name`, `abbreviation`, `based_on` the baseline.
2. For each measure, in the order it should be searched, `api_call`:
   `Scenarios("Mitigation").AddAdditional("Efficient Lighting")`. The scenario is given by
   name, abbreviation or ID. Each call adds to the **end** of the list.
3. `api_get` `Scenarios("Mitigation").AdditionalScenarios` and check the order.
4. To change the order: `Scenarios("Mitigation").PromoteAdditional("name")` moves one place
   up, `DemoteAdditional("name")` one place down (nothing happens at the top or bottom).
   `RemoveAdditional("name")` takes a scenario off the list without deleting it.
5. Check two or three cells with `get_expression` in the package: the expression should match
   the measure's, with `inherited` true.
6. `calculate`, then compare package, measures and baseline (leap-build-scenario step 7,
   leap-results).

LEAP refuses `AddAdditional` for Current Accounts (as either scenario), the scenario itself,
one of its ancestors, one of its descendants, and a scenario already in the list. Report a
refusal; do not work around it.

To move a scenario under another parent: `api_set` path `Scenarios("name").Parent`, value the
new parent's name. Refused for the scenario itself or one of its descendants. It marks results
out of date. Ask first: every inherited cell of the scenario and its children may change.

## 4. The scenario tools

| Tool | Parameters | Refuses |
|---|---|---|
| `add_scenario` | `name` (required), `abbreviation`, `based_on` (omit for Current Accounts) | a blank or duplicate name, a duplicate abbreviation, an unknown parent, read-only access |
| `rename_scenario` | `scenario`, `new_name`, `new_abbreviation` (at least one of the two) | Current Accounts, a scenario not marked `assistantMayEdit`, a name or abbreviation another scenario has |
| `delete_scenario` | `scenario` | Current Accounts, a scenario not marked `assistantMayDelete`, a scenario that others inherit from |

- **Abbreviation**: at most 8 characters (longer text is cut), shown in chart legends, and
  unique in the area whatever the case. Omitted in `add_scenario`, LEAP makes one from the
  first three letters of the name in capitals, with a number added when that is taken.
  In `rename_scenario`, an automatic abbreviation follows the new name; one that was set by
  hand is kept unless `new_abbreviation` is given.
- A scenario made with `add_scenario` is empty, is marked for calculation, is one the
  assistant may edit and delete, and does not become the scenario on screen.
- With access to "own scenarios" only, the assistant may rename the scenarios the user has
  ticked "Editable by AI Assistants" in Manage Scenarios, and delete only scenarios an
  assistant added. Only the user can tick that box. Never ask for wider access than the task
  needs, and never look for another route when a tool refuses.
- Duplicating a scenario has no tool: the user does it with Duplicate in Manage Scenarios
  (General: Scenarios). A copy starts not editable by assistants.

## 5. Which scenarios are calculated

- Each scenario has a check box in the tree of the Manage Scenarios screen. A checked scenario
  is calculated and shown in the Results, Energy Balance, Overviews and Summaries views.
  Unchecking erases no data; the scenario is left out of calculations and results. In
  `get_area` this is `includedInResults`; in the API, `Scenario.ResultsShown`.
- **Why switch unused scenarios off:** each checked scenario is calculated in turn, so an area
  with twenty scenarios of which three matter spends most of its calculation time on the
  rest. An edit to Current Accounts or the baseline puts every scenario that inherits it out
  of date, and all the checked ones are then recalculated.
- **To change it** ("add and edit anything" access; LEAP switches to the Analysis view):
  `api_set` path `Scenarios("name").ResultsShown`, value `true` or `false`. For all scenarios
  at once, `api_set` path `Scenarios.ResultsShown` (Current Accounts is left as it is). Tell
  the user which scenarios you switched off, and switch back on the ones they need before
  reporting. Otherwise ask the user to tick the boxes.
- **`calculate`** starts a calculation of the scenarios that are both marked and out of date,
  and returns at once; its answer lists them in `toCalculate`. It answers "nothing needs
  calculating" when all marked scenarios are up to date, and refuses when no scenario is
  marked. `whole_area` true recalculates every marked scenario and discards current results:
  only when the user asks for a fresh calculation. Follow it with `leap_status`.
- A scenario that is not marked reads `needsCalculation` false even when its data changed: it
  simply has no current results. Check `includedInResults` and `hasResults` before reading
  results for a scenario (leap-results).

## 6. Housekeeping

**Notes.** A branch has one set of notes, shared by every scenario and region: there are no
separate branch notes per scenario, so never write "in scenario X this branch..." as if only
that scenario would show it. A scenario's own description is a different thing: the Notes tab
in Manage Scenarios (beside Inheritance). The tools and the API do not read or write that
description: `get_notes` and `set_notes` are for branches and the area. Give the user a short
description to paste there, or, with their agreement,
keep a list of scenarios and what each one does in the area's own notes (`get_notes` with no
branch, then `set_notes`).

**Renaming.** `rename_scenario`. Expressions that refer to the scenario by name follow the
change. Favorites, reports and scripts outside LEAP that name the scenario may not: tell the
user. Keep abbreviations short and distinct; they are what the legend shows.

**Deleting.** A deleted scenario loses every expression entered in it and its results. Before
`delete_scenario`:

1. Ask the user, naming the scenario.
2. Check nothing inherits from it: no scenario has it as `parentId` (`get_area`), and no
   scenario lists it under `AdditionalScenarios`. LEAP refuses the deletion otherwise. Deal
   with the dependents first (delete them, give them another `Parent`, or `RemoveAdditional`),
   each with the user's agreement. Deleting a parent never deletes its children.
3. Offer a version first (`save_version` with a comment; it saves the area, so ask). See
   leap-versions-backup.
4. After deleting, say that leaving the area without saving brings the scenario back, and
   that once the area is saved only a version does. `get_changes` records the deletion.

**Which cells a scenario overrides.** For the user: Tree: Scenario Expressions in the Analysis
view lists every branch, variable and region where the scenario has its own expression (the
ones in purple in the data tables), with the parent scenario and parent expression, a
"Duplicate?" column for expressions equal to the parent's, and a Delete Duplicates button.
No tool returns that list. The assistant can:

- read a branch with `get_branch` and `scenario`: the variables with `inherited` false are
  the scenario's own. Work down the parts of the tree the scenario is about, not the whole
  tree of a large area;
- for scenarios an assistant made in this session, `get_changes` lists the cells entered.

**Scenarios that change nothing.** Signs: `get_values` for a headline result (final energy
demand at Demand, the emissions total at the root branch) gives the same numbers as the
parent in every year, and the scenario has no additional scenarios. That is a sign, not
proof: a scenario may change something that result does not show. Have the user confirm with
the Scenario Expressions screen (an empty list, or all "Duplicate?") before deleting it.

**Giving a cell back to inheritance.** The cell must be blank, not a copy of the parent's
expression: a copy stops following the parent. Whether `set_expression` with an empty
expression clears a cell is not confirmed (leap-multi-region, section 5); otherwise tell the
user which cell to clear, or to use Delete Duplicates.

**Templates.** LEAP has no scenario template. The help page with that file name describes Key
Parameters for the Scenario Explorer (Overviews view), where the user moves sliders and
switches a package's additional scenarios on and off; that screen is the user's, not a tool.

## 7. Checks

- Every scenario the user will report is `includedInResults`, `hasResults`, and not
  `needsCalculation`. Never compare a calculated scenario with one that is out of date.
- Every measure and the package share one baseline; every sensitivity has its own.
- The package has no expressions of its own unless the user meant them, and its
  `AdditionalScenarios` list is complete and in the agreed order.
- No two measures in a package set the same cell, or the user knows which one wins.
- Share groups sum to 100 in the package, not only in each measure.
- Results before the first scenario year are the same in every scenario (a sensitivity
  scenario excepted).

## 8. Common mistakes

- **Editing Current Accounts when a scenario was meant.** Every scenario changes. Check the
  `scenario` in each `set_expression`, and that the scenario on screen is the intended one
  when the user edits by hand.
- **Editing the baseline to model a policy.** Every child changes and the comparison
  disappears. Put the measure in its own scenario.
- **Re-entering measures in the package.** The copies stop following the measures.
- **Adding up single-measure savings** and calling it the package, or reporting a package
  whose measures conflict in a cell without saying which one applies.
- **Assuming the parent wins over an additional scenario.** It is the other way around.
- **Switching a scenario off and forgetting it**: it vanishes from every results view.
- **Deleting to "clean up" without a version**, or before checking additional scenarios.

## Example

User: "Freedonia has a Mitigation scenario. How is it built, and can you add an efficient
lighting measure to it without touching what is there?"

Take every scenario name from `get_area`; the names below are examples.

1. `leap_status` → access "add and edit anything", results up to date.
2. `get_area` → Current Accounts (id 1), a baseline (say "Reference", parent 1), "Mitigation"
   (parent Reference), all `includedInResults`; first scenario year one after the base year.
3. `api_get` `Scenarios("Mitigation").AdditionalScenarios` → either a list of measure
   scenarios (a package) or empty (measures entered in Mitigation itself). Tell the user
   which, with the tree as an indented list.
4. Agree the measure (leap-build-scenario step 1), then `add_scenario` name "Efficient
   Lighting", abbreviation "EFFLIGHT", based_on "Reference". Enter its cells with
   `set_expressions` in that scenario only.
5. `get_branch` on the lighting branches with scenario "Mitigation": if Mitigation already
   has its own expression (`inherited` false) in a cell the measure sets, stop and tell the
   user: Mitigation's own cell would hide the measure.
6. `api_call` `Scenarios("Mitigation").AddAdditional("Efficient Lighting")`; `api_get` the
   list again to confirm it is there, last in the order.
7. `get_expression` for one lighting cell in Mitigation → the measure's expression,
   `inherited` true.
8. `calculate` → `toCalculate` names Efficient Lighting and Mitigation, not Reference. Wait
   on `leap_status`.
9. `get_values` for final energy demand at Demand, scenarios Reference, Efficient Lighting and
   Mitigation, from the first scenario year: report the measure alone and the change in
   Mitigation, in a short table, and note that the two differences need not be equal.
10. Say what was added, that Mitigation's own cells were not touched, and that nothing is
    saved until the user saves.
