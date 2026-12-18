---
name: leap-copy-move-branches
description: Copy, move, duplicate or reorder branches in the tree of a LEAP area through the LEAP MCP tools. Use when the user asks to move a branch under another branch, copy or duplicate a branch (a sector, an end use, a technology, a process, a module, a key assumption, an indicator), restructure or reorganize the tree, regroup branches under a new category, change the order of branches, or "cut and paste" a branch. Covers Branch.MoveTo and Branch.CopyTo of the LEAP API (called with api_call), MoveUp and MoveDown, the rules for which branches may sit below or beside which others, what travels with a branch (all data in every scenario and region), the checks to make afterward, and what the user can do by hand in the tree (drag, Ctrl+drag, Cut, Copy, Paste).
metadata:
  author: Stockholm Environment Institute
  leap-version: "2027.0 or later (MoveTo and CopyTo; earlier versions have only MoveUp and MoveDown)"
  mcp-tools: leap_status, get_area, get_branches, find_branches, get_branch, get_expression, get_values, get_changes, api_describe, api_get, api_call, show_in_leap, calculate
  tested-on: "Freedonia, LEAP 2027.0.0.13, 2026-12-18 (api_call MoveTo and CopyTo: demand end use, key assumption, module, process; eleven refusals). Not tested: stock-turnover and transport branches, effects, non-energy branches, multi-region areas"
  status: draft for review
---

# Copying and moving branches in a LEAP tree

A LEAP area is a tree of branches. Restructuring it (regrouping technologies under a new end use,
duplicating a sector as the start of another, moving a key assumption into a category) is done by
moving or copying branches, not by deleting and rebuilding them: a branch carries a great deal of
data, and rebuilding loses it.

## What travels with a branch

A move or a copy takes the branch, **every branch below it**, and **all of their data**:

- the expression of every variable, in **every scenario and every region**, not only the ones on
  screen;
- units and scaling factors (activity unit and scale, energy unit, cost units, and so on);
- branch properties (fuel, demand method, dispatch and capacity settings, and the like);
- tags, notes and references.

A **moved** branch keeps its ID. A **copy** gets new IDs for itself and everything below it.

Three things do not adjust themselves:

- **References inside a copy still point at the original.** If a branch in the group refers to
  another branch in the same group (a technology whose intensity is `Existing:Final Energy
  Intensity * 0.3`), the copied technology refers to the **original** `Existing`, by its full
  name, not to the copy beside it. After a copy, read the expressions of the copied branches
  (`get_branch` with a scenario) and repoint any that should refer to the copy.

- **Expressions elsewhere that refer to a moved branch.** Check any expression you know refers
  to the branch (`get_expression`): its text should now show the branch's new full name. Then
  check that the model still calculates.
- **Shares.** A branch moved into a group whose shares must sum to 100% makes that group sum to
  something else, and leaves a gap where it came from. A copy does the same where it lands. Fix
  the shares of both groups afterward (see leap-expressions and leap-demand-modeling).

## Before you start

1. `leap_status`: LEAP is ready, you have "add and edit anything" access, and the Analysis view
   is on screen (`show_in_leap` with the Analysis view if not). Copying and moving work only in
   the Analysis view.
2. Find both branches with `find_branches` or `get_branches`, and read them with `get_branch`:
   you need the full name of each (`Demand\Households\Urban\Lighting`) and its branch type.
3. Tell the user what you are about to move or copy and where, and get a yes. A move or a copy of
   a large branch is a big change, and although it is not saved until the user saves, it is not
   something to do on a guess.
4. If a bulk update is open, close it first (`EndBulkUpdate()`): the tree is rebuilt by each copy
   or move, and LEAP refuses them during a bulk update.

## The two methods

Both are methods of a branch, called with `api_call`, and both return the branch that results.

```
Branches("Demand\Households\Urban\Lighting").MoveTo("Demand\Households\Rural")
Branches("Demand\Households\Urban\Lighting").CopyTo("Demand\Households\Rural", "Under")
Branches("Demand\Industry\Steel").MoveTo("Demand\Industry\Cement", "Before")
```

- **`MoveTo(Destination, [Position])`** moves the branch and returns it.
- **`CopyTo(Destination, [Position])`** copies the branch and returns the copy.
- **Destination** is a full branch name, `"ID=n"`, or a plain number, which is a branch ID.
- **Position** is `"Under"` (the default) or `"Before"`:
  - `"Under"` makes the branch the **last branch below** the destination.
  - `"Before"` puts it **beside** the destination, just above it, below the same parent.

