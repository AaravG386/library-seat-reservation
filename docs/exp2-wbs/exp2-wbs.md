# Experiment 2: Work Breakdown Structure and Estimation

**Course:** BCSE301P Software Engineering Lab, VIT Vellore, Prof. Anil Kumar K
**Project:** #2 Library Seat and Book Reservation System
**Student:** Aarav Gupta, 24BCE0163 (individual; I hold all four team roles)
**Repository:** https://github.com/AaravG386/library-seat-reservation (tag `exp2-final`)

## 1. Aim

To break the project into a work breakdown structure (WBS) in four views, estimate size, effort, cost and duration with Basic COCOMO and PERT, and build a resource-loaded schedule in ProjectLibre with a critical path, resource levelling and a saved baseline.

## 2. Tools

| Tool | Version | Used for |
|---|---|---|
| ProjectLibre | 1.9.8 | Schedule, Gantt, network, resource histogram, baseline, `.pod` file |
| draw.io (diagrams.net) format | – | WBS diagrams in four views (`wbs.drawio`) |
| Microsoft Excel | 16.0 | COCOMO, PERT, critical-path and levelling sheets (`estimation.xlsx`) |
| Python | 3.13 | Checks that every WBS view holds all 19 work packages once |
| Git / GitHub | 2.50.0 | Version control, tag `exp2-final` |

## 3. Theory

- **WBS** – a deliverable-oriented hierarchy of the whole scope. The **100% rule** says the children of each node add up to exactly the parent's work, no more and no less. The lowest level is the **work package**, sized here at 8–80 hours so it can be estimated, assigned to one person and finished inside a sprint.
- **WBS views** – the same work packages can be grouped by product (what is built), process (phase), geography (where it is done) or role (who does it). The leaves stay the same; only the grouping changes.
- **Basic COCOMO (organic)** – E = 2.4 × KLOC^1.05 person-months, D = 2.5 × E^0.38 months, average staff = E / D, cost = E × monthly rate.
- **PERT** – for each work package, Te = (O + 4M + P) / 6 and σ = (P − O) / 6, where O, M and P are the optimistic, most likely and pessimistic durations.
- **CPM** – a forward and backward pass gives each task's early/late start and slack. Tasks with zero slack form the **critical path**; any slip on it delays the project.
- **Resource levelling** – when one resource is booked above 100%, tasks are delayed (or re-sequenced) until the load fits, usually stretching the schedule.

## 4. Deliverables carried over from Experiment 1

Exp 1 chose 1-week Scrum sprints inside two releases. Release 1 is seat reservation (US-01 to US-09) and Release 2 is book reservation (US-10 to US-14). Every user story maps to at least one work package:

| Work package | User stories |
|---|---|
| 1.1 Login and role-based access | common to all |
| 1.2 Zone, seat, hours and rule setup | US-09 |
| 2.1 Live seat map by zone | US-01 |
| 2.2 Slot booking with double-booking guard | US-02 |
| 2.3 Extend and cancel booking | US-06 |
| 3.1 QR check-in at the desk | US-03 |
| 3.2 15-minute auto-release of holds | US-04 |
| 3.3 No-show strikes and booking ban | US-07 |
| 4.1 Catalogue search via the LMS | US-10 |
| 4.2 Book reservation queue | US-11 |
| 4.3 Pickup window and queue management | US-12, US-13 |
| 5.1 Email and app notifications | US-05, US-12 |
| 5.2 Live occupancy dashboard | US-08 |
| 5.3 Weekly usage reports | US-14 |
| 6.1 Test cases and execution, 6.2 Deployment, 7.1–7.3 project management | – |

All 14 stories are covered. The stories are also issues #1–#14 on the Scrum board: https://github.com/users/AaravG386/projects/1

## 5. WBS in four views

All four views contain the same 19 work packages. A Python check (`model.py`, `check_views()`) confirms that each view holds every package exactly once and that each package is 8–80 hours.

### 5.1 Product-based (primary view)

