# Experiment 1: Analysis and Identification of a Suitable Process Model

**Course:** BCSE301P Software Engineering Lab  
**Faculty:** Prof. Anil Kumar K, SCOPE, VIT Vellore  
**Name / Reg. No.:** Aarav Gupta / 24BCE0163  
**Date:** 16-12-2026

---

## 1. Aim

To analyse the characteristics of my project, the Library Seat and Book Reservation System, and select the most suitable software process model with a written justification backed by a weighted decision matrix.

## 2. Tools used

| Tool | Version | Used for |
|---|---|---|
| Microsoft Excel (Microsoft 365) | 16.0 | Project-factor sheet and weighted decision matrix |
| Git | 2.50.0 | Version control |
| GitHub and GitHub Projects | Web | Repository and Scrum board |
| VS Code | 1.146.0 | Writing this report in Markdown |

## 3. Brief theory

A software process model describes which activities a team performs to build software, in what order, and what each activity produces. Models fall into three families:

- **Plan-driven (Waterfall, V-Model).** Each phase happens once, in sequence. They give strong documentation and predictability. They work only when requirements are stable, because going back to an earlier phase is expensive.
- **Evolutionary (Incremental, Prototyping, Spiral, Unified Process).** The system grows or is refined over several cycles:
  - Incremental delivers planned slices of functionality.
  - Prototyping builds something quick to discover what users really want.
  - Spiral lets the biggest risks decide each cycle.
  - The Unified Process is iterative and use-case driven, with UML at its centre.
- **Agile (Scrum, XP, Kanban).** Short cycles, working software over heavy documents, and continuous feedback:
  - Scrum organises work into fixed-length sprints fed by a prioritised product backlog.
  - XP adds engineering practices such as test-first development and pair programming.
  - Kanban manages continuous flow with work-in-progress limits.

No model is right for every project. The decision depends on how stable the requirements are, how risky the project is, how quickly something usable is needed, and how easily users can give feedback. A **weighted decision matrix** turns this judgement into a traceable calculation: each criterion gets a weight (all weights add up to 100), each model is scored from 1 to 5 per criterion, and

> weighted score = Σ (weight × score) ÷ 100, giving a result out of 5.

## 4. Project title and roles

**Project 2: Library Seat and Book Reservation System**

The lab is being done individually, so I hold all four team roles.

| Role | Responsibility in this project | Held by |
|---|---|---|
| Product owner | Keeps scope and requirements consistent across experiments | Aarav Gupta |
| Architect | Leads the modelling in draw.io and Modelio | Aarav Gupta |
| Quality lead | Checks every new diagram against earlier ones | Aarav Gupta |
| Scrum master and repository owner | Maintains the board and the Git repository; submits on time | Aarav Gupta |

## 5. Project description

During exam weeks, the central library's reading halls fill up early in the morning. Students "reserve" seats by leaving bags on them and then disappear for hours, while others walk in and find nothing free. Books in high demand are just as hard to get, because there is no fair queue for a copy when it is returned.

The Library Seat and Book Reservation System is a web and mobile application that fixes both problems:

- **Seats.** Students see a live map of seats by zone (silent hall, discussion area, computer section) and book one for a time slot. They then check in by scanning the QR code on the desk. **If a student does not check in within 15 minutes, the hold expires automatically** and the seat is released to the next person. Repeated no-shows earn strikes, and three strikes block bookings for a week.
- **Books.** Students search the catalogue, which is read from the library's existing Library Management System. They can join a reservation queue for a book that is currently issued. When a copy is returned, the first student in the queue is notified and has 48 hours to collect it.
- **Staff.** Librarians monitor occupancy, release seats manually and manage the reservation queues. The administrator configures zones, seats, opening hours and the booking rules.

### Actors

| Actor | What they do in the system |
|---|---|
| Student | Views the seat map, books a seat, checks in with the desk QR code, extends or cancels a booking, searches books, joins a reservation queue, collects reserved books |
| Librarian | Monitors live occupancy, releases or blocks seats, manages reservation queues, marks reserved books as collected |
| Administrator | Manages zones, seats and opening hours; sets rules (hold time, slot length, strike limit); manages user roles |
| Library Management System (external system) | Supplies the book catalogue and the availability of each copy (issued or returned) |
| Notification Service (external system) | Sends email and app notifications: booking reminders, hold-expiry warnings, "your book is ready" alerts |

### Scope

**In scope:**
- Seat map and slot booking
- QR check-in
- Automatic release after 15 minutes
- No-show strikes
- Catalogue search
- Book reservation queue with a pickup window
- Notifications
- Librarian dashboard
- Admin configuration

