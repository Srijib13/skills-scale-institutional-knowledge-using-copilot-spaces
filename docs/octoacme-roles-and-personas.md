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

## Technical Leads / Architects

### Role Summary
Technical Leads and Architects guide technical design and help ensure solutions are secure, scalable, maintainable, and consistent with the system architecture. The team may combine this role with a Developer role.

### Responsibilities
- Set or facilitate technical direction and document significant design decisions
- Identify architecture, integration, and technical-debt risks
- Help break down complex work and review technical approaches
- Promote maintainability, reliability, and appropriate engineering standards

### Goals
- Enable sound technical decisions without blocking iterative delivery
- Make system boundaries, constraints, and trade-offs visible
- Reduce avoidable integration and maintainability risks

### Typical Communication
- Design discussions and technical decision records
- Refinement and planning with engineering and product
- Risk and dependency updates with the Project Manager

### Interactions with Existing Roles
- Collaborate with Developers on design, implementation, reviews, and technical problem-solving; Developers retain ownership of their assigned implementation.
- Explain feasibility and technical trade-offs to Product Managers so product choices reflect constraints and options.
- Share technical dependencies, estimates, and risks with Project Managers for plans and escalation.

---

## UX / Design Leads

### Role Summary
UX / Design Leads shape usable, accessible experiences and help ensure that solutions address user needs. This role may be shared with a Product Manager or a design specialist, depending on the team.

### Responsibilities
- Plan or synthesize user research and translate findings into design guidance
- Develop and communicate user flows, interaction patterns, and design specifications
- Consider accessibility and usability needs during design and validation
- Review implementation for alignment with agreed experience requirements

### Goals
- Make product experiences coherent, useful, and accessible
- Identify usability concerns early enough to address them efficiently
- Ground design decisions in user needs and evidence

### Typical Communication
- Design reviews and user research readouts
- Collaboration during discovery, backlog refinement, and acceptance planning
- Design artifacts and feedback shared with Developers and QA/Testing

### Interactions with Existing Roles
- Partner with Product Managers to connect user needs, product outcomes, and priorities; Product Managers remain accountable for product priorities.
- Work with Developers to assess feasibility, clarify design intent, and resolve implementation questions.
- Coordinate with QA/Testing on usability and accessibility scenarios that can be included in validation.
- Provide user-focused findings to Project Managers when they affect scope, milestones, or delivery risks.

---

## Business Analysts

### Role Summary
Business Analysts clarify business needs, processes, and constraints, and help translate them into actionable requirements. This role can be combined with Product Management in smaller teams.

### Responsibilities
- Elicit and document business requirements, assumptions, and constraints
- Map relevant workflows and identify gaps or impacts on stakeholders
- Refine requirements into clear, traceable backlog items and acceptance criteria
- Support validation that delivered work meets the agreed business need

### Goals
- Reduce ambiguity and rework caused by misunderstood requirements
- Maintain traceability from business need to delivery and validation
- Make process impacts and stakeholder needs visible

### Typical Communication
- Requirements workshops and stakeholder interviews
- Backlog refinement and acceptance-criteria reviews
- Process maps, requirement notes, and decision records

### Interactions with Existing Roles
- Work with Product Managers to clarify the problem and requirements; Product Managers own product vision, prioritization, and outcome decisions.
- Clarify requirements and workflows with Developers and QA/Testing so implementation and test scenarios address the intended need.
- Coordinate stakeholder input and requirement decisions with Project Managers, who track schedule, dependencies, and delivery communications.

---

## Security Leads

### Role Summary
Security Leads help teams identify security requirements and risks and ensure appropriate security review and response practices are considered throughout delivery. They work with the organization's security function and policies where applicable.

### Responsibilities
- Identify security requirements, threats, and risks relevant to the project
- Advise on appropriate controls and security review for changes
- Coordinate security testing and remediation with delivery teams
- Escalate suspected security incidents through established procedures

### Goals
- Address security risks early and proportionately
- Make security expectations clear to project contributors
- Support secure delivery without obscuring ownership of implementation