![Product-based WBS](wbs-product.png)

| Deliverable | Work packages | Te (days) |
|---|---|---|
| 1 User access and administration | 1.1, 1.2 | 6.50 |
| 2 Seat reservation | 2.1, 2.2, 2.3 | 11.83 |
| 3 Check-in and hold expiry | 3.1, 3.2, 3.3 | 10.00 |
| 4 Book reservation | 4.1, 4.2, 4.3 | 10.83 |
| 5 Notifications and librarian tools | 5.1, 5.2, 5.3 | 7.67 |
| 6 Testing and deployment | 6.1, 6.2 | 8.67 |
| 7 Project management | 7.1, 7.2, 7.3 | 9.33 |
| **Total** | **19** | **64.83** |

### 5.2 Process-based

![Process-based WBS](wbs-process.png)

| Phase | Work packages | Te (days) |
|---|---|---|
| 1 Project management | 7.1, 7.3 | 4.17 |
| 2 Requirements and design | 7.2 | 5.17 |
| 3 Build Release 1: seat reservation | 1.1, 1.2, 2.1, 2.2, 2.3, 3.1, 3.2, 3.3, 5.1, 5.2 | 33.83 |
| 4 Build Release 2: book reservation | 4.1, 4.2, 4.3, 5.3 | 13.00 |
| 5 Testing | 6.1 | 6.50 |
| 6 Deployment | 6.2 | 2.17 |
| **Total** | **19** | **64.83** |

### 5.3 Geographic

![Geographic WBS](wbs-geographic.png)

The locations are assumed for the exercise (a solo project has one location):

| Location | Work packages |
|---|---|
| 1 Vellore team (backend, database, project management) | 1.1, 1.2, 2.2, 3.2, 3.3, 4.2, 7.1, 7.2, 7.3 |
| 2 Chennai team (web and mobile UI, testing) | 2.1, 2.3, 3.1, 4.3, 5.2, 5.3, 6.1 |
| 3 Cloud (external integrations and operations) | 4.1, 5.1, 6.2 |

### 5.4 Role-based

![Role-based WBS](wbs-role.png)

| Role | Work packages |
|---|---|
| 1 Product owner | 7.1 |
| 2 Architect | 7.2, 4.1 |
| 3 Developer | 1.1, 1.2, 2.1, 2.2, 2.3, 3.1, 3.2, 3.3, 4.2, 4.3, 5.1, 5.2, 5.3 |
| 4 Quality lead | 6.1 |
| 5 Scrum master and repository owner | 6.2, 7.3 |

### 5.5 100% rule check

Each view sums to the same 19 packages and 64.83 days (518.7 hours). No package appears twice and none is missing, so no view adds or loses scope. The smallest package is 16 h (2.3, 7.1) and the largest is 52 h (6.1), all inside 8–80 h.

## 6. WBS dictionary

| ID | Work package | Description | Acceptance criteria | Predecessor | Te |
|---|---|---|---|---|---|
| 1.2 | Zone, seat, hours and rule setup | Admin screens to define zones, seats, opening hours, slot length and strike limits | A seat added to a zone appears on the seat map; a slot outside opening hours cannot be booked | 1.1 | 3.33 d |
| 2.2 | Slot booking with double-booking guard | Book a seat for a slot; the database rejects a second booking of the same seat and slot | Two students booking the same seat and slot at the same moment: exactly one succeeds, the other gets "seat taken" | 2.1 | 5.33 d |
| 3.1 | QR check-in at the desk | Each seat has a QR code; scanning it inside the slot marks the booking checked in | Scan at the right seat in the slot → checked in; scan at a different seat → rejected | 2.2 | 3.33 d |
| 3.2 | 15-minute auto-release of holds | A scheduled job frees seats whose booking was not checked in within 15 minutes of slot start | Slot starts 14:45: not checked in at 15:00 → seat released; checked in at 14:59 → kept | 3.1 | 4.50 d |
| 4.2 | Book reservation queue | Students queue for an issued book; the queue is first-come, first-served | Three students reserve the same book: they are served in the order they reserved | 4.1 | 3.33 d |
| 6.1 | Test cases and execution | Write and run test cases for every user story; log defects | Every story US-01..US-14 has at least one passing test; no open critical defect | 5.3 | 6.50 d |
| 7.2 | Requirements and UML design | SRS, use case, class, ER and sequence diagrams for both releases | Review 1 milestone signed off; every story traced to a requirement | 7.1 | 5.17 d |

