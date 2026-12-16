# Experiment 2: Viva Answers

**1. State the 100% rule. Why does it matter?**
The children of every WBS node must add up to exactly 100% of the parent's work: nothing missing, nothing extra. If a level adds up to less, some work is unplanned and will show up later as a surprise. If it adds up to more, work is counted twice and the estimate is inflated. In my project, all four views hold the same 19 packages and 64.83 days, which shows that no view lost or added scope.

**2. What makes a good work package?**
It is small enough to estimate with confidence and big enough to be worth tracking: here 8–80 hours, so it fits in a sprint. It has one owner, a clear output and an acceptance test you can check. For example, "3.2 auto-release" is done when an unchecked booking is freed at exactly 15 minutes and not before.

**3. When is a geographic WBS more useful than a product WBS?**
When the work is split across sites or vendors, for example a backend team in Vellore, a UI team in Chennai and cloud operations elsewhere. Budgets, time zones, hand-offs and communication are managed per location, so grouping by place shows who has to coordinate with whom. For a single-site team, the product view is clearer.

**4. What are the three modes of COCOMO?**
- **Organic:** small team, familiar problem, flexible requirements. E = 2.4·KLOC^1.05. This is my project.
- **Semi-detached:** a medium team with mixed experience and some fixed constraints. E = 3.0·KLOC^1.12.
- **Embedded:** tight hardware, software or regulatory constraints, for example avionics. E = 3.6·KLOC^1.20.

Duration is D = 2.5·E^b, with b = 0.38, 0.35 and 0.32 for the three modes.

**5. Why does PERT weight the most likely value by 4?**
PERT assumes each task's duration follows a beta distribution. The mean of that distribution is roughly (O + 4M + P) / 6: the most likely value carries most of the weight, while the two extremes still pull the estimate towards the risky side. Because P is usually further from M than O is, Te ends up a little above M. That is realistic, since tasks overrun more often than they finish early.

**6. What is the critical path? What happens if a task on it slips?**
It is the longest chain of dependent tasks from start to finish. Its tasks have zero slack, so their length is the project length. If a critical task slips by a day, the finish date slips by a day. Before levelling, my critical path was 57.5 days and ran through 2.2, 3.1, 3.2, 5.1 and 4.1 to 6.1. After levelling, every task became critical, because one person does them all in sequence.

**7. What is the difference between effort and duration?**
Effort is the amount of work, in person-hours or person-months. Duration is calendar time from start to finish. They differ because of staffing and parallel work: 16.3 person-months of COCOMO effort spread over 2.26 people takes 7.22 months. In my levelled plan, effort and duration are both about 65 days, because one person works on one task at a time.
