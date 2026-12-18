---
name: leap-transport
description: Model the transport sector in depth in a LEAP area through the LEAP MCP tools. Use when the user asks how to model transport, vehicles, a vehicle fleet or vehicle stock, cars, trucks, buses, rail, aviation or shipping, passenger-km or tonne-km, mode shares or mode shift, vehicle sales, survival or scrappage, mileage (vehicle-km), fuel economy or a fuel economy standard, electric vehicle (EV) sales shares, biofuel blending, why transport fuel use does not match the energy balance, or which method to use for transport (activity analysis or stock turnover). Covers choosing the method for each part of transport, every variable of a Transport Analysis branch and where it is entered, lifecycle profiles, how LEAP calculates stocks, vehicle-km and energy by vintage, base-year calibration, where each transport policy is entered, vehicle emission factors, the results to read, adding vehicle branches, checks and common mistakes.
metadata:
  author: Stockholm Environment Institute
  leap-version: "2027.0 or later"
  mcp-tools: leap_status, get_area, get_branches, find_branches, get_branch, get_expression, get_values, get_notes, list_fuels, set_expression, set_expressions, set_notes, add_scenario, calculate, api_describe, api_get, api_call, search_help, read_help_topic
  tested-on: "LEAP 2027.0.0.13, Freedonia, 2026-12-18"
  status: draft for review
---

# Transport in LEAP

Transport can be modeled two ways in LEAP, and one area may use both: ordinary activity analysis
(passenger-km or tonne-km times energy per unit) and Transport Analysis, a stock turnover of
vehicles (vehicles times distance per vehicle times fuel economy). The help topics "Transport
Analysis", "Transport Analysis Calculations", "Stock Turnover Analysis" and "Lifecycle Profiles"
are the reference: read the one you need with `read_help_topic` before explaining it. The four
demand methods in general are in **leap-demand-modeling** and the shape of a demand tree in
**leap-demand-structures**; this skill does not repeat them.

## 1. Which method for which part of transport

Read the method from the branch, never from its name: `get_branch` on a technology shows
Final Energy Intensity (activity analysis) or Stock, Sales and, on the fuel branch below it,
Mileage and Fuel Economy (Transport Analysis).

| The user has | Use | Tree |
|---|---|---|
| Fuel sold to transport from the energy balance, no travel data | Activity analysis, top-down by fuel (leap-demand-structures, structure a) | `Transport` → one technology per fuel |
| Passenger-km and tonne-km by mode, energy per passenger-km or tonne-km | Activity analysis | `Passenger` (passenger-km, often per person × population) → modes (shares) → technologies by fuel (shares), Final Energy Intensity at each |
| A vehicle registry (stock by type), yearly sales or an age distribution, km per vehicle, fuel economy of new vehicles | Transport Analysis | categories by vehicle type → one Transport Analysis technology per vehicle and fuel |

- Road vehicles are where stock turnover earns its data: standards and electric vehicles act
  on new sales and reach the fleet slowly. Rail, air and water are usually activity analysis
  (data come as passenger-km, tonne-km or fuel). Passenger and freight are separate branches
  with separate activities (passenger-km, tonne-km).
- The two methods may sit side by side as categories: the help's own example is a Road
  category by stock turnover next to a Rail category by activity level. Inside one folder all
  technologies must use the same method (section 10).
- A Transport Analysis has no passenger-km: its activity is vehicles and km per vehicle.
  Passenger-km or tonne-km must then be worked out from `Vehicle Distance` and an occupancy
  or load factor (an indicator or user variable; leap-tags-indicators).
- Without a base-year stock, sales and a survival profile, do not choose stock turnover.

## 2. The branches of a Transport Analysis

```
Demand\...\Cars                 category
  Gasoline Car                  technology, Transport Analysis (the vehicle icon)
    Gasoline                    fuel branch: LEAP makes the first one with the technology
      Carbon Dioxide ...        effect branches (emission factors)
```