## 7. Basic COCOMO (organic)

Size estimate by module:

| Module | LOC |
|---|---|
| User access and administration | 800 |
| Seat reservation | 1,400 |
| Check-in and hold expiry | 1,100 |
| Book reservation | 1,300 |
| Notifications and librarian tools | 1,000 |
| Common code | 600 |
| **Total** | **6,200 = 6.2 KLOC** |

Organic mode is right: a small team, familiar web technology and flexible requirements.

- E = 2.4 × 6.2^1.05 = 2.4 × 6.79 = **16.30 person-months**
- D = 2.5 × 16.30^0.38 = 2.5 × 2.89 = **7.22 months**
- Average staff = 16.30 / 7.22 = **2.26 people**
- Cost = 16.30 × ₹55,000 = **₹8,96,572 (≈ ₹8.97 lakh)**, where ₹55,000 per person-month is a junior developer in Vellore/Chennai plus overheads.

### COCOMO vs PERT

| | COCOMO | PERT (bottom-up) |
|---|---|---|
| Effort | 16.30 person-months | 518.7 h = 3.24 person-months |
| Duration | 7.22 months | 64.83 working days ≈ 3.2 months (one person) |
| Basis | LOC and industry constants | My task-level estimates |

COCOMO is about five times higher. Its constants come from industrial projects with production-quality code, full documentation, support and staff turnover. The PERT figure covers a working student version built by one person who already knows the stack. I use PERT for the schedule and keep COCOMO as the upper bound for a commercial build.

## 8. PERT estimates

| WP | O | M | P | Te = (O+4M+P)/6 | σ = (P−O)/6 | Hours |
|---|---|---|---|---|---|---|
| 1.1 | 2 | 3 | 5 | 3.17 | 0.50 | 25.3 |
| 1.2 | 2 | 3 | 6 | 3.33 | 0.67 | 26.7 |
| 2.1 | 3 | 4 | 8 | 4.50 | 0.83 | 36.0 |
| 2.2 | 3 | 5 | 9 | 5.33 | 1.00 | 42.7 |
| 2.3 | 1 | 2 | 3 | 2.00 | 0.33 | 16.0 |
| 3.1 | 2 | 3 | 6 | 3.33 | 0.67 | 26.7 |
| 3.2 | 2 | 4 | 9 | 4.50 | 1.17 | 36.0 |
| 3.3 | 1 | 2 | 4 | 2.17 | 0.50 | 17.3 |
| 4.1 | 2 | 4 | 8 | 4.33 | 1.00 | 34.7 |
| 4.2 | 2 | 3 | 6 | 3.33 | 0.67 | 26.7 |
| 4.3 | 2 | 3 | 5 | 3.17 | 0.50 | 25.3 |
| 5.1 | 1 | 2 | 5 | 2.33 | 0.67 | 18.7 |
| 5.2 | 2 | 3 | 5 | 3.17 | 0.50 | 25.3 |
| 5.3 | 1 | 2 | 4 | 2.17 | 0.50 | 17.3 |
| 6.1 | 4 | 6 | 11 | 6.50 | 1.17 | 52.0 |
| 6.2 | 1 | 2 | 4 | 2.17 | 0.50 | 17.3 |
| 7.1 | 1 | 2 | 3 | 2.00 | 0.33 | 16.0 |
| 7.2 | 3 | 5 | 8 | 5.17 | 0.83 | 41.3 |
| 7.3 | 1 | 2 | 4 | 2.17 | 0.50 | 17.3 |
| **Total** | | | | **64.83 d** | | **518.7 h** |