**Out of scope:**
- Book issue and return at the counter (still handled by the existing Library Management System)
- Fine payment
- E-books
- Inter-library loans

## 6. Project characteristics

| Factor | Rating (1–5) | Reason |
|---|:---:|---|
| Requirement clarity | 4 | Everyone understands how a library works. The core flows (book, check in, reserve, collect) are easy to state. |
| Expected requirement change | 3 | Rules such as hold time, slot length and strike limit will be tuned after real use, but the core flows will not change much. |
| Technical risk | 3 | Two students must never get the same seat. The 15-minute expiry needs a reliable background timer. Catalogue integration depends on an external system. |
| Need for early delivery | 4 | Seat booking is most useful before the next exam season. Book reservation can follow later. |
| Availability of users for feedback | 5 | Students and library staff are on campus and use the library daily. |
| Need for formal documentation / compliance | 2 | No regulation applies. Only basic student data is stored. |

## 7. Models considered

**Shortlisted:**

| Model | Short description | Why considered |
|---|---|---|
| Waterfall | One pass through requirements, design, coding, testing and deployment | Requirements are fairly clear (rated 4), so it deserves a fair check |
| Incremental | The system is delivered in planned increments, each adding features | The project splits naturally into seat booking and book reservation |
| Prototyping | A quick mock-up is shown to users to settle unclear requirements, especially the UI | The seat map and booking screens must be easy to use on a phone |
| Spiral | Repeated cycles of planning, risk analysis, building and evaluation | Seat double-booking and timer expiry are real technical risks |
| Scrum | Short fixed-length sprints deliver working increments from a prioritised backlog | Users are always available and rules will be tuned after use |

**Not shortlisted:**
- **V-Model:** meant for safety-critical or regulated systems, and this project is neither.
- **Unified Process (RUP):** its four-phase structure is too heavy for one person in one semester.
- **XP:** core practices like pair programming need at least two developers.
- **Kanban:** suited to ongoing support work with unpredictable arrivals, not to building a new system against lab deadlines.

## 8. Weighted decision matrix

Weights reflect what matters most for this project. Early delivery and technical risk carry extra weight because of exam-season demand and the seat-conflict and timer logic. Documentation carries less weight because there is no compliance need.

| Criterion | Weight | Waterfall | Incremental | Prototyping | Spiral | Scrum |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| Handles changing rules and requirements | 20 | 1 | 3 | 4 | 4 | 5 |
| Early usable release (before exam season) | 20 | 1 | 5 | 2 | 2 | 4 |
| Frequent feedback from students and librarians | 15 | 1 | 3 | 5 | 3 | 4 |
| Control of technical risk (seat conflicts, hold expiry) | 20 | 2 | 3 | 3 | 5 | 4 |
| Workable for a single developer in one semester | 15 | 4 | 4 | 4 | 1 | 3 |
| Documentation for the later UML experiments | 10 | 5 | 4 | 2 | 4 | 2 |
| **Weighted score (out of 5)** | **100** | **2.05** | **3.65** | **3.35** | **3.20** | **3.85** |

**Calculation** (weighted score = Σ (weight × score) ÷ 100):

| Model | Σ (weight × score) | Score |
|---|---|:---:|
| Waterfall | 20×1 + 20×1 + 15×1 + 20×2 + 15×4 + 10×5 = 205 | 2.05 |
| Incremental | 20×3 + 20×5 + 15×3 + 20×3 + 15×4 + 10×4 = 365 | 3.65 |
| Prototyping | 20×4 + 20×2 + 15×5 + 20×3 + 15×4 + 10×2 = 335 | 3.35 |
| Spiral | 20×4 + 20×2 + 15×3 + 20×5 + 15×1 + 10×4 = 320 | 3.20 |
| Scrum | 20×5 + 20×4 + 15×4 + 20×4 + 15×3 + 10×2 = 385 | 3.85 |

**Ranking:**
1. Scrum (3.85)
2. Incremental (3.65)
3. Prototyping (3.35)
4. Spiral (3.20)
5. Waterfall (2.05)

The full matrix with live formulas is in `exp1-decision-matrix.xlsx`.

## 9. Selected model and justification

Scrum ranks first, but Incremental is only 0.20 behind. Following the lab procedure for close scores, I combine them.

**Selected model: Scrum with one-week sprints, organised under a two-release incremental plan.**
- **Release 1, seat reservation:** seat map, booking, QR check-in, 15-minute auto-release, strikes, notifications.
- **Release 2, book reservation:** catalogue search, reservation queue, pickup window, librarian dashboard.

Sprints deliver the work, and the release plan fixes the order.

**Justification:**