A technology's fuel is a branch below it, and fuel economy and mileage are entered there. A
technology may have more than one fuel branch (the user adds one in the tree); `Device
Share` then splits the vehicles among the fuels. `get_branches` with `parent` the technology
and `depth` 0 shows the fuel and effect branches. Stocks and sales are entered in one of two
ways, set for the area by "Top-down sales and stock data" on the Calculations tab of Settings
(`api_get` `AreaSetting("TopDownSalesData")`):

- **Bottom-up** (box clear): Stock and Sales at each vehicle technology.
- **Top-down** (box ticked): total Stock and Sales at the branch directly below Demand, and
  `Stock Share` and `Sales Share` (percent) at the branches below it, down to the technologies.

## 3. The variables

Take exact names from `get_branch`; these are LEAP's English names. "CA only": the variable
exists in Current Accounts only (`get_branch` with `scenario` "Current Accounts" shows it).

| At | Variable | Entered in | Meaning and unit |
|---|---|---|---|
| Technology | Stock | CA only | Number of vehicles, with a scale (thousand, million). Starts the calculation. For years before the First Sales Year: the stock at the end of the year, that year's sales included. For the First Sales Year: the stock at the start of the year, without that year's sales. Ignored after the First Sales Year. With the First Sales Year at the base year (the default), one number. Has a profile: the Stock Vintage Profile. |
| Technology | First Sales Year | CA only | The first year in which Sales drive the stock. Default: the base year. LEAP refuses a year before the base year, or on or after the first scenario year. |
| Technology | Sales | CA and scenarios | Vehicles added in each year, with its own scale. Ignored before the First Sales Year. Has a profile: the Survival Profile. |
| Technology | Scrappage | CA and scenarios | Number of vehicles scrapped early in a year, beyond normal retirement. Ignored before the First Sales Year. |
| Technology | Max Scrappage Fraction | CA and scenarios | Percent of any one vintage that may be scrapped in a year. Default 100. |
| Technology | Fraction of Scrapped Replaced | CA and scenarios | Percent of scrapped vehicles replaced at once by new ones at the same branch, on top of Sales. Default 100. |
| Technology | Retirements; Stock in scenarios | calculated | Shown with the expression `<Calculated>`. |
| Technology or category | Stock Share (CA only), Sales Share | top-down only | Percent of the stock or sales of the branch above. Each set sums to 100. |
| Fuel branch | Device Share | CA and scenarios | Percent of the technology's vehicles using this fuel. 100 for a single fuel; the fuel branches of one technology sum to 100. |
| Fuel branch | Fuel Economy | CA and scenarios | **Rated fuel economy of newly added vehicles**, in the branch's fuel economy unit. Has a profile (how it worsens with age). |
| Fuel branch | Fuel Economy Correction Factor | CA and scenarios | A factor applied to the whole stock in each year to turn rated into on-road fuel economy. Default 1; the help gives about 0.8 for U.S. rated miles per gallon. |
| Fuel branch | Mileage | CA and scenarios | **Distance per vehicle per year for newly added vehicles** (not the fleet total), in a distance unit with a scale. Has a profile (how it changes with age). |
| Fuel branch | Mileage Correction Factor | CA and scenarios | A factor applied to the mileage of all vehicles in each year, for rebound and other effects that reach the whole fleet. |
| Fuel branch | Avg Rated Fuel Economy, Final On-Road Fuel Economy, Average Mileage, Final On-Road Mileage | calculated | Stock averages LEAP works out from the vintages. Never set them. |
| Effect branch | New Device Environmental Loading | CA and scenarios | Emission factor of newly added vehicles; `Avg Environmental Loading` is calculated (section 8). |

Scenario values of Fuel Economy, Mileage and the emission factor describe the vehicles sold in
that year. LEAP keeps each vintage's value and works out the fleet average. For Current
Accounts the help warns: one number means every older vintage had the same value, so enter
history with `Interp` where it is known, or the base-year fleet average will be too good.

**Units.** Each is chosen in Current Accounts in the Analysis view and applies to all scenarios:

- Stock, Sales, Scrappage: vehicles, each with its own scale. Read the unit of each in
  `get_branch`, every time. Mileage: a distance unit with a scale, per vehicle per year.
- Fuel Economy: LEAP's fuel economy units. The help names miles per gallon (U.S. and U.K.),
  liters per kilometer, liters per 100 km and kWh per 100 km; the source also has MJ per
  100 km, kilometers per liter and units for gaseous fuels (`api_get` `Units` lists the
  area's units). A new fuel branch starts in miles per U.S. gallon. Units may differ from
  branch to branch; LEAP converts.
- Direction: miles per gallon and km per liter rise as vehicles improve; liters per 100 km,
  kWh per 100 km and MJ per 100 km fall. Read the unit before writing any "20% better".
- Volume units convert to energy by a fixed factor that does not look at the branch's fuel (in
  the source, liters and gallons are gasoline unless the unit names another fuel). For other
  fuels pick a unit that names the fuel, or an energy unit, and do the hand check of section 5.

## 4. Lifecycle profiles

A lifecycle profile holds one percentage for each year of a vehicle's age. Profiles belong to
the area (General: Lifecycle Profiles) and are picked per variable and branch in the Current
Accounts data table, in the profile column beside the expression. **A profile is not named in
the expression.** `get_branch` and `get_expression` do not report which profile a variable
uses; ask the user, or have them read it from the table.

| Used for | Kind | Rules (LEAP checks them) |
|---|---|---|
| Stock (and Stock Share): the Stock Vintage Profile | Distribution: the share of the starting stock that is 1, 2, 3 ... years old | Year 0 is 0%; each value 0 to 100; must sum to 100% over the vintage years |
| Sales (and Sales Share): the Survival Profile | Aging: percent of a vintage still in use at each age | Year 0 is 100%; 0 to 100; never rises |
| Mileage | Aging: percent of the new-vehicle value | Year 0 is 100%; may rise or fall |
| Fuel Economy | Aging: percent of the new-vehicle value | Year 0 is 100%; constant or falling for miles per gallon, constant or rising for liters per 100 km |
| New Device Environmental Loading | Aging: percent of the new-vehicle factor | Year 0 is 100%; may rise or fall |

- The built-in **Constant** profile is the default: no change with age. A Constant survival
  profile means vehicles never retire: check it first when a stock only grows.
- A profile is cut off at the Number of Vintage Years (Settings: Years, 5 to 100; `api_get`
  `AreaSetting("MaxLifeCycleYears")`); a distribution profile that summed to 100% over more
  years then fails, with a message naming the profile.
- Reading: `api_get` `LifecycleProfiles` lists them; `LifecycleProfiles("Car Survival").Value(10)`
  is the percentage at age 10; `.Method` is 0 exponential, 1 data points, 2 linear, 3 growth
  rate. Making one (`LifecycleProfiles.Add`; see `api_describe`) needs "edit anything"
  access; assigning it to a variable is done by the user in the table.

## 5. How LEAP calculates

For each vehicle technology, year y and vintage v (the year the vehicles were added):

1. **Stock.** In the First Sales Year the Stock is spread over earlier vintages by the Stock
   Vintage Profile. Sales of year v enter as vintage v. Stock of vintage v in year y = Sales
   in v × Survival at age (y - v), and the starting vintages decline by the same profile.
   Stock in y = the sum over vintages. Retirements are what the Survival Profile removes.
3. **Scrappage** in a year is taken from the oldest vintage first, up to the Max Scrappage
   Fraction of each, until the number is reached; the replaced fraction is added to new sales.
4. **Fuel economy** of vintage v in year y = Fuel Economy entered for year v × its profile at
   age (y - v). The stock average is weighted by vintage stock and mileage, then multiplied by
   the Fuel Economy Correction Factor to give on-road fuel economy.
5. **Mileage** of vintage v in year y = Mileage entered for year v × its profile at that age;
   the stock average times the Mileage Correction Factor is the final on-road mileage.