All durations are in working days of 8 hours.

**Worked example (3.2, 15-minute auto-release):** O = 2, M = 4, P = 9. Te = (2 + 16 + 9) / 6 = 27 / 6 = 4.50 days, σ = (9 − 2) / 6 = 1.17 days. The pessimistic value is high because the release job must be correct across slot boundaries and clock edge cases.

After levelling, every package is on one chain, so σ_project = √(Σσ²) = √9.86 ≈ 3.14 days. There is about an 84% chance (Te + 1σ) of finishing within 68 working days.

## 9. ProjectLibre schedule

- **Start:** Monday 4 January 2027, 08:00. Calendar Monday–Friday, 08:00–12:00 and 13:00–17:00.
- **Tasks:** the 19 work packages, indented under the process-based WBS phases (see deviation 1). 7.1 and 7.3 sit at the top level.
- **Links:** finish-to-start, as in the predecessor column of the dictionary. 4.1 waits for all of Release 1 (2.3, 3.3, 5.1, 5.2).
- **Milestones** (0-day tasks, one per sprint review or release):

| Milestone | Follows | Date before levelling | Date after levelling |
|---|---|---|---|
| Review 1: requirements and design approved | 7.2 | 13-01-2027 | 13-01-2027 |
| Review 2: seat booking ready | 2.3 | 08-02-2027 | 08-02-2027 |
| Release 1: seat reservation live | 2.3, 3.3, 5.1, 5.2 | 18-02-2027 | 01-03-2027 |
| Review 4: book reservation ready | 4.3 | 05-03-2027 | 16-03-2027 |
| Release 2: full system live | 6.2 | 22-03-2027 | 31-03-2027 |
| Project closed | 7.3 | 24-03-2027 | 02-04-2027 |

- **Resource:** Aarav Gupta, max units 100%, assigned to all 19 packages.

### 9.1 Critical path before levelling

Length **57.5 working days**:
7.1 → 7.2 → 1.1 → 1.2 → 2.1 → 2.2 → 3.1 → 3.2 → 5.1 → 4.1 → 4.2 → 4.3 → 5.3 → 6.1 → 6.2 → 7.3.

Slack on the non-critical tasks: 2.3 = 8.17 days, 5.2 = 3.67 days, 3.3 = 0.17 days. The same forward and backward pass is worked in the "Critical path" sheet of `estimation.xlsx`.

![Gantt before levelling (critical tasks in red)](gantt.png)

![Network diagram (critical tasks outlined in red)](network.png)

### 9.2 Resource histogram before levelling

Three pairs of tasks run in parallel, so Aarav is booked above 100%, with peaks of 150–170% between 3 and 18 February 2027:

![Resource histogram before levelling](histogram.png)

### 9.3 Levelling

ProjectLibre 1.9.8 has no automatic levelling, so I levelled by hand. I added a finish-to-start link to each parallel pair, delaying the task with more slack:

| Overlap | Fix | Effect on finish |
|---|---|---|
| 2.3 and 3.1 both start after 2.2 | 3.1 waits for 2.3 | +2.00 days |
| 3.3 and 5.1 both start after 3.2 | 5.1 waits for 3.3 | +2.17 days |
| 5.2 runs alongside 3.2, 3.3 and 5.1 | 5.2 waits for 5.1 | +3.17 days |

After levelling, the load never goes above 100%. The project grows from 57.5 to **64.83 working days**, the same as the total PERT effort, because one person now does everything in sequence. All 19 tasks become critical. The **new finish is Friday 2 April 2027, 15:40**. I saved the baseline on this levelled plan.

![Gantt after levelling, with baseline](gantt-levelled.png)

![Resource histogram after levelling](histogram-levelled.png)

### 9.4 Files