1. **The seat rules will be tuned, and Scrum absorbs that.** Nobody knows yet whether 15 minutes is the right hold time, or whether three strikes is fair. In Scrum, a changed rule is just a new backlog item for the next sprint. Changing requirements carries the joint-highest weight (20), and Scrum scores 5 on it.
2. **Seat booking is needed first, and the release plan guarantees it.** Incremental scored 5 on early release because it forces the most valuable slice out first. Making seat reservation Release 1 means students can use it in the next exam season, even if book reservation is still in progress.
3. **Users are always nearby.** Students and librarians are on campus every day (availability rated 5). A short demo at the end of each sprint, especially of the seat map on a phone, catches usability problems early. This covers the feedback benefit that Prototyping offered without a separate prototyping phase.
4. **Risky logic is tackled early.** The double-booking check and the hold-expiry timer are scheduled in the first development sprint, so they get the longest testing time. This borrows Spiral's main strength without its overhead, which scored 1 for a single developer.

## 10. Tailoring the model

**Sprint length:** 1 week, matching the weekly lab session. Each sprint ends with a sprint review in the lab.

**Ceremonies, adapted for one person:**

| Scrum event | How I run it |
|---|---|
| Sprint planning | At the start of each week, move the cards for that week's experiment into the Sprint column and break them into tasks |
| Daily scrum | A two-line progress note on the board card (done / next / blocked) |
| Sprint review | Show the week's output to the faculty in the lab session and note the feedback |
| Retrospective | Three bullet points at the end of the week: keep, stop, try |

**Artefacts:**
- **Product backlog:** the user stories in Section 11.
- **Sprint backlog:** the cards in the Sprint column.
- **Increment:** the committed and tagged output of each experiment.

**Definition of done:** an item is done only when it is committed to GitHub, checked against earlier experiments, has its UML diagrams updated where relevant, and is tagged when the experiment is final. Keeping diagrams up to date every sprint compensates for Scrum's low documentation score.

**Plan for Experiments 2–10:**

| Experiment | Artefacts produced | Release it supports |
|---|---|---|
| Exp 2 | WBS (4 views), WBS dictionary, COCOMO/PERT sheet, ProjectLibre plan and Gantt chart | Both (planning) |
| Exp 3 | ER diagram and SQL schema | Both |
| Exp 4 | DFDs (levels 0–2) and data dictionary | Both |
| Exp 5 | State diagram for a seat booking (Booked → Checked-in / Expired → Released); activity diagrams | Release 1 first |
| Exp 6 | Use case diagram and class diagram | Both |
| Exp 7 | Sequence and communication diagrams (book seat, auto-release, reserve book) | Both |
| Exp 8 | Component and deployment diagrams | Both |
| Exp 9 | Test cases (JUnit, Selenium, JMeter), including double-booking and expiry tests | Release 1 first |
| Exp 10 | UI design for the seat map, booking and reservation screens | Both |

**Board:** GitHub Projects with the columns Backlog → Sprint → In progress → Review → Done.

**Tools:**
- ProjectLibre for planning
- MySQL Workbench for the database design
- draw.io and Modelio for the diagrams
- JUnit, Selenium and JMeter for testing
- Git and GitHub for version control

## 11. Initial product backlog

| ID | User story | Release | Priority |
|---|---|:---:|:---:|
| US-01 | As a student, I want to see a live map of free and occupied seats by zone, so that I know where I can sit before I walk to the library. | 1 | High |
| US-02 | As a student, I want to book a seat for a time slot, so that it is kept for me when I arrive. | 1 | High |
| US-03 | As a student, I want to check in by scanning the QR code on my desk, so that the system knows I am actually using the seat. | 1 | High |
| US-04 | As a student waiting for a seat, I want an unclaimed booking to be released automatically after 15 minutes, so that seats are not blocked by people who never arrive. | 1 | High |
| US-05 | As a student, I want a reminder 5 minutes before my hold expires, so that I do not lose my seat by mistake. | 1 | Medium |
| US-06 | As a student, I want to extend or cancel my booking, so that the seat matches my actual plans. | 1 | Medium |
| US-07 | As a librarian, I want students who repeatedly fail to check in to be blocked for a week after three strikes, so that the booking system is not abused. | 1 | Medium |
| US-08 | As a librarian, I want a live occupancy dashboard and the ability to release or block a seat, so that I can handle problems on the floor. | 1 | Medium |
| US-09 | As an administrator, I want to configure zones, seats, opening hours and booking rules, so that the system matches the library's layout and policies. | 1 | High |
| US-10 | As a student, I want to search the catalogue and see whether each copy is available or issued, so that I know if I need to reserve it. | 2 | High |
| US-11 | As a student, I want to join a reservation queue for an issued book, so that I get the next returned copy fairly. | 2 | High |
| US-12 | As a student, I want to be notified when my reserved book is ready, with 48 hours to collect it, so that I do not miss my turn. | 2 | Medium |
| US-13 | As a librarian, I want to see and manage each book's reservation queue and mark books as collected, so that queues stay accurate. | 2 | Medium |
| US-14 | As a librarian, I want weekly usage reports (peak hours, no-show rate, most-reserved books), so that I can plan staffing and purchases. | 2 | Low |

