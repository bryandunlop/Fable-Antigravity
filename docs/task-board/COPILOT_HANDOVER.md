# Maintenance Task Board: handover for GitHub Copilot

- **From:** Bryan Dunlop, prepared with Claude (Anthropic), 9 Dec 2026.
- **Written against:** the maintenance shift lead's request "New Maintenance Board MyGFO Ideas" (condensed in section 3), the first-pass mockup `maintenance-workspace-mockup.html` (v2), and `CLAUDE.md` in the sandbox.
- **Status:** draft. The plan feeds a funding request to Bryan's VP, due **Mon 1 Feb 2027**. CEG's price is the request's main number, so the pricing request goes to CEG by **Fri 8 Jan 2027**.
- **Updated:** 9 Dec 2026, with Bryan's answers on the funding request, shift codes, the Tech Log's CAMP link, CAMP planners and connectivity (section 10.3).
- **Precedence:** if this file and the mockup disagree, this file wins. If either disagrees with `CLAUDE.md`, `CLAUDE.md` wins. Where production already does something differently, report it (section 9) rather than choosing.

## In short

- **Phase 1 (firm price):** a Task Board that replaces the hangar whiteboard and fills in the end-of-shift turnover. The turnover gains an Alerts section for roadblocks.
- **Phase 2 (priced now, built when each gate passes):**
  - The Tech Log feeds the board: new findings and CAMP work orders appear as tasks. Production's Tech Log is already linked to CAMP, so the board never calls CAMP itself.
  - CAMP's planner feature isn't available through the API, so this needs maintenance to build its fixes as CAMP work orders instead of planners.
  - Parts are typed once in myGFO and reused everywhere.
- **Phase 3 (budget placeholders):** a maintenance home page, a 72-hour timeline, and metrics.
- **Not in scope:**
  - IMS integration. CAMP's inventory system has no API.
  - Working work orders on the board. The Tech Log's work cards already do that.
  - Any sign-off or release on the board.
- **Your job:** report what production already has, then mock up v3, then draft the CEG request, then draft the VP funding request. Do them in that order.

## Contents

0. What is in this package
1. Rules for this task
2. The situation
3. The request
4. Roadmap
5. Scope to price
6. Guardrails
7. UI direction for mockup v3
8. The pricing and funding requests
9. The report you produce
10. Decisions and open questions
11. Glossary

## 0. What is in this package

| File | What it is | Use it for |
|---|---|---|
| `COPILOT_HANDOVER.md` | This file. It holds the request, roadmap, scope to price, UI direction and your instructions. | Everything |
| `maintenance-workspace-mockup.html` | The first-pass mockup (v2): one HTML file with fictional data. Bryan puts it next to this file. | Section 7: what to keep and what to fix. It does not define the scope. |
| The shift lead's original document | Bryan has it. Section 3 condenses it, and section 3.2 maps every ask. | Checking intent |

You can also read the sandbox, `bryandunlop/Fable-Antigravity` (public):

| Path | Why read it |
|---|---|
| `CLAUDE.md` | The hard rules for production. |
| `docs/vision/COPILOT_HANDOVER.md` (branch `claude/gfo-vision-roadmap`) | The earlier handover, which uses the same working method. |
| `docs/phase2-scope-reduction-request.md` (branch `claude/dev-proposal-review-u3r1bj`) | The shape of the last pricing request to CEG. Copy its structure. |
| `docs/CANONICAL_MAINTENANCE_SURFACE.md` | The sandbox already ended up with three overlapping maintenance surfaces. Don't add a fourth. |
| `src/components/MaintenanceBoard.tsx` | Sandbox copy of the legacy Maintenance Status Board, with its "New Task" button. |
| `src/components/TurndownForm.tsx`, `src/components/contexts/MaintenanceContext.tsx` | The sandbox shape of the turndown report: shift, facility checks, per-aircraft status, fuel on board, and notes sections. It has no parts list and no alerts. Production may differ. |
| `src/components/tech-log/` | The sandbox Tech Log. **Production's Tech Log is a 1:1 rebuild of it, already linked to CAMP and in beta.** These files are a fair map of production's structure; part A confirms where they differ. |
| `src/components/tech-log/pages/Planners.tsx`, `src/components/tech-log/engine/planner.ts`, `src/components/tech-log/types.ts` (`MaintenanceProject`) | Planners. A planner is a package of work for one tail, such as a 12- or 24-month inspection, prepared while the aircraft is away. It is off-ledger and can wrap CAMP work orders. Its states are Planning, In work, Paused (with a reason) and Archived. This is not CAMP's planner feature, which the team uses today and the API can't read (MQ-16). If production kept this page, it can group CAMP work orders into projects once the team moves to work orders (TL-02, an option). |
| `src/components/tech-log/pages/WorkQueue.tsx` | The cross-aircraft Tech Log work queue: new squawks, deferrals coming due, expired checks, open work orders. The board links to it and must not duplicate it (section 2). |
| `src/components/tech-log/pages/WorkCards.tsx`, `src/components/tech-log/pages/WorkCardDetail.tsx` | Work cards: a CAMP work order pulled in and worked step by step, with parts, labour and signing. This is where aircraft work is done; the board only links to it. |
| `src/components/tech-log/integration/campClient.ts`, `src/components/tech-log/integration/useIntegration.ts` | How the sandbox reaches CAMP. It uses documented operations (`GetWODetails`, `GetClosedWorkOrders`) and one faked operation (`listOpenWorkOrders`). Production replaced the fakes with a live link; part A5 says how. |

## Your job

Do these four parts in order. Stop after each one so Bryan can review.

1. **Report what production already has** (section 9, parts A to C).
   - The scope in section 5 assumes nothing exists, but production may already hold part of it.
   - v2's sidebar lists these screens as existing: Maintenance Board, Turndown Form, Turndown Reports, Maintenance Turnover, Fuel Farm Tracker.
   - Production's Tech Log is a 1:1 rebuild of the sandbox's. It is already linked to CAMP and is in beta. Phase 2 reads from it.
   - What exists changes the price, so this part comes first.
2. **Build mockup v3** of the Phase 1 screens in the P&G design system (section 7). v2 was clunky and unclear; section 7 says why and what to do instead.
3. **Draft the pricing request to CEG** (section 8, and section 9 part E). It must be specific enough for a firm price on Phase 1 and fixed prices on everything else.
4. **Draft the VP funding request** from CEG's quote (section 8.4, and section 9 part F).

## 1. Rules for this task

1. **The sandbox repository is public.**
   - Never write production source code, internal hostnames, tenant or client IDs, connection strings, credentials, personal data or other P&G-internal detail into it.
   - That covers commits, pull requests, comments and issues.
   - Your report and mockup live where Bryan tells you, inside P&G.
2. **Read and report. Change no production code.** The mockup is a separate artefact, not a change to production.
3. **Make no external calls.** No CAMP calls of any kind, not even to the sandbox, no IMS, no myairops and no vendor APIs.
4. **`CLAUDE.md` binds production.** Its NEVER rules are the floor. For this module the ones that matter most are:
   - Never invent a CAMP operation name.
   - CAMP calls in development and test go to the CAMP sandbox only.
   - myairops is read-only.
   - Secrets stay out of code and config.
5. **Don't pick a winner.** Where this file, the mockup and production disagree, list the disagreement as a question for Bryan (section 9 part C).
6. **Cite everything.** Every claim about code names a repository and a file path. Mark anything you inferred as unverified.
7. **Mockups use fictional data.** Use fictional people, tails (v2 uses N900XA to N903XA), part numbers and order numbers. Show a visible "fictional data" label.

## 2. The situation

**What the shift lead wants.**
- Today the maintenance shift runs off a whiteboard by the lead's desk. The lead writes the day's to-do list before the shift arrives.
- During the shift:
  - Techs' initials go next to the tasks they take.
  - A check mark goes on when a task is done.
  - Marker notes record fuel loads, MXP numbers, TechOps references and sales order numbers.
- At the end of the shift the whiteboard is what the lead types the turnover form from.
- The shift lead wants that whiteboard inside myGFO first. Next, they want it fed by the Tech Log and CAMP, and eventually by CAMP's inventory system (IMS).

