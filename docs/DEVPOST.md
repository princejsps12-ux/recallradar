# RecallRadar: Devpost submission text

Atlassian Codegeist 2026, category **Specialized Industries** (healthcare). Copy each block into the matching Devpost field.
Numbers marked with the file they come from are checked by tests in this repository; re-read them before submitting.

## Project name

RecallRadar

## Tagline (under 60 characters)

FDA device recalls, matched to your devices, with proof, in Jira

## Elevator pitch (about 200 characters)

RecallRadar compares FDA medical device recalls with the devices a hospital owns, says how sure each match is and why, and turns every match into a Jira task due by the recall's class.

## Video demo link

https://youtu.be/l23Pbz3uTGY (4:31)

## Inspiration

A device recall can mean serious harm or death. When the FDA recalls an infusion pump, a ventilator or a heart pump, the hospital that owns one has to find it: the right maker, the right model, and often the right serial number or lot, among thousands of devices. Clinical engineering teams do that by hand, from spreadsheets, against a feed that changes every week. A missed match is a patient-safety risk; a slow one is a compliance problem.

Those same clinical engineering and IT teams already run their work in Jira and Jira Service Management. The recall, the proof that a device is affected, and the follow-up task should live where the work is tracked, not in a spreadsheet next to it.

## What it does

RecallRadar is a Forge app that works in four places on one installation:

- **A dashboard and an issue panel in Jira.** "26 devices need action" (26 of the 30 demo devices on the live demo site on 7 Dec 2026, 70 tasks; the number follows the day's FDA data), the most serious first. Every match says how sure it is and why: *exact* (maker, model and the unit's serial or lot are all in the recall, or its UDI-DI is), *likely* (the product matches, check the unit) or *possible* (a related product, no task). A drawer shows each recall, what the FDA says is wrong, and the reason for the match.
- **Tasks that close the loop.** One click creates a Jira task per affected device and recall, in the project you choose, due 2 days out for Class I and 7 for Class II and III, with the ward, the reason and a link to the FDA record. Never twice for the same pair (it checks Jira itself). A **Progress** tab shows how much is resolved, by recall and by ward, from Jira's own status.
- **Daily alerts.** Every day it checks again. When a recall *starts* to affect a device, it creates the task (as the app) and posts one comment. The first look is a baseline, so switching it on never floods a project.
- **A Rovo agent and MCP tools.** The *RecallRadar Assistant* answers from the saved check, with a list of the only recall numbers and device ids it may quote, and creates tasks only after a preview and a confirmation. The same tools are exposed over MCP, so Claude Desktop can ask "Are any of our infusion pumps recalled?" and get real recall numbers.

It reads teams and people from the **Teamwork Graph** (read-only) to say who handles a ward and how busy each person is, and uses the ward-to-team mapping to **route every new task to the owning team** (a team label and an "Owning team" line) and **escalate** it when that team already holds 10 open RecallRadar tasks. It writes one **Confluence** page per recall on request. Devices come from the demo hospital, a pasted spreadsheet (up to 1,000 devices, with a preview of how each column was read) or a **read-only import from a JSM Assets object type** (verified live on a demo site). A 1,030-device list was imported and checked live on the demo site (894 devices needed action, 2,342 matches).

## How we built it

