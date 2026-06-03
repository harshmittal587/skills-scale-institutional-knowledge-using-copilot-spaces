# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

---

## Core Delivery Roles

### Developers

#### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

#### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

#### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

#### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

#### Interactions
- **With Product Manager:** Receive acceptance criteria, clarify requirements
- **With Project Manager:** Attend planning, report blockers, estimate work
- **With QA:** Collaborate on test coverage and acceptance criteria
- **With UX Designer:** Discuss implementation specs and usability constraints
- **With DevOps Engineer:** Coordinate deployments and infrastructure needs

---

### Product Managers

#### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

#### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics
- Partner with Data Analyst for insights and measurement

#### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

#### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

#### Interactions
- **With Project Manager:** Align on timelines, dependencies, and milestones
- **With Developers:** Define requirements, accept completed work
- **With UX Designer:** Validate user needs and design direction
- **With Data Analyst:** Request analytics, measure success metrics
- **With Stakeholder Advocate:** Gather customer feedback and validate priorities

---

### Project Managers

#### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

#### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication
- Track team capacity and velocity

#### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

#### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

#### Interactions
- **With Product Manager:** Align on scope, priorities, and timeline
- **With Developers:** Track progress, remove blockers, facilitate standups
- **With Scrum Master:** Collaborate on process facilitation and team health
- **With Stakeholder Advocate:** Communicate status and risks to stakeholders

---

## Supporting & Cross-Functional Roles

### UX Designer

#### Role Summary
UX Designers are responsible for user research, prototyping, usability validation, and ensuring features meet user needs and accessibility standards. They bridge customer needs with technical implementation.

#### Responsibilities
- Conduct user interviews and research to understand needs
- Create wireframes, prototypes, and design specifications
- Validate design solutions through user testing
- Ensure accessibility and usability standards are met
- Collaborate with developers on implementation feasibility
- Document design decisions and rationale

#### Goals
- Deliver intuitive, user-centered solutions
- Reduce design rework and user friction
- Ensure inclusive, accessible experiences

#### Typical Communication
- Design reviews and feedback sessions
- Prototypes and design documentation
- Acceptance criteria for user experience

#### Interactions
- **With Product Manager:** Validate user needs, inform prioritization
- **With Developers:** Provide implementation specs, review technical feasibility
- **With QA:** Collaborate on usability acceptance criteria
- **With Stakeholder Advocate:** Gather user feedback and validate designs

---

### Data Analyst

#### Role Summary
Data Analysts translate business questions into analytics, create dashboards, and support data-driven decision-making. They measure impact and inform product strategy.

#### Responsibilities
- Define and track success metrics and KPIs
- Create dashboards and reports for stakeholders
- Conduct data analysis to answer business questions
- Identify trends and patterns in product usage
- Support A/B testing and experimentation
- Document data methodology and assumptions

#### Goals
- Enable data-driven prioritization and decisions
- Provide visibility into product health and impact
- Support iterative improvement cycles

#### Typical Communication
- Weekly analytics reports and dashboards
- Data-driven insights for planning meetings
- Retrospective analysis and success measurement

#### Interactions
- **With Product Manager:** Provide insights on feature performance, support prioritization
- **With Developers:** Work to instrument features, define telemetry requirements
- **With Project Manager:** Report on key metrics and project health
- **With Stakeholder Advocate:** Communicate customer usage patterns and satisfaction

---

### Scrum Master

#### Role Summary
Scrum Masters facilitate agile ceremonies, remove impediments, and coach the team on agile delivery practices. They enable the team to work effectively and continuously improve.

#### Responsibilities
- Facilitate daily standups, planning, reviews, and retrospectives
- Identify and help resolve team blockers and impediments
- Coach team members on agile practices and values
- Protect team focus and manage process changes
- Track team health, velocity, and continuous improvement
- Foster psychological safety and collaboration

#### Goals
- Enable consistent, predictable delivery
- Improve team collaboration and efficiency
- Foster a culture of continuous improvement

#### Typical Communication
- Daily standups and sprint ceremonies
- Retrospective action items and follow-up
- Team health metrics and coaching

#### Interactions
- **With Project Manager:** Coordinate process facilitation and timeline management
- **With Developers:** Remove blockers, facilitate collaboration
- **With Product Manager:** Support backlog refinement and sprint planning
- **With entire team:** Foster psychological safety and accountability

---

### DevOps Engineer

#### Role Summary
DevOps Engineers own CI/CD pipelines, infrastructure as code, monitoring, and deployment processes. They enable teams to deploy reliably and observably.

#### Responsibilities
- Design and maintain CI/CD pipelines
- Manage infrastructure as code and environments
- Implement monitoring, logging, and observability
- Support secure, reliable deployments
- Assist with incident response and troubleshooting
- Collaborate on performance and scalability

#### Goals
- Enable fast, safe, automated deployments
- Maintain system reliability and performance
- Reduce deployment risk and mean time to recovery

#### Typical Communication
- Deployment planning and release coordination
- Infrastructure and monitoring documentation
- Incident response and post-mortems

#### Interactions
- **With Developers:** Provide deployment support, infrastructure guidance
- **With QA:** Coordinate staging environments and test infrastructure
- **With Project Manager:** Support release planning and deployment windows
- **With Data Analyst:** Implement telemetry and monitoring

---

### Customer/Stakeholder Advocate

#### Role Summary
Stakeholder Advocates ensure the voice of the customer and key business stakeholders is heard and represented in project decisions. They maintain feedback loops and validate business alignment.

#### Responsibilities
- Gather and synthesize customer feedback
- Represent customer needs in planning and prioritization
- Validate solutions meet stakeholder expectations
- Escalate concerns and unmet needs
- Coordinate stakeholder communication and alignment
- Track customer satisfaction and NPS

#### Goals
- Ensure customer-centric decision-making
- Maintain stakeholder alignment and satisfaction
- Reduce rework from unmet expectations

#### Typical Communication
- Stakeholder updates and feedback sessions
- Customer research and insight reports
- Acceptance and satisfaction validation

#### Interactions
- **With Product Manager:** Provide customer insights, validate prioritization
- **With Project Manager:** Communicate status and risks to stakeholders
- **With UX Designer:** Gather user feedback and validate designs
- **With Data Analyst:** Interpret usage patterns and customer satisfaction metrics

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- Recognize that personas may overlap (e.g., a developer may handle DevOps duties, or a PM may coordinate stakeholders).
- All personas share a commitment to customer value, psychological safety, and iterative improvement.
