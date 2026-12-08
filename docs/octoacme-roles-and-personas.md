# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

---

## Developers

### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

---

## Product Managers

### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics

### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

---

## Project Managers

### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication

### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

---

## Scrum Master / Delivery Facilitator

### Role Summary
Facilitates delivery ceremonies, removes impediments, and helps the team improve flow and continuously improve its working practices.

### Responsibilities
- Facilitate planning, reviews, retrospectives, and agreed delivery ceremonies
- Identify, track, and help remove team-level impediments
- Promote backlog readiness and sustainable team commitments
- Encourage continuous improvement and escalation of persistent blockers

### Goals
- Improve delivery predictability and team flow
- Reduce recurring blockers and waiting time
- Strengthen collaboration and learning

### Typical Communication
- Daily standups and planning sessions
- Impediment lists and retrospective action items
- Coordination with the Project Manager on cross-team delivery risks

### Interactions with Existing Roles
- **Developers:** Helps resolve delivery blockers and encourages sustainable engineering practices.
- **Product Managers:** Supports backlog readiness and clear prioritization without taking ownership of product decisions.
- **Project Managers:** Shares delivery risks and impediments and coordinates escalation for cross-team constraints.
- **QA/Testing:** Helps resolve process barriers to timely quality validation.
- **Stakeholders:** Communicates relevant delivery impediments and process concerns when stakeholder action is needed.

---

## Engineering Lead / Technical Lead

### Role Summary
Provides technical direction and ownership of architecture, engineering quality, and significant technical risks.

### Responsibilities
- Set technical direction and guide architecture decisions
- Lead design and code reviews
- Define maintainability, quality, observability, and performance expectations
- Identify technical dependencies and propose mitigations
- Support estimation and sequencing of technically complex work

### Goals
- Deliver scalable, secure, and maintainable solutions
- Reduce technical debt and delivery risk
- Improve consistency in engineering decisions

### Typical Communication
- Technical design and architecture reviews
- Estimation and planning sessions
- Engineering risk and dependency reviews

### Interactions with Existing Roles
- **Developers:** Provides technical guidance, reviews designs and implementations, and helps resolve difficult engineering problems.
- **Product Managers:** Explains feasibility, constraints, and trade-offs affecting roadmap decisions.
- **Project Managers:** Supplies estimates, technical dependencies, risks, and sequencing recommendations.
- **QA/Testing:** Supports testability and the selection of unit, integration, and end-to-end validation.
- **Stakeholders:** Communicates material technical risks and decisions in clear business terms.

---

## QA / Test Lead

### Role Summary
Owns the test strategy, quality measures, acceptance validation, and advice on release readiness.

### Responsibilities
- Define testing scope and quality gates
- Review acceptance criteria for completeness and testability
- Coordinate functional, integration, end-to-end, performance, and security testing as applicable
- Track defects and quality trends
- Communicate residual risk and readiness status

### Goals
- Prevent defects from reaching production
- Improve test coverage and confidence in critical flows
- Make release readiness evidence-based and transparent

### Typical Communication
- Test-plan reviews and acceptance-criteria sessions
- Defect and quality reports
- Release-readiness checkpoints

### Interactions with Existing Roles
- **Developers:** Collaborates on testability, automated coverage, defect reproduction, and fixes.
- **Product Managers:** Confirms that acceptance criteria reflect customer and business outcomes.
- **Project Managers:** Reports quality status, risks, and schedule impacts.
- **Stakeholders:** Explains known defects, missing coverage, and release implications.

---

## UX / Design Lead

### Role Summary
Represents customer needs through research, interaction design, accessibility, and usability validation.

### Responsibilities
- Conduct or coordinate user research and usability evaluation
- Define interaction patterns, prototypes, and accessibility requirements
- Maintain design consistency and reusable patterns
- Validate implemented experiences against approved designs
- Convert customer feedback into actionable product insights

### Goals
- Improve usability and accessibility
- Reduce rework caused by unclear or unvalidated experiences
- Align delivered functionality with customer needs