6. **Energy** by fuel = Stock × Device Share × final on-road mileage × on-road fuel economy,
   in energy per distance. Vehicle distance = Stock × mileage.
7. **Emissions**: energy × factor per unit of energy, or vehicle distance × factor per
   vehicle-km, each built from vintage factors and their profile (section 8).

Hand check for one technology and year, from `get_values`: `Device Stocks` × `Stock Average
Vehicle Mileage` × `Stock Average Fuel Economy` (as energy per km) = `Final Energy Demand`.

## 6. Base-year calibration against the energy balance

Stock × mileage × fuel economy, summed over vehicles, should reproduce the fuel sold to
transport in the national energy balance. **leap-energy-balance** covers the balance in LEAP;
**leap-demand-structures** sections 3 and 7 cover holding balance data in user variables and
calibrating a bottom-up tree. The same patterns apply here.

1. `get_values` `Final Energy Demand` at the Transport branch, baseline, base year, with
   `filter` `Fuel=Gasoline`, then each other fuel, in the balance's unit. Current Accounts has
   no stored results: read the base year of a scenario.
2. Compare with the balance's road, rail, air and water lines, fuel by fuel. Never change
   the balance to match the fleet; a gap that is left is reported as such.
3. Where they differ, the usual culprits, most likely first:
   - Mileage: distance per vehicle is usually the weakest number, so it is the usual and
     legitimate calibration lever; record the adjustment in the notes (`set_notes`).
   - Rated fuel economy entered as on-road, with the correction factor left at 1.
   - Registered vehicles that no longer run: the registry counts them, the road does not.
   - A scale (stock in thousands read as units), or the fuel economy unit (section 3).
   - One number for Fuel Economy in Current Accounts, so that old vintages look new; or a
     degradation profile that runs the wrong way for the unit.
   - Scope: the balance's gasoline also covers motorcycles, boats, off-road and fuel bought
     across the border; its diesel may sit under agriculture or construction; international
     aviation and marine bunkers are outside national totals.
   - Biofuel sold blended with gasoline or diesel and counted under either fuel.

## 7. Policies and where each is entered

See **leap-build-scenario** for the scenario itself and **leap-expressions** for the functions.
Read the baseline expression and unit first; every row is a scenario expression.

| Policy | Transport Analysis | Activity analysis |
|---|---|---|
| Fuel economy standard for new vehicles | `Fuel Economy` at the fuel branch, for example `BaselineValue * Interp(2027, 1, 2035, 0.8)` in liters per 100 km (multiply by more than 1 in miles per gallon). Not the correction factor. | `Final Energy Intensity` at the technology; it acts on the whole fleet at once, so phase it in by hand |
| Electric vehicle sales share | Bottom-up: `Sales` at each technology, written as total sales × share (a Key Assumption holding total sales keeps the set consistent). Top-down: `Sales Share` at the technologies, one neighbor `Remainder(100)` | Activity share at the technologies under the mode, one `Remainder(100)` |
| Mode shift | No single variable: fewer car sales or lower car mileage, with more bus or rail activity entered where those are modeled. Say what was assumed. | Mode shares of passenger-km or tonne-km, one `Remainder(100)` |
| Less travel | `Mileage Correction Factor` (reaches every vehicle in the year). `Mileage` reaches new vehicles only. | The absolute activity (passenger-km per person, tonne-km per unit of GDP) |
| Scrappage program | `Scrappage` (number per year), `Max Scrappage Fraction`, `Fraction of Scrapped Replaced` | Not available |
| Biofuel blending | LEAP has no variable called blending. A second fuel branch below the vehicle technology with `Device Share` (share of vehicles on each fuel; the set sums to 100), added by the user in the tree | A technology per fuel with activity shares, or a Category with Energy Intensity with `Fuel Share` at the technologies below (leap-demand-structures section 2) |

Blending can also be modeled on the supply side, as a module that makes the blended fuel from
two feedstock fuels (leap-transformation). Give the biofuel its own emission factors
(biogenic carbon dioxide is a separate effect; leap-emissions).