To put a branch at a particular place among its new neighbors, either use `"Before"` with the
neighbor it should sit above, or move it `"Under"` the parent and then call `MoveUp()` on it as
many times as needed.

**To duplicate a branch beside itself**, copy it under its own parent:
`Branches("Demand\Households\Urban").CopyTo("Demand\Households")`. A branch cannot be copied or
moved to itself or to a branch below itself.

**Names.** Two branches below one parent cannot share a name. If the name is taken where the
branch lands, LEAP changes the name of the moved or copied branch so that it differs, by adding
a number (`Lighting #2`). Read the `name` in the reply, tell the user, and rename the branch if
they want another name
(`api_set` of `Branches("...").Name`).

**Order only.** To change the order of a branch among its present neighbors, `MoveUp()` and
`MoveDown()` are simpler: one place per call, and they do nothing at the top or the bottom.

## Where a branch may go

LEAP has strict rules about which branches may sit below or beside which others. The methods
apply exactly the rules the tree applies when the user drags a branch, and nothing is asked:
where the tree would refuse, the call fails and says why. **Do not try to work around a refusal**
(by deleting and rebuilding, say): report it. The reason is nearly always that the model's
structure does not allow that arrangement.

The main rules:

| Branch | May go |
|---|---|
| Demand category (sector, subsector, end use) | under Demand or another category; beside another category or a technology, where that parent allows it |
| Demand technology | under a category that can hold technologies; beside another technology or category |
| Key assumption, key assumption category | under Key Assumptions or a category of them; a key assumption also beside another |
| Indicator, indicator category | under Indicators or a category of them |
| Non-energy effect, its category | under a non-energy category; an effect also beside another |
| Transformation module | beside another module, or under Transformation (it goes last) |
| Transformation process | under the Processes folder of a module; beside another process |
| Feedstock fuel, auxiliary fuel | under the matching folder of a process; beside another of its kind |
| Emission factor (effect) below a technology | under a demand technology (energy-based methods only) or a demand fuel; beside another |
| Emission factor below a process | under a feedstock or auxiliary fuel; beside another |

For demand branches the detailed rules depend on the demand method of the branches involved: a
category that already holds technologies analysed one way may not accept a branch analysed
another way, and stock-turnover and transport branches have rules of their own. LEAP's refusal
names the rule that was broken. `get_branch` on the destination shows its type and method.

Never movable or copyable: **locked branches, the top-level branches** (Key Assumptions, Demand,
Transformation, Resources and the rest), **the fixed folders LEAP makes itself** (Processes,
Output Fuels, Feedstock Fuels and so on) **and output fuels**. Resources and land-type branches
follow the fuels and land types of the area and are not rearranged this way.

**Moving a Transformation module changes the order in which modules are calculated**, and so the
results: the order of modules in the tree is the order of the energy system, from the modules
nearest final demand to those nearest primary resources. Say so to the user before moving one,
and compare results before and after.

Both branches must be shown in the tree. A branch that is hidden, or left out by the tree filter,
is refused: ask the user to show it.

## After the move or copy

1. `get_branch` on the branch returned: its full name is the new place, and for a copy the
   branches below it are there too (`get_branches` below it).
2. Check one or two expressions with `get_expression`, in a scenario other than Current Accounts
   as well: they should match the original.
3. Fix what the move changed around it: shares in the group it left and the group it joined; for
   a copy, whatever was the point of copying (a copy is identical to the original until edited,
   so a copied sector doubles that sector's demand until its activity levels are changed).
4. `calculate`, and compare a headline result with its value before (`get_values`). A pure move
   within Demand should leave totals unchanged; a copy adds to them; a module move may change
   them.
5. Tell the user what was done, and that it is not saved until they save. `get_changes` lists
   the call.

## What the user can do by hand

In the Analysis view's tree:

- **Drag** a branch onto another to move it; hold **Ctrl** while dragging to copy it. LEAP asks
  whether it should go before or under where both are allowed.
- **Cut** (Ctrl+X, or the tree's right-click menu) marks a branch, and those below it, to be
  moved: they are shown faded until **Paste** (Ctrl+V) on the destination moves them. Esc, or
  editing the marked branch, cancels the cut. Nothing changes until the paste.
- **Copy** (Ctrl+C) then **Paste** copies. A branch copied in one area can be pasted into
  another area, which the API methods do not do.

## Limits

- One branch (with everything below it) per call. For several, call once for each, and check
  after each.
- Within the open area only. To bring branches from another area the user copies them there and
  pastes them in the tree here.
- Not during a bulk update, not while LEAP is calculating, not in an area open for reading only.