**When.**
- 12 to 18 months of maintenance work has to be decided now.
- The plan becomes a funding request to Bryan's VP, due 1 Feb 2027. CEG's price is its main number, so the pricing request goes to CEG, the developer, by 8 Jan 2027.
- Nothing can stay "TBD". Anything uncertain becomes a priced option, a gated line or an exclusion (section 8).

**What is fixed.**
- **CAMP stays the airworthiness system of record.** myGFO is the record only at the moment of its own signature, in the Tech Log. The Task Board is neither: it is coordination.
- **IMS has no API.** Bryan confirmed in December 2026 that CAMP has no API for IMS at present.
  - Nothing can flow automatically from IMS into myGFO.
  - Sections 5.3 and 5.5 plan around this.
  - Revisit it only if CAMP announces an API.
- **Production is already linked to CAMP.** The Tech Log, rebuilt 1:1 from the sandbox's, pulls CAMP work orders. So the board needs no CAMP integration of its own: CAMP data reaches it only through the Tech Log (G4).
- **The Tech Log is in beta.** Anything that reads Tech Log data waits until it is out of beta.
- **CAMP planners can't reach myGFO.** The team builds its work in CAMP's planner feature today, and the API can't read planners.
  - Getting CAMP work onto the board automatically means maintenance builds its fixes as CAMP work orders instead, relearning part of CAMP (MQ-16).
  - Until then, the lead adds that work to the board by hand.
- **Connectivity.** The iPads have LTE, and the VPN requirement is being removed. Wi-Fi can also be extended to the fuel pit and ramp. So the board can be online-only (PD-8).
- **Shifts.** Maintenance runs a day shift and a PM shift, coded MXD and MXP: MX plus D or P.

**How the board relates to the Tech Log.**
- **The Tech Log is where aircraft work lives.** Its Work Queue lists open regulatory work across the fleet: squawks, deferrals coming due, open work orders. Work cards are where that work is done and signed.
- **The Task Board is the shift's plan: who is doing what today.**
  - It includes work the Tech Log never sees: fuelling, preflights, and hangar and office jobs.
  - It carries notes, roadblocks and parts.
  - It fills in the turnover.
- **The two stay separate.** Aircraft tasks on the board link back to the Tech Log. The board never replaces Tech Log records, never copies them and never changes them.

## 3. The request

### 3.1 In the shift lead's words, condensed

**Short term: a Task Board.**
- It sits on the maintenance home as its own tab on the left, and works like a shared whiteboard.
- The lead or manager creates tasks, or pulls them from CAMP, and activates them for the shift.
- Techs are assigned tasks or grab them.

**Their example day:**

| Area | Task | Priority |
|---|---|---|
| 1PG | Load charts | 2 |
| 2PG | Due list items | 3 |
| 3PG | Work 24-month MX planner | 2 |
| 5PG | Fuel to 20,000 lb | 3 |
| 5PG | Preflight and dispatch | 4 |
| 6PG | Receive and postflight | 3 |
| MISC | Fuel pit nozzle head | 2 |

Tasks are grouped by tail first, then sorted by priority within each group. The areas are tail, Hangar, Office and Misc.

**Creating a task:**
- **Type:** Aircraft, Hangar or Misc. For Aircraft, pick the tails. Several tails create separate tasks, one each.
- **Subject and description.**
- **Priority**, 1 to 5.
- **Creator:** a person, or "pulled from CAMP".
- **Recurring?**
  - If yes, the task is suggested next time someone types; "Preflig…" offers "Preflight 1PG".
  - If no, it never clutters the suggestions.
- **Optional deadline:** a date, before a preflight, or before shift change.

**Priority scale:**

| Priority | Meaning |
|---|---|
| 1 | Daily items such as floor cleaning or extra duties |
| 2 | Cleanliness, or when time allows |
| 3 | Needs doing today |
| 4 | Needs serious attention |
| 5 | AOG, all hands |

Priority can change after creation. Escalating or de-escalating asks whether the subject and description need updating. Their example: "Fuel pit nozzle head" at priority 2 becomes "Fuel pit hose rupture" at priority 4, because the pit is needed for flight operations.

**The row and card:**
- Initials of the point of contact.
- A status, such as "In work".
- "Click for more detail" opens the description and the tech notes.
- A parts block that feeds the turnover's parts list, and a part icon on the row.

**Handoff, done and roadblocks:**
- A task carried to the next shift shows "Handoff" instead of "In work".
- Completed tasks go into the shift turndown.
- **No "Blocked" status.** It would raise needless alarms upstairs. Instead there is a "roadblock" text box, for example "Need new hose. Old one burst."
  - Roadblocks flow into a new **Alerts** section of the turnover.
  - They carry over from shift to shift, so leadership doesn't have to ask for status.