| File | Contents |
|---|---|
| `library-seat-reservation.pod` | ProjectLibre plan, levelled, with baseline |
| `library-plan.xml` | MS Project XML of the plan before levelling (imported into ProjectLibre) |
| `library-plan-levelled.xml` | The same plan with the three levelling links |
| `gantt.pdf` | Gantt chart before and after levelling |
| `gantt.png`, `gantt-levelled.png`, `network.png`, `histogram.png`, `histogram-levelled.png` | Screenshots used above |
| `estimation.xlsx` | COCOMO, PERT, Critical path and Levelled sheets (live formulas) |
| `wbs.drawio`, `wbs-*.png` | The four WBS views |

## 10. Procedure

1. Listed the deliverables from the Exp 1 user stories and broke each into 8–80 h work packages.
2. Grouped the same packages into the product, process, geographic and role views, and checked the 100% rule.
3. Wrote the WBS dictionary for seven packages.
4. Estimated LOC per module and applied Basic COCOMO (organic).
5. Gave O/M/P estimates for each package and computed Te and σ.
6. Wrote the predecessors, ran the forward and backward pass in Excel and found the critical path.
7. Built the plan in ProjectLibre: tasks, indentation, links, milestones and the resource.
8. Checked the histogram, levelled by hand, saved the baseline and the `.pod` file, and exported the Gantt chart.

### Deviations from the manual

1. **Indentation in ProjectLibre follows the process view, not the product view.** With the product view, ProjectLibre rolls links up to the summary tasks. Deliverables 4 and 5 then link both ways, which it treats as a cycle, and it silently drops links (4.1→4.2, 4.3→5.3, 5.3→6.1). The process phases run strictly one after another, so no links are lost. The product view is still the primary WBS (section 5.1).
2. **Project management tasks 7.1 and 7.3 are top-level tasks** rather than under one summary, for the same reason.
3. **The plan was entered as MS Project XML and imported**, then edited, levelled and saved as `.pod` inside ProjectLibre.
4. **Levelling was done by hand** (section 9.3), because ProjectLibre 1.9.8 has no levelling command.
5. **One resource.** The lab is individual, so one person holds every role. The geographic view uses assumed locations.
6. **`gantt.pdf` is built from the two Gantt screenshots.** ProjectLibre's File > PDF export did not write a file on this machine.

## 11. Consistency check

| Check | Result |
|---|---|
| Every Exp 1 user story maps to a work package | Yes, US-01..US-14 (section 4) |
| Release order matches Exp 1 | Release 1 (seat) finishes before Release 2 (book) starts |
| Each WBS view has all 19 packages exactly once | Yes (checked in Python) |
| Each work package is 8–80 h | Yes, 16–52 h |
| Excel and ProjectLibre agree | Before levelling: 57.5 days, Project closed 24-03-2027. After: 64.83 days, 02-04-2027 |
| Milestones at sprint reviews and releases | 6 milestones |

## 12. Result

The project has 7 deliverables and 19 work packages, shown in four WBS views that each pass the 100% rule.

- **COCOMO (organic, 6.2 KLOC):** 16.30 person-months, 7.22 months, 2.26 people, ₹8.97 lakh.
- **PERT:** 64.83 working days (518.7 h, 3.24 person-months).
- **Schedule before levelling:** critical path of 57.5 days, ending 24 March 2027.
- **Schedule after levelling** (one resource, three added links): 64.83 days, finishing **2 April 2027**, with a saved baseline.

## 13. Repository

https://github.com/AaravG386/library-seat-reservation – folder `docs/exp2-wbs/`, tag `exp2-final`.

## AI-use declaration

I used Claude (Anthropic) as an assistant for this experiment. I chose the project and the Exp 1 decisions this builds on, and directed the work. Claude helped split the user stories into work packages, propose O/M/P values and module LOC, write the scripts that generate the WBS diagrams, the Excel sheets and the ProjectLibre import, drive ProjectLibre to take the screenshots, and draft this report. The numbers were cross-checked three ways: the Python model, the Excel formulas and the ProjectLibre dates all agree. I am responsible for the content and can explain every figure in the viva.