## 8. Emissions from vehicles

**leap-emissions** has the general rules. What differs in a Transport Analysis:

- Effect branches sit below the fuel branch of the vehicle technology.
- A factor may be per unit of energy consumed (right for carbon dioxide) or per unit of
  vehicle distance (how regulated pollutants are set). A distance factor's denominator must
  be vehicle-km or vehicle-mile; LEAP multiplies it by the total distance of all vehicles. On
  an effect branch `Property("EffectDataPerUnitType")` is 0 for energy and 3 for distance.
- The factor entered (`New Device Environmental Loading`) is that of newly added vehicles; LEAP
  works out the stock average, with an optional profile for how emissions worsen with age.
- Electricity and hydrogen have no tailpipe factors: their emissions arise in Transformation.

## 9. Results to read

Results exist only after `calculate` (`leap_status`). LEAP's result names differ from the
help page titles: take them from `get_branch` on the technology and on its fuel branch.

| Help page (Results Categories) | Result variable as LEAP names it | Notes |
|---|---|---|
| Stocks | `Device Stocks` | Vehicles at the end of each year; `filter` `Vintage=2020` for one vintage |
| Sales | `Device Sales` | Includes replacements of scrapped vehicles; also `Device Retirements`, `Device Scrappage` |
| Vehicle Mileage | `Vehicle Distance` (total distance), `Stock Average Vehicle Mileage`, `New Vehicle Mileage` (per vehicle) | Transport Analysis branches only |
| Stock Average On-Road Fuel Economy | `Stock Average Fuel Economy` | After the correction factor; ask for the unit the user thinks in |
| New Vehicle Rated Fuel Economy | `New Vehicle Fuel Economy` | What was entered for new vehicles |
| Final Energy Demand | `Final Energy Demand`, `filter` `Fuel=...` | leap-results for the rest |

An average fuel economy over several branches is totaled in energy per distance and then
converted; the help advises care with such averages.

## 10. Adding vehicle branches

Structural change: only when `leap_status` shows the user lets assistants edit anything.
leap-demand-modeling ("Adding branches") has the general route; for transport:

1. `get_branch` on the parent and its children. All technologies in one folder must use the
   same method; a stock or transport technology cannot have a category as a neighbor, nor a
   category holding them a technology. When LEAP refuses, report its reason; do not force it.
   **The method belongs to the whole line of categories above the technology**: adding a
   transport stock turnover technology switches every category above it (up to the sector) to
   that method, and those categories then lose their Activity Level. Where one of them holds a
   share beside neighbors that also hold shares, the neighbors' shares would no longer sum to
   100%, so LEAP refuses the new technology (and the same change of method on an existing
   one) and names the category. Do not work around the refusal: add the technology under a
   sector or subsector that already uses the method, or under a new one made for it beside
   the others at a level with no shares. Where LEAP allows the switch, deleting the new
   branch does not put the method back: `api_set` `Branches("...").Property("DMDMethod")` back
   to its old value (0 for activity analysis) on each category, from the top down, and check
   that Activity Level is back.
2. `api_call` `AddBranch("Demand\Transport\Passenger\Cars", "Electric Car", "Demand Technology",
   "Fuel=Electricity; dActivityDataDMDMethod=2")`. Method 0 is Activity Level, 1 Stock
   Turnover, 2 Transport Stock Turnover, 3 Total Energy. A category is `"Demand Category"`.
   `api_describe` with object `Branch` and filter `AddBranch` gives the full rules.
3. LEAP makes the fuel branch below it (Device Share 100, Fuel Economy 0 in miles per U.S.
   gallon, correction factor 1). `get_branch` on both, scenario "Current Accounts", shows
   the variables and units.
4. Units and scales are branch properties of the technology (`api_call`
   `Branches("...").PropertyNames()`: `StockScale`, `SalesScale`, `ScrappageScale`,
   `RetirementScale`, `FuelEconomyUnit`, `DMDMethod`, `FuelID`). The fuel branch has no
   properties of its own. Where `api_set` on a property is refused, the user picks the unit
   in Current Accounts.