- **Forge, Custom UI (React)** with Atlaskit components and design tokens only, so the dashboard follows Jira's light and dark themes. Resolvers for the page, a **queue consumer** (300 s) for the check because a UI function is cut off at 25 s, a **scheduled trigger** for the daily refresh and alerts, a **Rovo agent with six actions and a skill**, a **`rovo:mcp` module**, Forge storage (`@forge/kvs`) and the Jira, Confluence and Teamwork Graph APIs. Tasks are created as the signed-in person; only the daily alert acts as the app.
- **Pure logic, thin Forge shells.** Matching, UDI parsing, serial ranges, alert state, task rules and the rest are plain modules with injected storage and fetch, unit tested without Forge (800+ tests), type-checked from JSDoc (the core strictly), linted, and run in CI. A headless-Chrome preview harness serves the real production bundle under Forge's content policy and checks every screen in light, dark and phone width for policy violations, console errors and accessibility.
- **A matcher built on facts, not scores.** Eleven rules, UDI-DI first (a GS1 GTIN names the product version exactly, whoever sold it), then maker plus model plus the unit's serial, lot or range. It understands recalls that list several products (a lot of one never confirms another), recalls that leave units out ("except", "not affected"), umlauts, and companies that go by two names (BD and Becton Dickinson, Hill-Rom and Baxter).
- **Measured, not claimed.** `docs/ACCURACY.md` is generated from 48 real openFDA recalls and 3,438 labeled pairs, with the right answer decided before the matcher is asked. It never called a device *exact* when it was not, and no pair that needs a task was missed; every miss is named. A **head-to-head with a plain maker-or-model keyword search** on the same pairs: 57% precision and 57% recall for the keyword search, 100% and 100% for RecallRadar. The labels are the developer's, so this shows what the rules add on real recall wording, not field accuracy, and the page says so. When a recall itself leaves a unit out (a serial named after "excluding", or outside a clean range with no other wording that could cover it) the matcher drops it to *possible* (no task); anything doubtful stays *likely*.
- **Private by construction.** No patient data. The only thing that leaves Atlassian is searches to openFDA with manufacturer names, model names and UDI-DIs. Nothing about a person is stored (ids of devices and recalls only); the saved check is deleted after 24 hours.

## Challenges we ran into

- **A check that works on a laptop and dies on the platform.** Opened for the first time on a real site, the background check was killed for memory: one real recall has 8.9 million characters of serial numbers and the check held 50 MB of answers and split them into millions of words per device. We found it by running the app live, fixed it (each answer is used and released at once; texts are searched as text; matching went from 21 s to 2 s) and documented it.
- **Recalls are written for people.** One text names several products, each with its own lots, in sentences with no pattern; another says "all units except those with software 1.05.06.00". Our first rule for several products cut the text at every full stop and judged real recalls against the wrong lots. Adding real recalls to the evaluation found it, and it is fixed and guarded.
- **Concurrency without transactions.** Forge storage has no compare-and-set, so a lease lock and an atomic claim keep two writers from losing each other's updates; a record that cannot be read is never treated as empty.
- **A platform that is smaller than a laptop.** A Forge function is killed near 250 MB and runs 20 to 40 times slower than a laptop. Making the check fit took parsing each answer as it arrives, a cap on very long serial lists, a 45-second limit per request, and a matcher that compares each group of identical devices once (1,000 devices: 43 s to under 1 s locally).
- **A Teamwork Graph that suddenly refused everything.** Forge sent the installation's Jira site address as the query context; the graph wants the platform site address. Calling the same query from the browser console with each address found it, and the fix is one header.
- **Honest limits.** The Teamwork Graph is a preview API, a Forge UI function cannot run longer than 25 seconds, and the anonymous openFDA allowance is small; the README says what was not verified live.

## Accomplishments that we are proud of

- A matcher whose answer comes with a reason, whose "exact" has never been wrong on the evaluation set, and whose weaknesses are published instead of hidden.
- One installation that serves a Jira dashboard, an issue panel, a Rovo agent and an MCP server from the same data and the same code, with the same "never twice" and "never invented" rules in all four.
- A review loop that found real defects (memory, mixed saved results, a crashed lock holder, wordings that read "not affected" as "affected") and fixed them with tests.

## What we learned

Run it for real, early. Fakes have no memory limit, no slow network and no real error codes. And a measured "we do not know" beats a confident number: the accuracy page lists its own limits, and that is what made the matcher better.

## What's next

