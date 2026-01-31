# Broken Down Syllabus:
Broken down ID1 requirements as reported by Sayem: https://docs.google.com/document/d/1wSB3NsxT6_WrAgOC7b5O72Rhrkk7fqk-D_0S6tQa-gg/edit?usp=sharing

# System Architecture and Design
Please give a thorough breakdown of the following:
## Thorough Characterization of the System Architecture
* Overall Structure of the system (ideally uml diagrams that show api endpoints)
* Major Subsystems/components
  * Structured Characterization of how subsystems depend on each other.
  * Attempt as much granularity as possible
* Architecture's anticipations of software evolvability
  * I.E. How a mobile app will be made from our desktop app
### High Level Design
* Major Design Decisions
  * I.E. Why did we use flutter, powersync and supabase? Why Clean Architecture?
* Component responsibilities
* Seperation of Concerns
* Avoid low-level implementation details
### Architecture Roles and Responsibilities
* What Architectural responsibilities exist
* How responsibilities are divided across components/services
### Placement of services across tiers
* Client vs backend vs data layers
* Any multi-tier structure
* Clear statement of where authority lives
### Use of architectural patterns
* Layerd arch, MVC, client-server, offline-first
* **Can be partial or evolving**
### Anticipated interfaces
High-level description
* Working MVP
  * Can be as minimal as needed
  * If there's no functional executable there must be spike prototype executable(s) in its stead
* Basic Test for Everything
  * Unit Tests
  * Integration Tests
  * Effective Mocking Documentation
* CI PIPELINE that can run all tests (Tests don't need to be extensive)
* Test Framework/Matrix
* Specification form finished
* User Stories
* Structure of Software Skeleton APIs->Frontend
* Risk Matrix
* Spike Prototypes
  * Documentation regarding Spike Prototypes
    * Relaxed requirements. Docs discuss what you did and what you learned, and a teaching tool.
  * Findings from each spike:
    * What was tested
    * What was learned
    * What Decision it informed
  * Connection between spikes and planned system
* Working System State
  * Runnable and stable system state
    * System should build and run, or at least we should have a spike prototype running
  *'
* NO Formal Specification Documentation Needed
---


High-level design
Major design decisions
Component responsibilities
Separation of concerns
Avoid low-level implementation details
Architecture roles and resp
onsibilities
What architectural responsibilities exist
How responsibilities are divided across components/services
Placement of services across tiers
Client vs backend vs data layers
Any multi-tier structure
Clear statement of where authority lives
Use of architectural patterns
Examples (if applicable):
Layered architecture
MVC / MVVM
Client–server
Offline-first
Patterns can be partial or evolving
Anticipated interfaces
High-level description of component boundaries
No API-level detail required
Design and architecture diagrams
Conceptual diagrams
System-level, backend, frontend views as appropriate
Ontologies (if applicable)
Any conceptual data models or domain vocabularies
Especially relevant for structured research data

Spike Prototypes & Technical Risk Reduction
Documented set of focused spike prototypes
Each spike must:
Address a specific technical risk or unknown
Be tightly scoped
Use one or two technologies
Explanation of findings from each spike
What was tested
What was learned
What decision it informed
Connection between spikes and planned system
How spike results influenced architecture or plans

Working System State
Runnable and stable system state
System should build and run
Acceptable alternative:
Runnable spike prototypes instead of full system
Source code repository
Repository exists
Code is organized
Repository structure is documented
Continuous Integration (CI) pipeline
CI configured
Builds run automatically
Early validation (e.g., linting, build checks)
Smoke tests
Basic tests verifying system starts and runs
May be minimal at this stage

Requirements & Planning
Initial requirements
Functional requirements
Non-functional requirements
Both user-facing and derived requirements
Statement of requirements for the next deliverable
Clearly enumerated
Forward-looking
Paper or simple GUI prototypes
User-oriented functionality
Focused on the next milestone, not the current one?
Mini-milestone list
Subtasks planned
Incremental progress checkpoints
Detailed plan for achieving next milestone
Design and architecture intent
Anticipated steps
Critical path
Sub-plans (if applicable)
Plans per work unit or subteam
Initial size/effort estimation
Rough estimate of:
System size
Effort required for ID2

Risk Management
List of identified risks
Technical risks
Process risks
Team risks
Risk report
Risk descriptions
Impact
Likelihood
Mitigation strategies
Contingency plans (if any)

Testing & QA
Test cases and test matrix
What is tested
How tests map to requirements
Test report
Results of tests executed so far
Summary of findings
Defect report
Defects found
Status of defects
Discussion of existing and planned tests
Manual testing
Automated testing
Different test levels (unit, integration, etc.)


Testability investments
Existing or planned
Examples:
Logging
Hooks for testing
Separation of concerns
Design-by-contract
Observability mechanisms
Test harnesses
Any tooling or scripts used to drive the system
Or plans to introduce them before ID2

Process, Team, and Documentation
Documentation of team personnel roles
Roles assigned
Individuals may hold multiple roles
Documentation of reviews conducted
Requirements reviews
Design reviews
Inspection summaries
Meetings with stakeholders
Dates
Purpose
Key outcomes
Activity report
Summary of work done by each member
Activity log
Time estimates
Actual effort (if tracked)
