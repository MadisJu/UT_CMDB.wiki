## Roles

| Role              | Name          | Responsibilities                                                                 |
|-------------------|---------------|----------------------------------------------------------------------------------|
| Project Lead      | Madis-Julius  | Architecture design, task assignment, implementation, documentation             |
| Developer         | Madis-Julius, Kristjan Orrin, Philip Paškov, Oskar Männik   | Core development (agentless scraping, API integration, data normalization)      |
| QA & Validation   | Kristjan Orrin  | Writing tests, reviewing code, verifying functionality                          |
| Customer Proxy    | Philip Paškov, Madis-Julius| Approves solution proposals, provides feedback, validates deliverables          |
| Technical writer  | Oskar Männik | Documents architecture, APIs, and user guides for internal and external audiences |
| Product Owner     | Eesti Pank    | Project idea         |

---

## Communication Means
Internal Team Communication: GitHub Issues, Wiki updates, and discord.

Customer Communication: Weekly check-ins via email or scheduled video calls.

Meeting Schedule: Set after each meeting.

Documentation: All decisions and updates logged in the Project Wiki and GitHub Issues.

---

## Work process

a. Customer Understanding
Materials: Executive Summary, Architecture Diagram (Lucidchart), Feature List.

Shared via Wiki and walkthrough during meetings.

b. Customer Acceptance
Solution proposal documented in Wiki and presented during meetings.

Acceptance confirmed via email reply.

c. Internal Build Process
Task assignment: Managed via GitHub Projects board.

Implementation: Madis-Julius executes tasks.

Testing: Maybe lol.

Code Review: Self-review with Madis-Julius's feedback if available.

Verification: Manual and automated validation.

Validation: Confirmed against acceptance criteria.

d. Delivery Criteria
Feature implemented, tested, documented.

Pushed to main branch with release tag.

Demo or summary shared with customer.

e. Feedback Collection
Wiki pages containing transcripts of meeting discussions.

Email follow-up and meeting discussion.

f. Definition of DONE
Code implemented and committed.

Tests written and passed.

Documentation updated.

Reviewed and validated.

Accepted by customer proxy.


---

## Scope

Overview
UT_CMDB  Configuration Management Database designed to collect, manage, and visualize system data across diverse environments. It supports  agentless data collection, integrates with Jira Assets API, and accommodates legacy platforms such as Solaris/SPARC. The system aims to simplify IT asset tracking, improve infrastructure visibility, and support sustainable operations.

Iteration Breakdown
Iteration 1: Foundation Setup
Create project repository with initial structure

Define product vision and stakeholder roles

Draft high-level user stories and use cases

Set up Wiki, issue tracker, and communication channels

Conduct initial customer meeting and document minutes

Iteration 2: Core Functionality
Implement agentless data scraping for Linux systems

Develop basic asset visualization dashboard

Integrate Jira Assets API for external asset sync

Define non-functional requirements (e.g. uptime, latency)

Create use case diagrams and sequence flows

Iteration 3: More functionality

Add support for Windows and Solaris systems

Implement asset change tracking and audit logs

Expand test coverage and validation logic

Iteration 4: Finalization and Delivery

Optimize performance and security

Finalize documentation and architectural diagrams

Conduct user testing and gather feedback

Prepare deployment package and handover materials

### Prioritization
Priority    Description
Must-Have    Agentless scraping, Jira integration, basic dashboard, VCS setup
Should-Have    Agent-based support, audit logs, UI refinements
Could-Have    Export to CSV/JSON, historical asset trends, REST API for external tools
Won’t-Have    Mobile app or full SNMP support (out of scope for this phase)

### Time Estimates
90% of tasks ≤ 16 hours

No task > 40 hours

Actual time spent will be tracked and compared post-iteration

---

## Graph 
https://lucid.app/lucidspark/4f20772f-67ef-45ed-a829-c770424f3bc2/edit?viewport_loc=-2773%2C-1010%2C8671%2C4627%2C0_0&invitationId=inv_c850d1c5-e8f2-4a3b-a673-2cd7e26cfd83