5. Enter Current Accounts first (`set_expressions`): Stock, Sales, Mileage, Fuel Economy (a
   vehicle type new to the market has Stock 0). Ask the user to assign the survival and stock
   vintage profiles (section 4), then enter scenario Sales and Fuel Economy.
6. Effects: leap-emissions ("How factors are added"), with the fuel branch as the parent.
   `set_notes` on each new branch: what it is and where the numbers came from.

## 11. Checks

- `AreaSetting("TopDownSalesData")` read before looking for Stock and Sales.
- Sales Shares, Stock Shares and Device Shares each sum to 100 (LEAP's messages: "Sales shares
  (...) do not sum to 100%", "Device shares sum to ...").
- Scales of Stock and Sales read and consistent: stock ÷ sales is roughly the vehicle lifetime.
- Mileage is per vehicle, not the fleet total; Fuel Economy is above zero and its unit
  direction is known (LEAP warns when either is zero or less in the base or end year).
- Survival profile assigned and not Constant; stock vintage profile sums to 100%.
- First Sales Year on or after the base year and before the first scenario year.
- Results saved for every year (Settings: Years, "Results Every" 1; `api_get`
  `AreaSetting("ResultsEveryXYears")`): LEAP's stock turnover needs it.
- Base-year energy by fuel against the balance (section 6); the hand check of section 5.

## 12. Common mistakes

- Entering Stock in a scenario: it exists in Current Accounts only. Future stocks come from
  Sales and survival.
- Changing a stock-average or `<Calculated>` variable instead of new-vehicle values.
- Stock in thousands and Sales in units (or the reverse), so the fleet collapses or explodes.
- Changing Mileage to cut travel when the Mileage Correction Factor was meant.
- A fuel economy improvement written as × 0.8 in miles per gallon (worse, not better), or
  put into the correction factor, so the whole fleet changes at once.
- Stock for the First Sales Year entered with that year's sales in it: counted twice.
- Reading Device Share as a share of energy: it is a share of vehicles.

## Example

User: "In Freedonia, add a scenario where new cars use 20% less fuel by 2035. What does it
save?"

1. `leap_status` → area, results up to date, access. `get_area` → years, the baseline's name.
2. `get_branches` with `parent` `Demand\Transport`, `depth` 0 → Passenger and Freight and
   what lies below them. Read the names from the area; do not assume them.
3. `get_branch` on one car technology, `scenario` the baseline → the method. Stock or Sales:
   a Transport Analysis, step 4. Final Energy Intensity and no Stock: activity analysis, step 7.
4. Transport Analysis: `get_branches` below the technology → its fuel branch. `get_branch`
   on the fuel branch, baseline → Fuel Economy, its unit and expression. `get_values` Fuel
   Economy, baseline, base year to end year.
5. `add_scenario` under the baseline (a name and an abbreviation of up to 8 characters; see
   leap-build-scenario). `set_expressions` in it, for the fuel branch of each car technology
   that burns fuel: `BaselineValue * Interp(2025, 1, 2035, 0.8)` when the unit is liters per
   100 km; `BaselineValue * Interp(2025, 1, 2035, 1.25)` when it is miles per gallon or km per
   liter. Read back with `get_values`.
6. `calculate`; then `get_values` at the car category, both scenarios: `Final Energy Demand`
   with `filter` `Fuel=Gasoline`, `Stock Average Fuel Economy` and `New Vehicle Fuel Economy`
   at one fuel branch (names confirmed with `get_branch`). Report that new cars reach the 20% in
   2035 while the fleet average follows years later, and give the fuel saved by year.
7. Activity analysis: `get_expression` Final Energy Intensity at each car technology. There
   are no vintages, so say so, agree a fleet phase-in with the user (say 20% less by 2045),
   enter `BaselineValue * Interp(2025, 1, 2045, 0.8)`, calculate, and report as in step 6.
8. Tell the user what was entered and where, and that nothing is saved until they save.