A validation with a real clinical-engineering team on a real device inventory (the labels today are the developer's); a CMMS connector next to the Assets import; a maker alias list that hospitals can extend; a history of progress over time; richer routing (rebalancing across teams by load and class, not one fixed limit).

## Built with

Atlassian Forge, Forge Custom UI, React, Atlaskit, Rovo agents and actions, Forge MCP (`rovo:mcp`), Jira Cloud REST API, Confluence REST API, Teamwork Graph, Forge storage (`@forge/kvs`), Forge queues and scheduled triggers, openFDA device enforcement API, Node.js, JSDoc with TypeScript checking, Puppeteer (preview harness), axe-core.

## Try it out

- Demo video (4:31): https://youtu.be/l23Pbz3uTGY
- Code: https://github.com/princejsps12-ux/recallradar
- Install link (production app; "Get app", then pick the site): https://developer.atlassian.com/console/install/2e0464e9-8b4a-4388-b224-b4f05eae484f?signature=AYABeO4RTK5WoBjofwC5LLmbhsYAAAADAAdhd3Mta21zAEthcm46YXdzOmttczp1cy13ZXN0LTI6NzA5NTg3ODM1MjQzOmtleS83MDVlZDY3MC1mNTdjLTQxYjUtOWY5Yi1lM2YyZGNjMTQ2ZTcAuAECAQB4CxqLTo9l4lqXuFjNim1xJM%2Bp%2F3TVP9xHS2BrU5DRRucBww%2B9LK1oIgu9liOwPhgsXAAAAH4wfAYJKoZIhvcNAQcGoG8wbQIBADBoBgkqhkiG9w0BBwEwHgYJYIZIAWUDBAEuMBEEDHKMnOskwi5OXx%2FzLgIBEIA7zuERvhMx7ShEsGkCJm5Z8hk9ed%2Bt7tGaDRXY7BfQDQgmbBI9ZRnlrKpIjin2Om5ZKyqwiB1JHcdqFnsAB2F3cy1rbXMAS2Fybjphd3M6a21zOmV1LXdlc3QtMTo3MDk1ODc4MzUyNDM6a2V5LzQ2MzBjZTZiLTAwYzMtNGRlMi04NzdiLTYyN2UyMDYwZTVjYwC4AQICAHi9bVMAkme4qVQX1fQHo6ePw3H40A7cGfz7yrmSfBWMXgGys7iVbyvKbXxP2R%2BERAnvAAAAfjB8BgkqhkiG9w0BBwagbzBtAgEAMGgGCSqGSIb3DQEHATAeBglghkgBZQMEAS4wEQQM%2FVNU%2BxfhXtpy4%2BeYAgEQgDsvKNiIJmQha%2FJR9MFVh%2BPee9MRb%2BS8yIpLzcQKBiEpJmV5m14bJnObCM285wbWwmXa80cIEai5oxRxNQAHYXdzLWttcwBLYXJuOmF3czprbXM6dXMtZWFzdC0xOjcwOTU4NzgzNTI0MzprZXkvNmMxMjBiYTAtNGNkNS00OTg1LWI4MmUtNDBhMDQ5NTJjYzU3ALgBAgIAeDYASx0XCjkny4iLV6vz%2BKtEGSGT6kdt0QRpkn6D%2FlVEATS%2Bkr01q3xokP63tO9y6hEAAAB%2BMHwGCSqGSIb3DQEHBqBvMG0CAQAwaAYJKoZIhvcNAQcBMB4GCWCGSAFlAwQBLjARBAydBB73g1k8hMBXv2oCARCAO39zZoIuJS%2BmBrVEmrJ6IgA8F1fJ1zjpKdaHLgS0A2U1ATDnB8LEBbE99JXX4bf6vnTBM2yrpM%2BXFlGLAgAAAAAMAAAQAAAAAAAAAAAAAAAAACbRvGQFLeROV2zy2GClH%2F%2F%2F%2F%2F%2F%2FAAAAAQAAAAAAAAAAAAAAAQAAADJywqnoXY3ILklDld%2FHhPDyQrscgOSY0SSFTsEKQ8eo%2B3drtTsSIsOcDlwi9SCsXCp%2FHu8jd30aniNvAEKK7u5gOqM%3D&product=jira&product=confluence
- A two-minute walkthrough: the README, section "Judge path (2 minutes)".
- Demo hospital: open **Apps**, **RecallRadar**, **Load demo hospital**. No account elsewhere is needed; Rovo and Confluence are optional.
- Test data: the 30 demo devices use real manufacturer and model names from actual recalls.

## Setup instructions for judges

About ten minutes. You need a Jira Cloud site where you are a **site admin** (to install the app) and a **Jira administrator** (to load or import devices: the device list is shared by the whole site). A site you create for judging has both.

**Production app on your site versus the video.** The install link installs the **production** app: the same code as the video, nothing is preloaded. The video was recorded on a Forge demo site that already had Rovo, JSM Assets, a Jira team and the demo hospital loaded. On a fresh site:

| Feature | On a fresh site |
| --- | --- |
| Dashboard, demo hospital, matches, drawer, tasks, issue panel, Progress tab, daily alerts | Work as in the video. The counts follow the day's FDA data, so they may differ from the video's 26 devices and 70 tasks. |
| Rovo agent (*RecallRadar Assistant*) | Only if your site has Rovo. If **Ask Rovo** is missing, the agent cannot appear; see scene 6 of the video. |
| Ward teams, "Who handles this ward", routing to a team | Only if you are a member of at least one team. A new site has none: create one first (Jira, **Teams** in the left sidebar, **Create team**, add yourself). |
| Read devices from JSM Assets | Only if the site has Jira Service Management with Assets and an object type with device fields. Otherwise use **Load demo hospital** or paste a spreadsheet. |
| Confluence recall pages | Only if the site has Confluence and you ticked it at install (or connect it later; see `docs/INSTALLATION.md`). |
| MCP from Claude Desktop or another client | Only after a site admin switches on the app's tools (step 8). |

1. **Install.** Open the install link above (production app), click **Get app**, pick your site and approve the permissions. The list is long (Jira, Confluence, Teamwork Graph, Assets, storage, and calls to `api.fda.gov`); every scope is explained in the README, section "Permissions". Jira is required; tick **Confluence** too if you want recall pages.
2. **Load the demo hospital.** In Jira, left sidebar, **Apps**, **RecallRadar** (if it is not listed yet, reload Jira once after installing). The first screen is **Welcome to RecallRadar** with three steps and **Load demo hospital**. Click it (30 devices with real manufacturer and model names). The check against three years of FDA recalls runs in the background and takes about 35 seconds; the page shows "Checked N of M FDA searches" and grey placeholders until it is done. If you are not a Jira administrator, the welcome screen says so and the button does nothing for you.
3. **Read the result.** The headline says how many devices need action (26 of 30 on 7 Dec 2026; it follows the day's FDA data), with the Class I count. A blue note "Some older recalls may be missing" is expected: some searches have more than 100 matching recalls. Click a device in **Do this first** (for example **Impella Controller**): the drawer shows each recall, what the FDA says is wrong, and the reason it matched.
4. **Create tasks.** Choose a project in **Create tasks in project** (any project with a **Task** work type; a new software or business project has one), click **Create all N tasks...** and confirm. One task per affected device and recall, due in 2 days for Class I and 7 for Class II and III, never twice for the same pair. Open one from the Jira search `labels = recallradar`.
5. **Ask Rovo** (sites with Rovo only): **Ask Rovo** in the top bar, open the agent list and pick **RecallRadar Assistant**, ask "Which Cath Lab devices have open Class I recalls?". Ask it to create the tasks: it shows a preview first and creates only what you confirm.
6. **Teamwork Graph** (optional; you must be a member of at least one team, see the table above): **Ward teams** tab on the dashboard, choose a team for **Cath Lab**; open a Cath Lab device and click **Who handles this ward**. New tasks for that ward are labelled for the team.
7. **Daily alerts** (optional): **...** menu, **Daily alerts...**, switch on, choose the project, **Save**. Saving checks that the app may create work items in that project. Nothing is created now: the current matches are the starting point, and only a recall that starts to affect a device later gets its task (and one comment, if you name an issue), so during judging you will see the setting, not an alert.
8. **MCP** (optional): a site admin switches on the app's tools (admin.atlassian.com, **Apps**, **Sites**, your site, **Connected apps**, RecallRadar, **View app details**, **Tools**); then connect an MCP client to `https://mcp.atlassian.com/forge/2e0464e9-8b4a-4388-b224-b4f05eae484f` and sign in. Full steps: `docs/mcp-demo.md` in the repository.
9. **Clean up.** Delete the test tasks with the Jira search `labels = recallradar`; **...**, **Remove devices** removes the demo hospital; uninstall from **Manage apps**.

## Bonus prizes

### Best Agents

The **RecallRadar Assistant** is a Rovo agent with six actions (`list_open_recalls`, `check_device`, `recall_details`, `create_remediation_tasks`, `create_recall_page`, `who_handles_ward`) and a `recall-triage` skill. It is built not to invent safety facts: every answer carries a **citations** list (the only recall numbers and device ids it may quote) and reads the hospital's saved check, never the open web. It writes only with consent: **create_remediation_tasks previews first** and creates exactly the previewed pairs with a one-use, 10-minute confirmation token, as the chatting user, never twice for the same device and recall, and nobody is assigned unless asked. Answers are grouped by device and open with the next action ("11 open recalls on 1 device in the Cath Lab; 9 tasks are still needed; shall I preview them?"). Shown in scene 6 of the video.

### Best app with Atlassian MCP

The same tools are exposed through a **`rovo:mcp` module**, so any MCP client can use RecallRadar once a site admin switches the tools on and the user signs in over OAuth: `list_open_recalls`, `check_device`, `who_handles_ward` (read-only) and `create_remediation_task` (one task for one recall and device, created as the calling user, exact or likely matches of open recalls only, never a duplicate, never assigning anyone). The bulk preview-and-confirm action is deliberately not exposed, because an MCP client shows and approves each call itself. Run live from Claude Desktop on 8 Dec 2026: "Are any of our infusion pumps recalled?" called `list_open_recalls` and answered with real FDA recall numbers and the hospital's device ids (scene 7 of the video).

### Best Teamwork Graph integration

RecallRadar **reads** the Teamwork Graph (four queries, as the signed-in person, nothing written and nothing about a person stored) and uses it to decide where recall work goes. Each hospital ward is mapped to an Atlassian team; **every new task for that ward is routed to the team** (a team label and an "Owning team" line), and **escalated** (an extra label and an explanation) when the team already holds 10 open RecallRadar tasks, counting the tasks planned in the same batch. In a device's details, **Who handles this ward** shows the team, the Jira project it works in and its lead, and each member's open work; the suggested assignee is the member with the fewest open RecallRadar tasks, and nobody is assigned unless a person says yes. The Rovo agent answers "Who handles the Cath Lab?" from the same graph. Routing was verified live (a Cath Lab task carried the team label); shown in scene 8 of the video.

## Notes for the judges

- **Not eligible for "Runs on Atlassian".** The app calls api.fda.gov, so it declares that egress.
- **What a judge must do:** install as a **Jira administrator** (the app asks for Teamwork Graph scopes, which an organization admin must approve); the first person to open **Apps, RecallRadar** loads the demo hospital; **Ward teams** needs the signed-in person to be in a team; **Rovo** needs a site with Rovo; **Confluence pages** need the optional Confluence connection; **MCP** needs the site admin to switch on the app's tools.
- **What was verified live and what was not:** see [docs/VERIFICATION.md](VERIFICATION.md). In short: the dashboard (light and dark), the background check (also on the production site), the daily alert (it created a task and a comment on its own), the 1,000-row import, the JSM Assets import, task routing to a team, the Teamwork Graph, the Rovo agent and Claude Desktop over MCP (read-only, scene 7 of the video) were run on a real site. Escalation at 10 open tasks and creating a task over MCP are covered by unit tests only.
- **Team and ownership:** Prince Pandey (solo).