**Mid term:**
- **Tech Log findings appear on the board automatically.** The work itself stays in the Tech Log; the board adds assignment and unofficial notes.
- **CAMP sends work orders or maintenance planners as one task each**, for example "Work N2PG MXP-123", not as 75 line items. (MXP is the PM maintenance shift's code; what the number counts is MQ-17.)

**Long term:**
- CAMP and IMS talk to myGFO.
- When a part is ordered through IMS, its details and sales order number appear in myGFO, the turndown and the part tracker.
- In their words: "The fewer times a technician has to type duplicate information, the better."

**Their markup of v2.** The shift lead marked up v2's Work board row to show what they want on it:
- A larger, bold subject.
- The area, the owner, the date and "Overdue".
- "Priority: 4" and "Recurring: N/A".
- An initials badge, an "In work" chip and "Click for more detail".

That markup is the clearest statement of what a row must show.

### 3.2 Where each ask lands

| # | The shift lead asked for | Where it lands | Phase |
|---|---|---|---|
| 1 | The whiteboard's to-do list in myGFO, as a Task Board tab on the maintenance home | TB-01 | 1 |
| 2 | The lead or manager creates tasks and activates them for the shift | TB-02, TB-04 | 1 |
| 3 | Initials next to a task; techs are assigned tasks or grab them | TB-05 | 1 |
| 4 | A check mark when done | TB-06 | 1 |
| 5 | Marker notes: fuel loads, MXP numbers, TechOps references, sales order numbers | TB-07 (notes and typed references), TB-12 (fuel on board) | 1 |
| 6 | Grouped by tail, Hangar, Office and Misc; tail first, then priority | TB-01 | 1 |
| 7 | Create form: type, tails (several tails make separate tasks), subject, description, priority, creator, deadline | TB-02 | 1 |
| 8 | Recurring tasks suggested while typing; one-off tasks never clutter the list | TB-03; OP-03 adds a one-tap daily routine | 1 |
| 9 | Priority 1 to 5 that can change; escalating asks to update the subject and description | TB-09 | 1 |
| 10 | The row shows initials, status, a part icon and more detail on click | TB-01, TB-05, TB-10 | 1 |
| 11 | A parts block that feeds the turnover's parts list | TB-10, TB-12 | 1 |
| 12 | A Handoff status for work carried to the next shift | TB-11 | 1 |
| 13 | Completed tasks go into the turndown | TB-12 | 1 |
| 14 | No Blocked status; a roadblock note instead | TB-08 | 1 |
| 15 | A turnover Alerts section; roadblocks carry over until cleared | TB-12 | 1 |
| 16 | The board, not the whiteboard, is what the turnover is filled from | TB-12 | 1 |
| 17 | Tech Log findings appear on the board, with assignment and unofficial notes; the work stays in the Tech Log | TL-01, TL-04, TL-05 | 2, after the Tech Log beta |
| 18 | CAMP work orders or planners as one task each, with their title | TL-03: work orders, read from the Tech Log. CAMP planners can't be read through the API, so fixes move to work orders (MQ-16). | 2, after the Tech Log beta and the move to work orders |
| 19 | Parts ordered through IMS appear with their sales order number | PT-01 (typed once in myGFO); PT-02 (import, only if IMS can export) | 2. There is no IMS API. |
| 20 | Every task and part order workable in myGFO | Not taken as written; see below | — |

**Two asks are not taken as written:**

- **"Every task and part order workable in myGFO."**
  - For aircraft work, this mostly exists already. The Tech Log's work cards let techs work CAMP work orders step by step in myGFO, with signing. The board links to that work rather than repeating it.
  - Everything else (fuelling, preflights, hangar and office jobs) is workable on the board itself.
  - Part orders stay in IMS, which has no API. The board's answer is that each part is *typed once* (TB-10, PT-01).
- **"We may not be able to pull individual task cards out of CAMP."**
  - The Tech Log already pulls CAMP work orders with their detail lines: squawks and tasks, each with a CAMP status. That is true at least in the sandbox design that production was rebuilt from.
  - We still put one task per work order on the board, as the shift lead asked. The lines can show read-only inside that task (TL-06).

## 4. Roadmap

All timing is proposed; it depends on funding approval and CEG's start date (MQ-18).

| Phase | Proposed timing | Lines | Gate to start | Priced as |
|---|---|---|---|---|
| 1. Task Board and turnover | Build from funding approval, assumed Mar to May 2027. Two-week pilot with one shift. Live by about Jun 2027. | TB-01 to TB-16, plus the OP lines Bryan picks | Funding approval and CEG's start (MQ-18) | Firm; options fixed each |
| 2a. Tech Log on the board | After Phase 1, about Jul to Sep 2027 | TL-01, TL-03 to TL-05; TL-02 and TL-06 as options | The Tech Log is out of beta. For TL-03, maintenance builds its fixes as CAMP work orders. | Fixed now, built when the gate passes |
| 2b. Parts typed once | About Jul to Sep 2027 | PT-01; PT-02 only if IMS can export | Phase 1 live, and the parts coordinator agrees to enter order details (MQ-5) | Fixed now, built later |
| 3. Maintenance home and beyond | Q4 2027 to mid 2028 | H-01 to H-04 | Phases 1 and 2 live, and myairops OData answered (`CLAUDE.md` OQ2) | Budget placeholder |

**Phase 1 is live when:**
- One shift has used the board every shift for the two-week pilot.
- The turnover has been filled from the board for 10 consecutive shifts.
- The shift lead agrees the whiteboard can go.

## 5. Scope to price

Sizes are **our guesses before anyone has read production**. Replace them with your own after part A, and don't pass them to CEG. They exist so Bryan can sanity-check CEG's numbers.

| Size | Approximate hours |
|---|---|
| XS | up to 8 |
| S | 8 to 24 |
| M | 24 to 60 |
| L | 60 to 120 |
| XL | more than 120 |

### 5.1 Phase 1: Task Board (firm price)

**TB-01 Board page.** Size M.
- A "Task Board" entry in the maintenance navigation opens today's board.
- **Groups**, in this order: each active tail in fleet order, then Hangar, Office and Misc. An empty group collapses to its header.
- **Order within a group:** Handoff tasks first, then priority 5 down to 1, then the nearest deadline, then the oldest.
- **Views:** grouped by tail and area (the default), or one list by priority.
- **Filters:** Mine and Unassigned.
- **Done tasks** drop into a collapsed "Done this shift (n)" at the bottom.
- **Each row shows:**
  - The priority as a number and a word.
  - The subject.
  - The point of contact's initials, or a Grab button.
  - The status.
  - Markers where they apply: deadline or overdue, roadblock, part, note count, and source (Phase 2).
- **Done when:**
  - Every open task on Today appears exactly once.
  - The ordering rules hold against a seeded test set.
  - 50 open tasks are usable on an iPad in landscape and portrait without horizontal scrolling.
  - Priority and status can be read without relying on colour.

**TB-02 New task.** Size S.
- **Fields:**
  - Type: Aircraft, Hangar, Office or Misc.
  - Tails: several can be chosen, Aircraft only.
  - Subject: required, with suggestions from TB-03.
  - Description.
  - Priority: required, 1 to 5 with words, default 3.
  - Needed by: none, end of this shift, or a date and time.
  - "Recurring" (TB-03).
  - "Put on today's board", ticked by default.
- **Creator:** recorded from the signed-in user. Tasks created by Phase 2 sources record "Tech Log" or "CAMP" instead.
- **Several tails:** choosing N tails creates N independent tasks with the same subject, description and priority.
- **Done when:**
  - Choosing three tails gives three tasks, each assignable and completable on its own. The button reads "Create 3 tasks".
  - An Aircraft task can't be saved without a tail, and other types can't carry one.
  - Tails come from production's aircraft list, active tails only, with no free text. This follows the exact-tail rule in `CLAUDE.md`.

**TB-03 Recurring tasks as saved templates.** Size S.
- **Saving:** ticking "Recurring" saves the subject, description, type and priority as a template. Tails are picked each time.
- **Suggestions:** after three characters, the Subject field suggests matching templates. Choosing one fills in the form.
- **One-off tasks:** a task saved without the tick is never suggested.
- **Managing the list:** leads can rename or retire templates.
- **Done when:**
  - Typing "Prefl" suggests "Preflight and dispatch" once that template is saved.
  - A one-off task's subject is never suggested.
  - Retiring a template removes it from the suggestions without changing past tasks.

**TB-04 Today and Up next.** Size M.
- **Two places:** every task is either on Today's board or in Up next. New tasks go to Today unless the TB-02 tick is cleared.
- **Activating:** the lead adds Up next tasks to Today, one at a time or several at once. A task can also go back to Up next.
- **Shifts:** two a day, Day (MXD) and PM (MXP).
- **Shift boundary:** the shift ends when the turnover is submitted, not at a clock time (PD-2). On submission:
  - Done tasks leave the board but stay in history.
  - The outgoing lead is asked to hand off each In-work task (TB-11), or to keep it with the same person.
  - Not-started tasks stay on Today for the next shift.
- **Carry-over:** a task still open from an earlier shift says which shift it came from.
- **Done when:**
  - A lead can move 10 tasks from Up next to Today in one action.
  - After a submitted turnover, no task done in that shift shows on Today.
  - No task stays In work across the turnover unless someone chose to keep it.

**TB-05 Assign and grab.** Size S.
- **One point of contact per task** (PD-3), shown as initials.
- **Assigning:** Grab makes me the point of contact. Leads can assign or reassign anyone in maintenance.
- **Conflicts:** if two people grab the same task at once, the second sees "Already grabbed by …". There is no silent overwrite, and the same goes for any edit made to a stale copy.
- **Done when:**
  - When two sessions grab the same task, exactly one wins and the other sees who won.
  - A reassignment is recorded in history with the old and new point of contact.

**TB-06 Status.** Size S.
- **The flow:** Not started, then In work, then Handoff, back to In work as needed, then Done.
- **Done** records who and when. A Done task can be reopened, and the reopening is logged.
- **Cancelling** is for leads only and needs a reason. A cancelled task leaves the board and stays in history.
- **No hard delete,** and no "Blocked" status (TB-08 replaces it).
- **Done when:**
  - Every status change is logged.
  - A cancel without a reason is refused.
  - Neither the screens nor the API offer a way to delete.

**TB-07 Notes and references.** Size S.
- **Notes:** anyone can add a timestamped note. Notes are unofficial; they are not maintenance records.
- **References** are typed chips:
  - CAMP work order
  - Planner
  - Shift number (MXD- or MXP-; MQ-17)
  - Tech Log number
  - TechOps reference
  - Sales order number
  - PO number
  - Other

  Typed references let Phase 2 link to the Tech Log and to parts without anyone retyping them.
- **Done when:**
  - Notes show the author's initials and the time, newest first.
  - References are stored with their type, not as free text.

**TB-08 Roadblock.** Size S.
- **What it holds:** one current roadblock per task, with:
  - Required text.
  - An optional category: Parts on order, Waiting on hangar, Waiting on vendor, Aircraft away, or Other. These are the sandbox planner's pause reasons.
  - A "since" time.
- **On the row:** an amber "Roadblock" marker with its age. It is never red and never a status.
- **Editing and clearing** are logged. Marking the task Done clears its roadblock.
- **Open roadblocks** feed the turnover's Alerts section (TB-12) until they are cleared.
- **Done when:**
  - A roadblock set on Monday appears in Wednesday's turnover Alerts as "day 3", unless it was cleared.
  - Clearing it removes it from the next turnover draft.

**TB-09 Changing priority.** Size XS.
- **Who:** leads and the task's point of contact (PD-14).
- **The prompt:** on a change, the subject and description are shown, editable, with a "Keep as is" option.
- **History** records the old and new priority, and any change to the text.
- **Done when:**
  - Changing from 2 to 4 shows the prompt.
  - Skipping the prompt keeps the text.
  - Both paths are logged.

**TB-10 Parts on a task.** Size M.
- **Part lines:** a task holds part lines, each with:
  - Description, part number and quantity.
  - Status: Requested, Ordered, Shipped, Received or Installed.
  - Vendor, sales order number, PO number and ETA.
  - Carrier and tracking number.
  - A note.
- **On the row:** a part icon with a count.
- **Into the turnover:** open parts (not yet Received or Installed) and parts received this shift feed the turnover's parts list (TB-12).
- **Ready for import:** the fields are shaped for a later import keyed on sales order number (PT-02), even though IMS has no API today.
- **"Installed" is coordination only.** The maintenance record of an installation lives in the Tech Log or CAMP.
- **Done when:**
  - Adding a part shows the icon on the row.
  - The part appears in the next turnover draft's parts list.
  - Once it is marked Received, it leaves the following shift's list.

**TB-11 Handoff.** Size S.
- **The note:** marking a task Handoff asks for a handoff note.
- **Aircraft tasks** get a structured, required note (PD-6) with three fields:
  - Done so far.
  - Next step.
  - Left open or disturbed: panels, fasteners, tools, fluids, power.
- **On the board:** Handoff tasks sit at the top of their group, with the first line of the note showing. The next person to grab one moves it to In work.
- **Why:** gaps at shift change are a known cause of maintenance accidents.
  - The classic case is the 1991 Continental Express 2574 accident (NTSB report AAR-92/04; FAA summary at https://www.faa.gov/lessons_learned/transport_airplane/accidents/N33701).
  - Work begun on one shift left screws removed from the horizontal stabiliser, and the next shift never learned of it.
- **Done when:**
  - An aircraft task can't be handed off with "Left open or disturbed" empty. "Nothing" is a valid answer.
  - The note shows on the row and in the turnover.

**TB-12 Turnover pre-fill and Alerts.** Size L.
- **Extend, don't replace.** Extend whichever turnover form production uses; part A tells us which.
- **The draft:** when the outgoing lead opens the turnover, it is pre-filled from the board:
  - **Alerts**, a new section: every open roadblock, with tail or area, subject, roadblock text, point of contact and age. Alerts carry into every turnover until cleared.
  - **Completed this shift:** subject, tail or area, and who did it.
  - **Handed off:** subject, tail or area, and the handoff note.
  - **Parts:** following the TB-10 rule.
  - **Fuel on board for each aircraft,** from that shift's latest fuel task, where the production form has that field. The sandbox form does.
- **Editing:** everything pre-filled can be edited before submitting. A submitted report keeps what it said; later changes on the board don't alter it.
- **Boundary:** submitting the turnover ends the shift (TB-04).
- **Done when:**
  - A seeded shift with 3 done tasks, 1 handoff, 1 roadblock and 2 parts gives a draft with all of them in the right sections.
  - Editing the draft doesn't change the tasks.
  - Editing a task after submission doesn't change the submitted report.

**TB-13 History.** Size S.
- **Every change is logged:** who, when, what, and the old and new values. History shows in the task's detail, collapsed by default.
- **Nothing is hard-deleted** (TB-06).
- **Done when:**
  - Every action in TB-02 to TB-12 writes one history entry.
  - History can't be edited through the screens or the API.

**TB-14 Devices and live updates.** Size M.
- **Devices:** hangar iPads in landscape and portrait, desktops, and phones.
  - Touch targets are at least 44 px.
  - The board can be used one-handed on a phone.
- **Live updates:** changes made by others appear within about 30 seconds without a reload, by polling or push, whichever production supports (part A).
- **Losing the connection:** a clear banner says so, and edits are refused rather than lost. There is no offline queue in Phase 1 (PD-8).
- **Done when:**
  - An edit on one device appears on another within 30 seconds.
  - With Wi-Fi off, the board says it is offline and refuses edits instead of failing silently.

**TB-15 Permissions.** Size S.
- **Technicians:** create, grab, edit, note, roadblock, parts, handoff, done.
- **Leads and managers** (shift lead, manager, director of maintenance, chief inspector): all of that, plus assign others, activate tasks (TB-04), cancel, and manage templates.
- **The parts coordinator,** who orders parts: edits part lines.
- **Others in GFO:** read-only, or no access at all (MQ-9).
- **Production roles:** map all of these onto production's existing roles (part A).
- **Done when:**
  - A technician can't cancel tasks or assign other people.
  - A read-only user sees no edit controls, and the API refuses their edits.

**TB-16 Pilot and rollout support.** Size S.
- A two-week pilot with one shift, with fixes for what the pilot finds.
- A 30-minute walkthrough for the team.
- **Done when:** the go-live conditions in section 4 are met.

### 5.2 Phase 1 options (fixed price each; Bryan picks)

| ID | Option | Size |
|---|---|---|
| OP-01 | **Hangar TV view.** Read-only, large type, auto-refreshing. Shows Today grouped by tail, plus open roadblocks. Signing in on a shared screen is a question for IT (MQ-13). | S |
| OP-02 | **Turnover acknowledgement.** The incoming lead acknowledges the turnover; an unacknowledged turnover is flagged at the top of the board. v2 had this. | S |
| OP-03 | **Daily routine.** Mark templates as daily routine; "Load routine" adds them all to Today in one tap. No background scheduler. | XS to S |
| OP-04 | **Notifications.** Notify the point of contact when assigned, and the leads when a priority 5 task is created. The channel depends on what production supports: Teams, push or email. | M |
| OP-05 | **Aircraft status on tail headers.** Show each aircraft's current status (In service, Away, Not in service) on its group header, from wherever production stores it. | XS to S |
| OP-06 | **Facility checks from routine tasks.** Link a facility check, such as Fuel Farm Inspection or Hangar Close Up, to a routine task; finishing the task pre-ticks the check in the draft turnover. | S |
| OP-07 | **Search and past tasks.** Find done and cancelled tasks by tail, subject, reference (such as a sales order number) and date range, with a CSV export. | S to M |

### 5.3 Phase 2 (priced now; built when its gate passes)

The board reads aircraft work from the Tech Log. Production's Tech Log is a 1:1 rebuild of the sandbox's, already linked to CAMP and in beta. So Phase 2 adds no CAMP integration, and the board never calls CAMP (G4).

**TL-01 New Tech Log findings become tasks.** Size M. Gate: the Tech Log is out of beta.
- **When a defect is opened** in the Tech Log, a task appears on Today's board. It carries:
  - Source "Tech Log", the tail, and the defect number as a reference.
  - A subject taken from the defect description.
  - A link to the defect.
- **Default priority:** 5 if the defect grounds the aircraft, otherwise 3 (PD-13). Leads can change it.
- **Done when:** a defect opened in the Tech Log appears as exactly one task, with no duplicate if the trigger fires twice.

**TL-02 Tech Log planners become tasks.** Size M. Option.
- **Only if production kept the sandbox's Planners page and the team uses it.** CAMP's own planner feature can't be read through the API, so CAMP planners never reach the board automatically (MQ-16).
- **Each planner** (a package of CAMP work orders for one tail, such as a 24-month inspection) appears as one task, "Work <tail> <planner name>", linked to the planner.
  - It goes to Up next.
  - The lead puts it on Today when the shift works it.
- **State:** the task shows the planner's state. When a planner is paused, its reason and note show as a read-only roadblock, so they reach the turnover's Alerts without anyone retyping them.
- **Closing:** archiving the planner closes the task.
- **Done when:**
  - Creating, pausing and archiving a planner in the Tech Log shows on the board within the TB-14 update time.
  - A pause reason appears in the next turnover's Alerts.

**TL-03 CAMP work orders become tasks.** Size S to M. Gate: as TL-01, and maintenance building its fixes as CAMP work orders (MQ-16).
- **Each open CAMP work order** the Tech Log holds appears as one task, never one per line item.
  - Its title comes from the Tech Log's work-order data.
  - It goes to Up next.
- **No double counting:** if TL-02 is taken, a work order already wrapped by a Tech Log planner is not added again; the planner's task stands for it (PD-15).
- **Closing:** the task closes when the work order closes in the Tech Log.
- **It only carries work built as CAMP work orders.** Work the team still builds in CAMP's planner feature goes on the board by hand (TB-02).
- **Done when:**
  - Each open work order is exactly one task.
  - With TL-02, a planner's work orders add no extra tasks.
  - Closing a work order closes its task.

**TL-04 Linked tasks follow the Tech Log.** Size M.
- **State shown:** a linked task shows the Tech Log's state: open, deferred (with category and expiry), in work, paused, or closed.
- **Closing:** a linked task can't be marked Done on the board. It closes as "Closed in Tech Log" when the Tech Log record closes.
- **Deferrals:** a deferral moves the task to Up next and shows its expiry. The expiry is read from the Tech Log and never recalculated on the board (G3).
- **Done when:**
  - The board offers no Done action on a linked task.
  - Closing the record in the Tech Log closes the task.
  - A deferral's expiry on the board matches the Tech Log exactly.

**TL-05 One-way only.** Size S, mostly tests.
- **No writing back:** board notes, roadblocks and parts never write into the Tech Log, and the Tech Log never reads them.
- **Link, don't copy:** the board links to the Work Queue, work cards and planners; it doesn't copy them.
- **Parts on linked work:** where the Tech Log already tracks parts for a planner or work card, the board shows them read-only instead of asking for them again.
- **Done when:** automated tests prove that nothing from the board reaches Tech Log tables, the signing service or CAMP.

**TL-06 Progress inside the task.** Size S to M. Option.
- **What it shows:** inside a planner or work-order task, read-only progress from the Tech Log. That is either work cards done out of total, or work-order lines by CAMP status, for example "42 of 75 complied with".
- **Where:** the lines stay off the board itself.

**PT-01 Parts typed once.** Size M. Gate: Phase 1 is live and the parts coordinator agrees (MQ-5).
- **The Parts view:** a list of every part line across all tasks, filterable by status and tail. It works like v2's Parts page, but it is fed by the tasks.
- **The coordinator** orders through IMS and enters the order details in myGFO **once**: sales order, PO, ETA and tracking.
- **Reuse:** those details then appear on the task, on the board and in the turnover.
- **If production already has a part tracker,** this line connects the task parts block to it instead.
- **Done when:** a part requested on a task appears in the Parts view, and order details entered there show on the task and in the next turnover draft.

**PT-02 Import an IMS export.** Size M.
- **Only if IMS can export orders as CSV or Excel, even by hand (MQ-5).**
- Upload the export. myGFO matches lines to part lines on sales order number and updates their status and ETA.
- Unmatched lines are listed, never created automatically.
- **No scraping** (G5).

### 5.4 Phase 3 (budget placeholders; price in a later cycle)

| ID | Line | Size |
|---|---|---|
| H-01 | **Maintenance home.** One "needs attention" view: aircraft not in service, priority 4 and 5 tasks, roadblocks, overdue parts. It uses the board's words, not a second vocabulary. | L |
| H-02 | **Next 72 hours.** Departures and arrivals from myairops (read-only; blocked on `CLAUDE.md` OQ2), plus CAMP due items (projection at most 3 months, in calendar units). | XL |
| H-03 | **Metrics for the director of maintenance.** Tasks per shift, carry-over rate, roadblock age, parts lead time. | M to L |
| H-04 | **IMS integration.** Only if CAMP releases an API. | Not sized |

### 5.5 Out of scope

- **Any IMS integration.** IMS has no API. Re-scope only if CAMP releases one.
- **Screen scraping or robotic automation of CAMP or IMS screens.** It is fragile, and it may breach the vendor's terms.
- **Working work orders on the board.** The Tech Log's work cards do that, with signing; the board links to them. Also out: any sign-off, inspection, release to service or airworthiness statement on the board.
- **Any CAMP call from the board,** read or write. CAMP data comes through the Tech Log.
- **Writing to myairops.**
- **Offline use of the board.** The iPads have LTE and the VPN requirement is being removed, or Wi-Fi can be extended, so online-only is enough.
- **Replacing the turnover form.** Phase 1 extends it.
- **Labour tracking, shift scheduling and vacation.** The sandbox has designs for these, but nobody asked.
- **Notifications** beyond OP-04.

## 6. Guardrails

These hold for every line in section 5.

| # | Guardrail |
|---|---|
| G1 | **Coordination only.** Nothing on the board is a maintenance record entry, a sign-off, an inspection, a release to service or a statement of airworthiness. Board actions never use those words: a task is "Done", not "signed off". |
| G2 | **Data flows one way.** Tech Log state, including the CAMP work orders the Tech Log holds, may flow into the board, but nothing flows back. The board never writes to Tech Log tables, the signing service, CAMP or myairops. |
| G3 | **Regulatory logic stays where it lives.** MEL categories, deferral clocks, RII rules and release rules belong to the Tech Log engine. The board shows their results and never recalculates them. |
| G4 | **The board never calls CAMP.** CAMP data reaches it only through the Tech Log's existing link. That link follows `CLAUDE.md`: sandbox only in development and test, a reviewed, human-gated step to production, documented operations only, and exact tail and serial number matching. |
| G5 | **No IMS automation.** There is no API, and no scraping or robotic automation either. |
| G6 | **Board data is ordinary data with a full history.** It doesn't use the ledger tables, which are for signed regulatory records. But every change is logged, and nothing is hard-deleted. |
| G7 | **A submitted turnover doesn't change.** It keeps what it said when submitted. |
| G8 | **No secrets in code or config.** No personal data or request bodies in logs. |
| G9 | **One board.** If production's Maintenance Status Board overlaps with the Task Board, the Task Board replaces or extends it. Two boards would mean double entry; see the sandbox's `docs/CANONICAL_MAINTENANCE_SURFACE.md`. |

## 7. UI direction for mockup v3

v2 tried to be a whole maintenance workspace: home, work, handoff, fleet, Tech Log, timeline, parts and search. That breadth is what made it unclear what was being asked for, and v3 should be the Task Board done well.

### 7.1 Keep from v2

- **The rule that the board is coordination, not a sign-off or release.** State it once, in the board's help, not in banners on every page.
- **A small source label on each task:** from Tech Log, from CAMP, or added by hand.
- **Detail in a side panel,** so the board stays in view. This works well on an iPad.
- **A history for each task.**
- **The parts pipeline:** Requested, Ordered, Shipped, Received, Installed, with the ETA and who ordered.
- **The phone layout** with a bottom tab bar.
- **Overdue work that stays visible** rather than silently dropping off.
- **Turnover acknowledgement** by the incoming lead (now option OP-02).

### 7.2 What made v2 clunky, and the fix

| # | In v2 | In v3 |
|---|---|---|
| 1 | Seven destinations (Home, Work, Handoff, Fleet, Tech Log, Timeline, Parts), plus sidebar links to the old Maintenance Board and Turndown Form, so the same work lives in two systems. | One new destination, the Task Board, and one changed one, the turnover. The board replaces or extends the old Maintenance Status Board (G9). |
| 2 | The "board" is two card lists. The same task appears in both "Assignments and carry-forward" and "Unassigned work", and "Tool inventory" appears twice, once per day. | One row per task, grouped by tail and area like the whiteboard. Overdue is a chip, not a second row. Unassigned is a filter, not a section. |
| 3 | No priority anywhere on the board. | The priority, number and word, on every row. |
| 4 | No "+ New task" on the board. | A primary "New task" button, always visible: top right on iPad and desktop, a floating button on phones. |
| 5 | A yellow "Blocked" status. | A roadblock marker plus turnover Alerts (TB-08). Amber, never a status. |
| 6 | Builder and demo wording in the interface: "occurrences", "carry-forward", "CMP sample, freshness unknown; not synced", "Manual task, local demo", "Daily occurrence", "Simulated", "Illustrative". | Shop-floor words (7.5). Demo labels appear once, in a single mockup banner, and never in the product. |
| 7 | The Workload panel takes a third of the screen to show mostly zeros, and the Recurring work panel is a paragraph of explanation. | Drop both. If wanted, show who is on what as initials and counts in the board header. |
| 8 | Two stacked warning banners plus an intro paragraph, so the first task starts about 400 px down on an iPad. | Content first, with one line of context at most. |
| 9 | Each row carries two or three lines of grey metadata, which is hard to scan from across the hangar. | One line: priority, subject, initials, status, markers. A second line only for a roadblock or handoff note. |
| 10 | The detail panel only shows metadata. You can't add a note, set a roadblock, add a part or change priority from it. | The detail panel is where the work happens: status buttons, roadblock, details, parts, references, notes, history. |
| 11 | The home page's "Needs attention" mixes ten items with eight badge types: Blocked, Unassigned, Due, Lead action, Mention, Out of Service, AOG, Urgent. | No home page in Phase 1. When it comes (H-01), it uses the board's five priority words and its status words. |
| 12 | Handoff is a five-step wizard that asks people to type what the board already knows. | The existing turnover form, pre-filled from the board, with an Alerts section, reviewed on one page (TB-12). |
| 13 | A role switcher and a "Who uses this" panel are demo scaffolding. | Remove them. Mock the lead's view and a tech's view as separate states instead. |
| 14 | Five names for one thing: Work board, Task Board, Job Board, MX board, Maintenance Board. | "Task Board" everywhere; it is the shift lead's name for it. |

### 7.3 Screens and states to mock (and nothing else)

1. **The board on an iPad in landscape:**
   - At shift start, as the lead: carried-over Handoff tasks, the Up next list, and adding several tasks at once.
   - Mid-shift, as a tech: Grab, a roadblock, a part.
   - The empty board.
   - The offline banner.
   - The "Already grabbed by …" message.
2. **The board on a phone.**
3. **Task detail:** a hangar task with a roadblock and a part, and an aircraft task with a handoff note.
4. **New task:**
   - Several tails chosen.
   - A suggestion from a recurring task.
   - The priority-change prompt.
5. **The end-of-shift turnover draft,** pre-filled, with Alerts.
6. **Options, if Bryan asks:** the TV view (OP-01) and the Parts view (PT-01).

Phase 2 shows only as placeholders: source labels on rows (From Tech Log, From CAMP work order), and a linked task's read-only state.

### 7.4 Wireframes

These are low fidelity. Layout and content matter; styling comes from the P&G design system.

**Board, iPad landscape:**

```
+---------------------------------------------------------------------------------------------+
| Task Board   Wed 9 Dec, PM shift (MXP) [Mine] [Unassigned]   Up next (6)     [+ New task]   |
| Group by: (o) Tail and area  ( ) Priority                                                   |
+---------------------------------------------------------------------------------------------+
| N900XA                                                                                      |
|   [P3 Today]        Load charts                                    (AR) In work          >  |
| N901XA                                                                                      |
|   [P2 Time allows]  Work 24-month inspection [CAMP WO]             (MC) Handoff          >  |
|                     "Panels 1-4 open. Next: ops check."                                     |
|   [P3 Today]        Due list items                              [ Grab ] Not started     >  |
| N902XA                                                                                      |
|   [P4 Serious]      Preflight and dispatch   Needed by 06:00       (DN) In work          >  |
|   [P3 Today]        Fuel to 20,000 lb                              (DN) Not started      >  |
| MISC                                                                                        |
|   [P4 Serious]      Fuel pit hose  [Roadblock, day 2] [1 part] [3 notes]  (AR) In work   >  |
| > Done this shift (5)                                                                       |
+---------------------------------------------------------------------------------------------+
```

**Task detail, side panel:**

```
+----------------------------------------------------+
| Fuel pit hose                                  [x] |
| MISC   [P4 Serious]   In work   (AR) A. Rivera     |
| [Done]   [Hand off]   [Priority]   [More]          |
+----------------------------------------------------+
| ROADBLOCK   since Tue 8 Dec 14:10         [Clear]  |
| Need new hose. Old one burst.                      |
| Category: Parts on order                           |
+----------------------------------------------------+
| Details                                            |
| While replacing the leaking O-ring at the nozzle,  |
| found the main fuel hose ruptured. Need a new      |
| hose and head assembly.                            |
+----------------------------------------------------+
| Parts                                    [+ Part]  |
| Hose and head assembly   P/N ABCD1234   qty 1      |
| Ordered   SO 55123   ETA Fri 11 Dec                |
+----------------------------------------------------+
| References   [Sales order 55123]  [+]              |
+----------------------------------------------------+
| Notes                                    [+ Note]  |
| AR  Wed 14:10  Pit closed and coned off.           |
| MC  Tue 09:02  O-ring is in the stockroom.         |
+----------------------------------------------------+
| > History (7)                                      |
+----------------------------------------------------+
```

**New task:**

```
+----------------------------------------------------+
| New task                                       [x] |
| Type       [Aircraft] [Hangar] [Office] [Misc]     |
| Tails      [x N900XA] [x N901XA] [x N902XA]        |
|            [  N903XA]                              |
| Subject    [Prefl_                              ]  |
|            > Preflight and dispatch  (recurring)   |
| Details    [                                    ]  |
| Priority   [P1 Daily] [P2 Time allows] [P3 Today]  |
|            [P4 Serious] [P5 AOG]                   |
| Needed by  [None] [End of shift] [Date and time]   |
| [ ] Recurring: suggest this task next time         |
| [x] Put on today's board                           |
|                       [Cancel]   [Create 3 tasks]  |
+----------------------------------------------------+
```

**End-of-shift turnover, pre-filled draft:**

```
+----------------------------------------------------------------------+
| Turnover, PM shift (MXP), Wed 9 Dec     Draft, filled from the board |
+----------------------------------------------------------------------+
| ALERTS (open roadblocks)                                             |
|   MISC    Fuel pit hose: Need new hose. Old one burst. Day 2. (AR)   |
| COMPLETED THIS SHIFT                                                 |
|   N900XA  Load charts (AR)                                           |
|   N902XA  Preflight and dispatch (DN)                                |
| HANDED OFF                                                           |
|   N901XA  Work 24-month inspection (MC): Panels 1-4 open. Next: ...  |
| PARTS                                                                |
|   Hose and head assembly, P/N ABCD1234, Ordered, SO 55123, Fri 11    |
| AIRCRAFT        existing section; fuel on board pre-filled           |
| FACILITY CHECKS and NOTES        existing sections                   |
|                                       [Edit]   [Submit turnover]     |
+----------------------------------------------------------------------+
```

### 7.5 Words

| Use | Not |
|---|---|
| Task | occurrence, job card, work item |
| Task Board | work board, job board, MX board, maintenance board |
| Today, Up next | active, backlog, scheduled occurrence |
| Grab | claim, self-assign |
| Handoff | carry-forward, carry-over |
| Roadblock | blocked, blocker |
| Done | complete, signed off, closed out |
| From Tech Log, From CAMP | Tech Log sample, CMP sample, synced, freshness |
| CAMP | CMP |
| Day shift (MXD), PM shift (MXP) | AM shift, night shift |
| Planner | project, package |

**Priority words:** P1 Daily, P2 Time allows, P3 Today, P4 Serious, P5 AOG. Only P4 and P5 get colour: amber and red. The number and the word always show.

## 8. The pricing and funding requests

### 8.1 Pricing categories

| Category | Meaning | Lines |
|---|---|---|
| Firm | Fixed price; the scope is clear | TB-01 to TB-16 |
| Option | Fixed price each; Bryan picks | OP-01 to OP-07, TL-02, TL-06 |
| Gated | Fixed price now, built when the gate passes. The price stays valid until a stated date. | TL-01, TL-03 to TL-05, PT-01 |
| Conditional | Priced only if its condition is confirmed before 8 Jan | PT-02 (IMS can export orders, MQ-5) |
| Placeholder | A budget figure only, priced in a later cycle | H-01 to H-04 |
| Excluded | Not priced; listed so nobody assumes it | Section 5.5 |

### 8.2 What to ask CEG for

- **For each line:** hours, the assumptions made, and the dependencies. No "TBD" and no unnamed lines.
- **Schedule:** milestones from the start date, with the pilot and go-live for Phase 1.
- **Acceptance artefacts:**
  - A test list covering every "Done when" in section 5.
  - The concurrency, permission and history tests.
  - A demo script for the pilot.
- **Validity:** how long gated prices stay valid; ask for at least the end of 2027.
- **The rest of the precedent:** the rate, the warranty period, and the exclusions, following the earlier request (`docs/phase2-scope-reduction-request.md`).

**Contingency.** The funding request should carry a contingency on the gated and conditional lines; 10 to 20 percent is common. GFO holds it; it is not added to CEG's lines.

**Our guesses** are roughly 300 to 500 hours for Phase 1 and 150 to 300 for Phase 2, before anyone has read production. Most of the spread comes from TB-12, and from how much of the existing board and turnover can be reused. Your part B estimate replaces this guess.

### 8.3 Timeline to 1 February

| Date | Step | Who |
|---|---|---|
| Wed 9 Dec | Handover ready | Bryan, Claude |
| by Fri 11 Dec | Settle MQ-17 with the shift lead and MQ-5 with the parts coordinator. Agree who leads the move from CAMP planners to work orders. | Bryan |
| by Fri 11 Dec | Answer MQ-8 to MQ-10 with the shift lead, and start the two-week baseline count (section 8.4) | Bryan, shift lead |
| Mon 14 to Wed 16 Dec | Report parts A to C | Copilot |
| Thu 17 to Fri 18 Dec | Build mockup v3, and walk it through on a hangar iPad with the shift lead and two techs | Copilot, Bryan |
| Mon 21 to Wed 23 Dec | Revise, and freeze the Phase 1 scope | Bryan |
| Holidays | | |
| Mon 4 to Wed 6 Jan | Draft the CEG request (part E); Bryan reviews | Copilot, Bryan |
| Fri 8 Jan | Send to CEG | Bryan |
| by Fri 22 Jan | CEG quote, plus one clarification round | CEG |
| Mon 25 to Wed 27 Jan | Final quote; draft the VP funding request (part F) | Bryan, Copilot |
| Thu 28 to Fri 29 Jan | Review and finish the funding request | Bryan |
| Mon 1 Feb | Funding request to the VP | Bryan |

### 8.4 The VP funding request

The 1 Feb deadline is a funding request to Bryan's VP. CEG's quote supplies the numbers. The request also needs:

- **The ask.** Phase 1 firm, the chosen options, Phase 2 at its gated prices, and the contingency (section 8.2). Phase it by quarter, so the VP sees when the money is spent.
- **What it buys:**
  - The whiteboard retired, and the turnover filled from the board instead of retyped.
  - Roadblocks visible to leadership without anyone asking.
  - Parts typed once.
  - Aircraft work from the Tech Log on the same board as everything else.
- **Why now.** The Tech Log is in beta, so the board can build on it while that work is fresh. Meanwhile, every shift retypes the whiteboard into the turnover.
- **Risks and dependencies:**
  - The Tech Log leaving beta, which gates Phase 2.
  - The VPN requirement being removed, or Wi-Fi reaching the fuel pit and ramp.
  - Maintenance moving its fixes from CAMP planners to CAMP work orders. That means relearning part of CAMP. It is a process change, not a CEG cost, and it gates TL-03.
  - IMS having no API.
  - CEG's capacity alongside the Tech Log work.
- **How success is measured.** The go-live conditions in section 4, plus the baseline below, measured again three months after go-live.

**Baseline to collect now.** Two weeks of simple counts from the shift lead make the case, and later become the success measures:
- Minutes per shift spent typing the turnover.
- Status questions from leadership per week.
- Tasks carried over per shift, and how many were dropped or missed.
- Roadblocks open at once, and the age of the oldest.

Don't invent savings. Without the baseline, the request states its benefits without numbers.

## 9. The report you produce

### Part A: production facts

Answer each point with file paths:

- **A1 Maintenance Status Board:**
  - Its route, components, API, and tables and fields.
  - Does it already hold tasks with a priority, status and assignee?
  - Who uses it, if usage data exists?
  - Could the Task Board extend it, or should it replace it? What would retiring it break?
- **A2 Turnover:**
  - Which of Turndown Form, Turndown Reports and Maintenance Turnover is the live end-of-shift report?
  - Its sections and fields: facility checks, per-aircraft status, fuel on board, notes, and any parts list or alerts.
  - How its sections are configured, and where it is stored.
  - Can a submitted report be edited? Does the incoming shift acknowledge it?
- **A3 Parts:** is there a part tracker or parts list anywhere in production? What are its fields and statuses?
- **A4 Tech Log (in beta; a 1:1 rebuild of the sandbox's):**
  - Which tails the beta covers, and where it differs from the sandbox.
  - Its defect, deferral, planner and work-order models as built.
  - How the board could pick up a new defect, a planner change or a work-order change: an event, a query, or an outbox.
  - Whether the Work Queue, work cards and Planners exist as in the sandbox, and which ones the team uses.
- **A5 The CAMP link:**
  - Client code, configuration key names (names only, never values), sandbox and production gating, refresh schedule, and tests.
  - Which operations it calls. The sandbox faked the list of open work orders, so name the operation production uses and where CAMP documents it. An operation that isn't in the GEN, STA or WRK documentation is a finding (`CLAUDE.md`: never invent one).
  - Whether work-order titles and detail lines are populated for P&G's tails.
- **A6 Platform:**
  - The front-end and back-end stack as built.
  - Sign-in and roles: which app roles or groups exist for maintenance.
  - Any live-update or polling pattern.
  - Notifications: Teams, push or email.
  - How it behaves on the iPad and as a PWA.
  - Design-system components for lists, side panels, chips, forms and toasts.
- **A7 Neighbours:** Fuel Farm Tracker, GRAT and Airport Services. Is there anything the board should link to, or must not duplicate, such as fuel loads?
- **A8 Tests and CI** that cover all of the above.

### Part B: requirement mapping

| ID | Exists today? | Where (repo, path) | Extend or new | Notes and risks | Your size |
|---|---|---|---|---|---|
| TB-01 | Yes, partly, or no | … | … | … | … |

Write one row per line in section 5, including the options and Phase 2.

### Part C: conflicts and questions

Number them. Give the evidence for each, and say what each one blocks.

### Part D: mockup v3 notes

Say:
- Where the mockup lives.
- Which screens and states it covers (section 7.3).
- Every place it departs from section 7, and why.

### Part E: draft CEG request

Follow the shape of `docs/phase2-scope-reduction-request.md`. Include:
- The lines, in section 8.1's categories. Each line carries a description, its acceptance criteria (copied from section 5 and adjusted to production), assumptions, dependencies, and an empty hours column for CEG.
- Milestones.
- Acceptance artefacts.
- Exclusions (section 5.5).
- Price validity for the gated lines.

### Part F: draft VP funding request

Once CEG's final quote is in, draft the request in section 8.4's shape, in P&G's format if there is one (MQ-18). Use only CEG's numbers, the contingency Bryan chooses, and the baseline counts if they were collected. Mark anything estimated as an estimate.

## 10. Decisions and open questions

### 10.1 Fixed

| # | Decision | Source |
|---|---|---|
| F-1 | CAMP stays the airworthiness system of record, and IMS stays the inventory system. | Vision; `CLAUDE.md` |
| F-2 | IMS has no API at present, so no IMS integration is priced. | Bryan, Dec 2026 |
| F-3 | The board is coordination only (G1 to G3). | Shift lead; v2; `CLAUDE.md` |
| F-4 | CAMP work appears as one task per work order, never one per line item. | Shift lead |
| F-5 | There is no Blocked status. Roadblocks feed a turnover Alerts section and carry over until cleared. | Shift lead |
| F-6 | Choosing several tails creates separate tasks. | Shift lead |
| F-7 | Priority runs 1 to 5 as the shift lead defined it, with 5 highest. | Shift lead |
| F-8 | The `CLAUDE.md` rules bind: CAMP sandbox only, no invented CAMP operations, myairops read-only, and no secrets in code. | `CLAUDE.md` |
| F-9 | 1 Feb is a funding request to Bryan's VP. | Bryan, 9 Dec |
| F-10 | Production's Tech Log is a 1:1 rebuild of the sandbox's. It is already linked to CAMP, holds the work orders, and is in beta. The board reads CAMP data through it and never calls CAMP. | Bryan, 9 Dec |
| F-11 | MXD and MXP are the maintenance day and PM shift codes. | Bryan, 9 Dec |
| F-12 | The board is online-only. The iPads have LTE, and the VPN requirement is being removed, or Wi-Fi extended. | Bryan, 9 Dec |
| F-13 | CAMP's planner feature can't be read through the API. CAMP work reaches the board only as work orders, so maintenance needs to build its fixes as work orders for full functionality. | Bryan, 9 Dec |

### 10.2 Proposed (to confirm)

| # | Proposal | Why | Confirm with |
|---|---|---|---|
| PD-1 | One board: the Task Board replaces or extends the existing Maintenance Status Board. | Two boards mean double entry, a lesson the sandbox has already learned. | Bryan, after part A |
| PD-2 | The shift ends when the turnover is submitted, not at a clock time. | Shifts overlap and run late, and the turnover is already the ritual. | Shift lead |
| PD-3 | One point of contact per task; others add notes. | Clear ownership, like initials on the whiteboard. | Shift lead |
| PD-4 | Recurring means a saved template. Tails are chosen each time, and leads manage the list. | It keeps suggestions short, which was the shift lead's own worry. | Shift lead |
| PD-5 | Roadblock text is required, its category optional, and it shows amber, not red. | Visibility without alarm. The categories make metrics possible later (H-03). | Shift lead |
| PD-6 | Handing off an aircraft task requires "Left open or disturbed". | Gaps at shift change are a known accident cause. | Director of maintenance, shift lead |
| PD-7 | Techs create and grab tasks. Leads also assign, activate, cancel and manage templates. Others are read-only. | This is how the whiteboard works today. | Bryan, director of maintenance |
| PD-8 | The board is online-only in Phase 1. | Confirmed 9 Dec (F-12). | Done |
| PD-9 | A Tech Log task closes only when its Tech Log record closes. | There is one truth for regulatory state. | Bryan |
| PD-10 | Aircraft work reaches the board only through the Tech Log. New findings go to Today; work orders, and Tech Log planners if TL-02 is taken, go to Up next. | One integration point, already linked to CAMP. Up next keeps long-running work from flooding the shift. | Bryan, shift lead |
| PD-11 | Parts are typed once in myGFO, and the coordinator enters the order details. | It is the best that can be done without an IMS API. | Shift lead, parts coordinator |
| PD-12 | Phase 1 is priced firm; everything else is priced as option, gated, conditional or placeholder lines (section 8). | The VP request needs numbers without TBDs. | Bryan |
| PD-13 | A Tech Log task defaults to priority 5 if the defect grounds the aircraft, otherwise 3. | A reasonable start that leads can adjust. | Shift lead |
| PD-14 | Leads and the task's point of contact can change its priority. | It prevents priority churn. | Shift lead |
| PD-15 | If TL-02 is taken, a work order wrapped by a Tech Log planner appears once, as the planner's task. | No double counting on the board. | Shift lead |

### 10.3 Questions

#### Answered on 9 Dec

| # | Question | Answer | Effect |
|---|---|---|---|
| MQ-1 | What is due on 1 Feb? | A funding request to Bryan's VP. | Section 8.4 and part F. When funding is approved, and when CEG can start, is now MQ-18. |
| MQ-2 | What is an MXP number? | A shift code: MX plus D for the day shift or P for the PM shift. | Shift names on the board (TB-04). What the number counts is now MQ-17. |
| MQ-3, MQ-4 | CAMP integration access; listing open work orders; work-order titles | Production is already linked to CAMP, and the work orders are in the Tech Log, a 1:1 rebuild of the sandbox's. | The CAMP discovery and CAMP lines are gone; the board reads from the Tech Log (TL-02, TL-03). Part A5 checks which operations the link uses. |
| MQ-6 | When does the Tech Log go live? | It is in beta now. | The TL gate is "out of beta". |
| MQ-7 | Is the connection reliable at the fuel pit and ramp? | The iPads have LTE, and the VPN requirement is being removed. Wi-Fi can also be extended. | Online-only (F-12). Removing the VPN requirement, or extending Wi-Fi, is a go-live dependency for the pit and ramp. |
| MQ-16 | Is "planner" the Tech Log's Planners page or CAMP's? Will the team move to work orders? | CAMP's planner feature. The API can't read it, so full functionality means maintenance builds its fixes as CAMP work orders, relearning part of CAMP. | TL-03 is the CAMP path. TL-02 becomes an option for the Tech Log's own planners. The move is a dependency in section 8.4. |

#### Still open

The "Default" column is what we assume if there is no answer by 23 Dec.

| # | Question | Who answers | Blocks | Default |
|---|---|---|---|---|
| MQ-5 | Can IMS export orders as CSV or Excel, even by hand? Who orders through IMS, and will they enter the order details in myGFO? | Parts coordinator | PT-01, PT-02 | PT-01 priced; PT-02 excluded |
| MQ-8 | Is there one board for the whole team, or one per hangar or base? | Shift lead | TB-01 | One board, with Hangar as an area |
| MQ-9 | Who outside maintenance should see the board (operations, pilots, leadership), and read-only or not at all? | Bryan, director of maintenance | TB-15 | Leadership read-only; no one else |
| MQ-10 | Is a required "Left open or disturbed" note on aircraft handoffs acceptable? | Director of maintenance, shift lead | TB-11 | Required |
| MQ-11 | Does production already have a part tracker? | Copilot (part A) | TB-10, PT-01 | — |
| MQ-12 | Which production screen is the live turnover, and may it gain an Alerts section? | Copilot (part A); Bryan | TB-12 | — |
| MQ-13 | Is a hangar TV view wanted, and how would a shared screen sign in? | Shift lead, IT | OP-01 | OP-01 priced as an option |
| MQ-14 | Is there a budget ceiling for the 12 to 18 months? | Bryan | Which options to take | None assumed |
| MQ-15 | How long should done tasks be kept, and does the director of maintenance want reports on them? | Director of maintenance | OP-07, H-03 | Keep everything; reports wait for H-03 |
| MQ-17 | In "MXP-123", what does the number count: a planner, a work order, a turnover, or something else? | Shift lead | TB-07 reference types; routing Tech Log work to a shift | Stored as a typed "shift number" reference |
| MQ-18 | When is funding approval expected, and when could CEG start? Does the VP expect a set format? | Bryan | Phase 1 dates; part F | Approval in Feb and CEG starting in Mar 2027; a plain memo |

When a question is answered, update this section. If an answer changes a `CLAUDE.md` rule or one of its Open Questions, update `CLAUDE.md` too.

## 11. Glossary

| Term | Meaning |
|---|---|
| Task Board | This module. The shift lead also calls it the job board, the MX board or the whiteboard. |
| Task | One row on the board. |
| Today, Up next | Tasks activated for the current shift, and tasks created but not yet activated. |
| Point of contact | The one person shown by initials on a task. |
| Handoff | The status of a started task carried to the next shift. |
| Roadblock | A short note of what is stopping the work. It is not a status. |
| Alerts | The new turnover section that lists open roadblocks. |
| Turnover, turndown | The end-of-shift report. Both words are in use, and production may have both screens (A2). |
| MXD, MXP | The maintenance shift codes: MX plus D for the day shift or P for the PM shift. What the number in "MXP-123" counts is MQ-17. |
| Planner | Two different things. CAMP's planner feature is what maintenance uses today, and the API can't read it. The Tech Log's Planners page, from the sandbox design, groups CAMP work orders into one package for a tail, such as a 24-month inspection. |
| Work Queue, work cards | Tech Log screens. The Work Queue lists open regulatory work across the fleet. A work card is where a CAMP work order is worked and signed. |
| CAMP | CAMP Systems, the airworthiness system of record. GEN, STA and WRK are its integration services. |
| IMS | CAMP's inventory management system. It has no API at present. |
| Work order | A CAMP work order. Its detail lines are S for squawk and T for task. |
| Tech Log | myGFO's electronic tech log: defects, deferrals, planners, work cards and release to service. It is linked to CAMP and in beta. |
| AOG | Aircraft on ground. |
| CEG | The developer that builds production myGFO. |