### Typical Communication
- Security reviews and risk-register updates
- Security requirements and findings shared with Developers and QA/Testing
- Escalations through the security incident runbook and Security on-call

### Interactions with Existing Roles
- Advise Developers on secure design and implementation; Developers own the code changes and remediation work.
- Coordinate with QA/Testing on security validation and communicate findings for follow-up.
- Work with Project Managers to record security risks, owners, mitigations, and escalation status.
- Partner with Product Managers when security considerations affect scope or prioritization; escalate incidents using the established security path rather than relying solely on routine project status channels.

---

## Release Managers

### Role Summary
Release Managers coordinate release readiness and execution across contributors. The role may be assigned to a Project Manager, Developer, or dedicated release specialist, with deployment authority following the team's established policy.

### Responsibilities
- Coordinate the release plan, readiness checks, and deployment window where needed
- Confirm acceptance criteria, CI, security checks, release notes, smoke tests, and rollback plans are addressed
- Coordinate deployment communications and post-deployment verification
- Track release issues and ensure follow-up actions have owners

### Goals
- Make releases predictable, observable, and appropriately low-risk
- Ensure contributors understand release status and required actions
- Support timely rollback or mitigation when release health requires it

### Typical Communication
- Release-readiness reviews and deployment coordination
- Release notes, stakeholder updates, and deployment checklists
- Post-deployment verification and issue follow-up

### Interactions with Existing Roles
- Coordinate scope and release timing with Product Managers, who decide product priorities and acceptable scope.
- Align schedule, dependencies, and release risks with Project Managers, who maintain the overall project plan and escalation process.
- Confirm technical readiness with Developers and test evidence with QA/Testing; implementation and test ownership remain with those teams.
- Coordinate security sign-off or review with Security Leads and operational handoffs with Support/Operations Leads.

---

## Support / Operations Leads

### Role Summary
Support / Operations Leads represent the people and systems responsible for supporting a service after delivery. They help teams plan operational readiness, customer support, and monitoring.

### Responsibilities
- Identify support, operational, and observability requirements
- Prepare or coordinate runbooks, support guidance, and escalation paths
- Review operational readiness and communicate post-release issues
- Feed recurring customer and operational issues back into the project backlog

### Goals
- Make services supportable and operationally observable
- Enable timely, consistent response to customer-impacting issues
- Ensure operational needs are considered before release

### Typical Communication
- Operational-readiness and release reviews
- Runbooks, support notes, dashboards, and incident communications
- Feedback from support teams and post-release monitoring

### Interactions with Existing Roles
- Work with Release Managers on operational readiness, deployment communications, and handoffs.
- Collaborate with Developers on monitoring, runbooks, and remediation of operational issues.
- Coordinate with QA/Testing on support scenarios and critical-flow smoke tests.
- Share customer impact and recurring support themes with Product Managers for prioritization, and alert Project Managers to operational risks or dependencies.

---

## Data / Analytics Leads

### Role Summary
Data / Analytics Leads help define how project outcomes will be measured and whether delivered changes produce the intended results. This role may be performed by an analyst, data specialist, or Product Manager, depending on the project.

### Responsibilities
- Translate success metrics into measurement and analysis plans
- Identify instrumentation, data-quality, and reporting needs
- Coordinate analysis of results after release and communicate limitations
- Help teams use evidence to inform follow-up decisions

### Goals
- Make project outcomes measurable and interpretable
- Detect missing or unreliable data before drawing conclusions
- Support evidence-based iteration after delivery

### Typical Communication
- Metric definition and instrumentation discussions
- Dashboards, analysis plans, and post-release outcome reviews
- Findings shared at milestone and stakeholder reviews

### Interactions with Existing Roles
- Partner with Product Managers to define success measures and interpret results; Product Managers own product outcome and prioritization decisions.
- Work with Developers to plan and implement appropriate instrumentation and with QA/Testing to validate relevant data flows.
- Coordinate measurement milestones and reporting with Project Managers so outcome reviews are included in the project plan.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
