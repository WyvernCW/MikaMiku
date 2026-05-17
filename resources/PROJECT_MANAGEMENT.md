# Project Management — Planning, Estimation, and Team Workflows

## Project Planning

### Scope Definition
- Define the problem before the solution. A well-defined problem statement prevents scope creep.
- Use the five whys technique to uncover root needs beneath surface requests.
- Distinguish between must-have features, should-have features, and could-have features.
- Every feature must have a measurable success criterion. If you cannot measure it, you cannot know it is done.
- Document out-of-scope items explicitly. What the project does not do is as important as what it does.

### Work Breakdown
- Decompose the project into deliverables, then into work packages, then into tasks.
- Tasks should be small enough to estimate confidently and complete within one to three days.
- Identify dependencies between tasks. A task with many dependencies is a bottleneck risk.
- Identify the critical path: the sequence of tasks that determines the minimum project duration.
- Buffer time: add twenty percent contingency to estimates for unknown unknowns. Do not pad individual tasks; add project-level buffers.

### Estimation Techniques
- Three-point estimation: optimistic, most likely, and pessimistic durations. The expected duration equals optimistic plus four times most likely plus pessimistic, divided by six.
- Planning poker: team members estimate independently using relative sizing, then discuss discrepancies.
- Reference class forecasting: compare to similar past projects. Historical data outperforms intuition.
- Cone of uncertainty: estimates are highly variable early in the project and narrow as requirements clarify. Re-estimate at each milestone.
- Never commit to a date without understanding the confidence interval. "Two weeks plus or minus three days" is honest. "Two weeks" is a guess.

## Agile and Iterative Workflows

### Sprint Planning
- Sprints should be one to two weeks. Longer sprints reduce feedback frequency and hide problems.
- Sprint capacity equals team availability minus meetings, support duties, and overhead.
- Commit to a realistic number of story points based on historical velocity, not optimism.
- Every sprint must deliver a potentially shippable increment. Partial features that cannot be demonstrated provide no feedback.

### Daily Standups
- Three questions: what did I complete yesterday, what will I work on today, what is blocking me.
- Timebox to fifteen minutes. Detailed discussions happen afterward with relevant attendees only.
- Blockers must be assigned an owner and a resolution time. A blocker without an owner is a schedule risk.

### Retrospectives
- Held at the end of every sprint or milestone.
- Three categories: what went well, what could improve, action items with owners.
- Focus on process and system issues, not personal blame.
- Action items must be specific, measurable, and reviewed in the next retrospective.

## Risk Management

### Risk Identification
- Technical risks: unknown technologies, integration complexity, performance uncertainty, security vulnerabilities.
- Schedule risks: underestimated tasks, resource unavailability, scope creep, external dependencies.
- Quality risks: insufficient testing, unclear requirements, technical debt accumulation.
- Team risks: knowledge silos, burnout, communication gaps, turnover.
- External risks: vendor delays, regulatory changes, market shifts, dependency abandonment.

### Risk Mitigation
- Avoid: eliminate the risk by changing the approach.
- Transfer: outsource the risk to a vendor or insurance.
- Mitigate: reduce probability or impact through proactive measures.
- Accept: acknowledge the risk and monitor it. Reserve contingency budget and schedule.
- Every high-priority risk must have a mitigation owner and a trigger condition that activates the contingency plan.

## Communication

### Stakeholder Updates
- Weekly updates for active projects, monthly for maintenance.
- Structure: accomplishments this period, planned work next period, blockers and risks, decisions needed.
- Use green-yellow-red status indicators with explicit criteria for each color.
- Escalation path: define who is notified when status changes from green to yellow, and from yellow to red.

### Documentation
- Architecture Decision Records capture significant technical decisions, their context, and their consequences.
- Runbooks document operational procedures: how to deploy, how to rollback, how to respond to alerts.
- Onboarding documentation enables new team members to contribute within one week.
- API documentation is generated from code where possible, but must include usage examples and error scenarios.
- Mobile adaptation: ensure documentation is readable on mobile devices for on-call engineers and field technicians.

## Quality Gates
- Code review: every change must be reviewed by at least one other engineer before merging.
- Static analysis: all warnings must be resolved or explicitly suppressed with justification.
- Unit tests: all new code must have accompanying tests. Coverage must not decrease.
- Integration tests: critical user journeys must be tested end-to-end in a staging environment.
- Security review: high-risk changes require security team sign-off.
- Performance review: changes affecting latency or throughput must demonstrate acceptable metrics.
- User acceptance: product changes must be validated with real users or user proxies before release.
