# Experiment 1: Viva preparation

Short answers, tied to my project where possible.

**1. Why is the waterfall model a poor fit for most web applications today?**
Waterfall freezes the requirements before design starts, and users see nothing until the end. Web apps are used daily, and their rules get adjusted after launch. In my project, the 15-minute hold time might turn out to be too short, but Waterfall would only reveal that after everything is built, when changing it is most expensive.

**2. How does the V-Model link each development phase to a test level?**
Each phase on the left side of the V has a matching test level on the right. The tests are planned during that phase:
- Requirements → acceptance testing
- System design → system testing
- Architectural design → integration testing
- Module design → unit testing

This gives traceability from every requirement to a test, which is why regulated industries use it.

**3. What is the difference between incremental and iterative development?**
- **Incremental** adds new pieces of functionality one after another. In my project, seat booking comes first and book reservation second.
- **Iterative** goes round the same functionality several times, improving it each time. For example, the seat map gets refined after every student demo.

My chosen approach uses both: increments (two releases) built through iterations (weekly sprints).

**4. Why is risk analysis central to the spiral model?**
Each loop of the spiral starts by identifying the biggest remaining risk and building whatever reduces it. Risk decides what gets built next, and even whether the project should continue. That is why Spiral suits large, high-risk projects and needs people skilled in risk analysis.

**5. When should a prototype be thrown away rather than evolved?**
When it was built only to learn something, such as a clickable mock-up of the seat map, and was built quickly without proper design, error handling or tests. Evolving it would carry that poor quality into the real product. Evolve a prototype only if it was built to production standards from the start.

**6. Name the three Scrum roles, the five events and the three artefacts.**
- **Roles:** Product Owner, Scrum Master, Developers.
- **Events:** the Sprint itself, Sprint Planning, Daily Scrum, Sprint Review, Sprint Retrospective.
- **Artefacts:** Product Backlog, Sprint Backlog, Increment.

**7. Which XP practices support quality, and how?**
- **Test-first development:** a test is written before the code, so every feature is covered by a test.
- **Pair programming:** a second person reviews every line as it is written.
- **Continuous integration:** code is merged and tested many times a day, so bugs appear early, when they are cheap to fix.
- **Refactoring:** the design is cleaned up continually, so the code stays easy to change.
- **Small releases:** users find problems quickly.

**8. Can a team combine two process models? Give an example.**
Yes. My project scored Scrum (3.85) and Incremental (3.65) close together, so I combined them: weekly Scrum sprints inside a two-release incremental plan. Other common combinations:
- Scrum with a prototyping Sprint 0
- Scrumban (Scrum plus Kanban's work-in-progress limits)
- Agile development with V-Model-style traceability for regulated industries