These 14 stories are GitHub issues #1–#14 in the repository. They sit in the Backlog column of the team board: https://github.com/users/AaravG386/projects/1 (columns: Backlog → Sprint → In progress → In review → Done).

## 12. Risks of the chosen model and how I will reduce them

| Risk | How I will reduce it |
|---|---|
| Scrum produces little documentation | Updating the UML diagrams is part of the definition of done in every sprint |
| One person cannot hold real Scrum meetings or get peer review | Run the adapted ceremonies in Section 10; use a consistency checklist for every diagram; take faculty feedback in each sprint review |
| Scope creep (for example, adding fines or e-books) | New ideas go to the backlog only; the out-of-scope list in Section 5 is fixed for the semester |
| Release 2 squeezed out by late work on Release 1 | Release 1 is limited to US-01 to US-09; anything extra is moved to a later sprint |
| Two students booking the same seat at the same moment | Design a booking constraint at the database level in Exp 3; write a concurrency test in Exp 9 |
| The 15-minute auto-release fails or fires early | Model the booking life cycle as a state diagram in Exp 5; test the exact boundaries (14:59 / 15:00 / 15:01) in Exp 9 |
| The external Library Management System is unavailable during development | Design against an interface and use a mock catalogue until it is connected |

## 13. Procedure followed

1. Read the Experiment 1 manual and chose Project 2 from the team project list.
2. Defined the actors, adding two external systems (Library Management System and Notification Service), and fixed the scope.
3. Wrote the project description.
4. Rated the project on the six factors from 1 to 5, with a reason for each.
5. Shortlisted five models (Waterfall, Incremental, Prototyping, Spiral, Scrum) and recorded why the other four were left out.
6. Set weights for six criteria, totalling 100, based on the factor ratings.
7. Scored each model from 1 to 5 per criterion and calculated the weighted scores in a spreadsheet.
8. Scrum (3.85) and Incremental (3.65) were close, so combined them: Scrum sprints inside a two-release incremental plan.
9. Tailored the model: sprint length, ceremonies, artefacts, definition of done and the plan for Exp 2–10.
10. Wrote 14 user stories and added them to the GitHub Projects board.
11. Committed the report and spreadsheet to the repository and tagged the commit `exp1-final`.

**Deviations from the manual:** the experiment was done individually instead of in a team, so I hold all four roles and the Scrum ceremonies are adapted for one person. Because Experiment 1 was not completed in Lab 1, it was finished alongside the start of Experiment 2.

## 14. Consistency check

This is the first experiment, so there is no earlier work to check against. The following names are fixed here and will be used unchanged in all later experiments:

- **Actors:** Student, Librarian, Administrator, Library Management System, Notification Service
- **Main entities:** Student, Zone, Seat, SeatBooking, Strike, Book, BookCopy, BookReservation, Notification
- **Key rule:** a SeatBooking that is not checked in within 15 minutes of its start time moves to *Expired*, and the seat is released.

## 15. Result

Five process models were compared for the Library Seat and Book Reservation System using a weighted decision matrix of six criteria. Scrum scored highest (3.85 out of 5), closely followed by Incremental (3.65). The two were combined into one-week Scrum sprints inside a two-release plan. Release 1 delivers seat reservation with QR check-in and 15-minute auto-release. Release 2 adds book reservation. The model was tailored for a single developer, and an initial backlog of 14 user stories was created.

## 16. Repository

**Link:** https://github.com/AaravG386/library-seat-reservation  
**Tag:** `exp1-final`  
**Scrum board:** https://github.com/users/AaravG386/projects/1

## AI-use declaration

**Tool:** Claude (Anthropic).  
**What I asked:** to explain the two lab manuals, recommend a project, and draft the Experiment 1 report, decision matrix, user stories and viva answers. I also asked it to set up the GitHub repository and Scrum board.  
**What I accepted:** the project choice (Project 2), the shortlist of models, the weights and scores in the decision matrix, the tailoring plan, the 14 user stories and the viva answers.  
**What I changed:** added my name, registration number and tool versions, and linked my own GitHub repository and board.
