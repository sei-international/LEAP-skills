# LEAP skills for AI assistants

Skills are short instruction files that teach an AI assistant how to do a kind of work well.
These skills teach an assistant how to work with [LEAP](https://leap.sei.org), the Low Emissions
Analysis Platform from the Stockholm Environment Institute (SEI), through LEAP's MCP server:
how to start a new area, read a model, write expressions, build scenarios, model transport and
non-energy emissions, read results and the energy balance, write a report and more.

Each skill is a folder with a `SKILL.md` file and sometimes a `references/` folder, in the open
[Agent Skills](https://agentskills.io) format that Claude Code, Claude.ai, OpenAI Codex,
Google Antigravity and other tools read. The skills complement the LEAP MCP server: the server's
own guide says how to call its tools; a skill says how to do a modeling task with them.

## What you need

- **LEAP 2027.1.0.0 or later.** Earlier versions lack tools and tool fixes the skills rely on.
- In LEAP, switch on **Allow AI assistants to interact with LEAP using LEAP's MCP Server**
  (Settings, Scripts & AI tab) and connect your assistant to the server as the LEAP help describes.
- An area open in LEAP while you work.

The skills never change what the assistant is allowed to do: LEAP's own access setting decides
whether an assistant may read, change or calculate the model.

## Using the skills

**Most LEAP users need nothing from this page.** LEAP installs the `leap-core` and `leap-advanced` skills
with the program and places them where Claude Code, Codex and Google Antigravity look, under your own user folder,
the first time each LEAP version starts. The switch **Enable LEAP AI skills** on LEAP's
Settings, Scripts & AI tab turns them on and off. LEAP's MCP server also offers every skill as a
prompt, so an assistant connected to LEAP can use them without any files at all. Come here when
you want the latest skills between LEAP releases, the contributed skills in `leap-community`, or
to use the skills in Claude.ai.

### Claude Code

The repository is a Claude Code plugin marketplace with three plugins: `leap-core` (reviewed and
tested skills for everyday work), `leap-advanced` (reviewed and tested skills for specialist
subjects) and `leap-community` (contributed skills awaiting review). In a Claude Code
session:

```
/plugin marketplace add sei-international/LEAP-skills
/plugin install leap-core@LEAP-skills
/plugin install leap-advanced@LEAP-skills
```

Each install command opens the plugin's details, where you pick a scope and install. From a
shell, without a session:

```
claude plugin marketplace add sei-international/LEAP-skills
claude plugin install leap-core@LEAP-skills
claude plugin install leap-advanced@LEAP-skills
```

In the Claude desktop app, add the marketplace the same way in a local session, then use the
**+** button next to the prompt box, **Add plugins**, to install from it.

To try one skill without the plugin, copy its folder into `.claude/skills/` of a project or into
`~/.claude/skills/` and start a new session.

Once installed, Claude picks the right skill from your question on its own: "what is in this
model?" uses `leap-orientation`, "add a scenario with 30% electric cars by 2040" uses
`leap-build-scenario`. To call one by name, type `/` and the skill name at the start of your
message, with the request after it:

```
/leap-orientation
/leap-results what was electricity demand in 2040 in the Mitigation scenario?
/leap-model-review check this area before I send it
```

Typing `/` alone lists every skill and command available. If two installed plugins carry a skill
of the same name, Claude Code asks which, or you write the plugin name in front:
`/leap-core:leap-orientation`.

### Claude.ai and the Claude desktop app

1. Zip one skill folder (for example `leap-orientation/`, with `SKILL.md` inside it). The folder
   name must stay the skill name.
2. In Claude.ai go to **Customize**, then **Skills** (claude.ai/customize/skills), click **+**,
   **Create skill**, **Upload a skill**, and upload the zip. Skills need **Code execution and file
   creation** switched on under Settings, Capabilities.
3. The skill is then on for your account. The desktop app and Cowork read the same list:
   **Customize** in the desktop app's sidebar shows it.

### Codex, Google Antigravity and other tools

These tools read the same `SKILL.md` format. Copy the skill folder (not the zip) into the tool's
skills directory and restart the tool. The directory name differs by tool; its documentation
names it (for example a `skills/` folder under the tool's configuration directory, or the
project's `.agents/skills/` folder).

### ChatGPT

ChatGPT does not read skill files. Open the skill's `SKILL.md`, copy the text below the front
matter, and paste it as the instructions of a ChatGPT project (or a custom GPT) that is
connected to LEAP's MCP server.

## The skills

| Skill | Plugin | What it covers |
|---|---|---|
| `leap-orientation` | core | Reading an unfamiliar area before doing anything: status, years, scenario tree, demand and supply structure, a few anchoring numbers, a written summary. |
| `leap-expressions` | core | Writing, reading and fixing expressions: finding the right cell, Current Accounts versus scenarios, the implicit base-year value, shares and scales, references, checking after entry. |
| `leap-build-scenario` | core | A policy or sensitivity scenario from agreement on what changes, through `add_scenario` and `set_expressions`, to calculation and a comparison against the baseline. |
| `leap-demand-modeling` | core | The four demand methods and how to recognize them; reading a demand result back to its drivers; changing shares, intensities and stock data; adding branches; checks. |
| `leap-demand-structures` | advanced | How to structure a demand tree: top-down to bottom-up, branch properties, balance data in user variables, final versus useful energy, technology-share approaches, the hybrid historical/projection pattern with calibration, template regions. |
| `leap-transformation` | core | Modules, processes and fuels; the capacity, dispatch and reserve-margin variables; why a plant does not generate; adding capacity; load shapes; checks. |
| `leap-results` | core | Which tool answers which question; result variable names, filters, units; putting views on screen; presenting numbers honestly. |
| `leap-reporting` | core | From a calculated model to a report: chart set, favorites and overviews, exports, consistent units, writing the text. |
| `leap-data-from-spreadsheet` | core | Mapping a table to cells, unit and scale conversion, bulk entry into Current Accounts, calibration against the Energy Balance. |
| `leap-troubleshooting` | core | From LEAP's message to the cell: calculation errors, stale or odd results, Transformation and emissions gaps, optimization infeasibility, tool refusals, slow calculations. |
| `leap-api-scripting` | core | Reaching the rest of LEAP through `api_describe`, `api_get`, `api_set` and `api_call`, and writing VBScript or Python scripts for the Script Editor or outside LEAP. |
| `leap-lcds` | core | The LEAP Cloud Data Server: its data sets, the web service that lists and retrieves them, and the LEAP expression that links to a series. |
| `leap-copy-move-branches` | core | Moving, copying and reordering branches in the tree with Branch.MoveTo, CopyTo, MoveUp and MoveDown: what travels with a branch, where each kind may go, and checks afterward. |
| `leap-milestones` | advanced | Milestones on Results charts: what they are, listing, adding, changing and removing them, and the chart options that show them. |
| `leap-uncertainty` | advanced | Stochastic (Monte Carlo-style) analysis: Vary and VaryGroup, the stochastic settings, running samples, reading statistics and percentiles. |
| `leap-costs` | core | Cost data, costing settings and the cost boundary, social cost and cost-benefit results, MACC and levelized costs. |
| `leap-emissions` | core | Emission factors and effect branches, GWP sets, non-energy effects, environment results, and the IBC air-pollution and health add-on. |
| `leap-optimization` | advanced | Least-cost optimization with NEMO: modes, requirements, data, constraints, reading results, the infeasibility routine. |
| `leap-multi-region` | advanced | Regions, a template region, region inheritance and groups, hiding branches by region, trade and transmission between regions, reading results per region or summed. |
| `leap-model-review` | core | A read-only audit checklist for a whole area before it is used for a report, with a findings list. |
| `leap-load-shapes` | advanced | Time slices, load shapes and yearly shapes, how dispatch uses them, reading time-sliced results. |
| `leap-tags-indicators` | advanced | Tags and tag filters, indicator branches, user variables, for custom groupings and reporting. |
| `leap-user-variables` | advanced | Defining user variables, units, visibility by branch type, tree position, tags and scenario, categories and colors, limits, Key Assumptions versus user variables, reading them in Results. |
| `leap-new-area` | core | Starting a new area: what to ask first, `create_area`, years, scope, units and fuels, a first Demand structure and module, a baseline, a first calculation and balance check. |
| `leap-scenarios` | core | The scenario tree as a whole: inheritance, additional scenarios and packages of measures, adding, renaming and deleting, which scenarios are calculated, housekeeping. |
| `leap-versions-backup` | core | Saved and unsaved changes, saving a version before large changes, going back to one with `revert_version`, backups and sharing (the user's part), the log of changes. |
| `leap-energy-balance` | core | Reading the Energy Balance: rows, columns and signs, putting it on screen and reading it, checking the base year against national statistics, tracing a wrong cell. |
| `leap-resources-trade` | advanced | Resources, reserves and yields, imports and exports, unmet requirements, how module import and shortfall rules reach Resources, reading where a fuel came from. |
| `leap-fuels` | core | The fuels of an area: properties and what each is used for, the fuel of a branch, adding a fuel by copying one, renaming and deleting, fuel groups. |
| `leap-units` | core | Units, scaling factors and per-units of variables, converting results, what a unit change does and does not convert, units in expressions, the usual factor errors. |
| `leap-transport` | advanced | Transport in depth: choosing activity analysis or vehicle stock turnover, the stock, sales, mileage and fuel economy variables, lifecycle profiles, calibration, policies, results. |
| `leap-non-energy` | advanced | Emissions that do not come from burning fuel: the Non Energy part of the tree, effect loadings, an IPCC-sector structure, results beside energy emissions, costs. |

Every skill was tried in a fresh assistant session on a sample area (Freedonia, which ships with
LEAP, or a larger model where the subject needed one) and revised from the findings. Each
file's `tested-on` line in the front matter says what was and was not exercised. All are still
marked `draft for review`; please report what does not work.

## Outside services

The skills hold no programs and send nothing anywhere by themselves. They tell an assistant how
to use LEAP's MCP server, which is part of LEAP and runs on your own computer.

One skill, `leap-lcds`, also describes the LEAP Cloud Data Server, SEI's public web service of
open national statistics at `https://leap.sei.org/dataserver/dataserver.dll`. An assistant
following it may send requests to that address. A request names a data set, a country and the
series wanted; it carries nothing from your model. No key or account is needed. The server
keeps a log of the requests it receives, for more than 30 days.

## Repository layout

```
.claude-plugin/marketplace.json     the marketplace: lists the three plugins
plugins/leap-core/                  reviewed and tested skills for everyday work
plugins/leap-advanced/              reviewed and tested skills for specialist subjects
plugins/leap-community/             contributed skills, awaiting review
scripts/validate_skills.py          the check that runs on every pull request
```

## Contributing

Corrections and new skills are welcome. [CONTRIBUTING.md](CONTRIBUTING.md) explains the format,
the writing rules, how to test on a sample area, and how a contribution moves from
`leap-community` to `leap-core`.

## License

The skills in this repository are released by the Stockholm Environment Institute under the
[Apache License, Version 2.0](https://www.apache.org/licenses/LICENSE-2.0): see [LICENSE](LICENSE).
You may copy, change and share them, and build on them, as long as you keep the copyright and
license notices and say what you changed. The license covers these files only, not LEAP itself.

## Credits

This page is maintained by Charlie Heaps of SEI (charlie.heaps@sei.org). It was written and
developed with the support of Claude by Anthropic.