### Typical Communication
- Discovery and design workshops
- Prototypes, specifications, and usability findings
- Design reviews with product and engineering

### Interactions with Existing Roles
- **Developers:** Collaborates on feasible implementation, responsive behavior, accessibility, and design fidelity.
- **Product Managers:** Frames customer problems and validates solutions against product outcomes.
- **Project Managers:** Identifies design dependencies, review points, and schedule risks.
- **QA/Testing:** Supplies usability and accessibility acceptance details.
- **Stakeholders:** Shares research findings and validates proposed experiences with relevant groups.

---

## Release / DevOps Lead

### Role Summary
Owns deployment automation, environment readiness, observability, rollback planning, and repeatable release operations.

### Responsibilities
- Maintain deployment pipelines and environment configuration
- Coordinate staging and production release activities
- Prepare rollback and incident-mitigation procedures
- Establish monitoring and post-deployment verification
- Improve release safety and recovery time

### Goals
- Make releases repeatable, auditable, and low-risk
- Reduce deployment lead time and recovery time
- Improve operational visibility and ownership

### Typical Communication
- Release planning and deployment checklists
- Pipeline, environment, and observability reports
- Post-deployment verification and incident follow-up

### Interactions with Existing Roles
- **Developers:** Coordinates operational requirements, environment needs, and production diagnostics.
- **Product Managers:** Confirms release scope and stakeholder communication expectations.
- **Project Managers:** Aligns release windows, approvals, dependencies, and announcements.
- **QA/Testing:** Supports smoke testing and verification in staging and production.
- **Stakeholders:** Provides release status and operational impacts through agreed communication channels.

---

## Security Lead

### Role Summary
Establishes security requirements and review practices, communicates security risk, and helps teams implement secure solutions.

### Responsibilities
- Define applicable security requirements and threat considerations
- Coordinate security reviews and assessments
- Review vulnerabilities and recommend mitigations
- Support incident response and security escalation
- Promote secure design and engineering practices

### Goals
- Reduce security exposure and compliance risk
- Improve secure-by-default implementation
- Ensure security findings receive timely, appropriate escalation

### Typical Communication
- Threat-model and security-review sessions
- Security findings and remediation plans
- Incident and escalation communications

### Interactions with Existing Roles
- **Developers and Engineering Leads:** Advises on secure design, implementation, and remediation.
- **Product Managers:** Clarifies security requirements and trade-offs affecting scope or outcomes.
- **Project Managers:** Tracks security risks, dependencies, and required checkpoints.
- **QA/Testing:** Coordinates security testing and validates remediation.
- **Stakeholders:** Communicates material security risks and decisions.

---

## Customer / Stakeholder Liaison or Support Lead

### Role Summary
Represents customer and operational needs, synthesizes feedback, and communicates known issues and support impacts.

### Responsibilities
- Gather and prioritize customer or stakeholder feedback
- Represent support and operational concerns during planning
- Communicate known issues, workarounds, and release impacts
- Validate that delivered outcomes address real customer needs
- Coordinate feedback loops between customers and delivery teams

### Goals
- Keep customer needs visible throughout delivery
- Improve adoption and support readiness
- Reduce surprises caused by operational or communication gaps

### Typical Communication
- Customer feedback summaries and support reports
- Stakeholder updates and release-readiness discussions
- Handoff plans for implementation, support, and operations

### Interactions with Existing Roles
- **Developers:** Provides actionable customer feedback and validates resolved issues or usability concerns.
- **Product Managers:** Supplies evidence for prioritization, success measures, and roadmap decisions.
- **Project Managers:** Escalates support impacts, stakeholder concerns, and release communications.
- **QA/Testing:** Helps reproduce issues and validate fixes against real-world scenarios.
- **UX / Design:** Shares user pain points and validates proposed experiences.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- Assign a single accountable owner for each role on a project; if one person holds multiple personas, document that explicitly to prevent gaps.
- Use the interaction sections to clarify handoffs and escalation paths rather than assigning every responsibility to the Project Manager or Developer.
