Requirements and Accountable Roles:

| No. | Requirement | Owner |
|---|---|---|
| 1 | Chosen Project Description | Martin |
| 2 | Roles Within the Team | Martin |
| 3 | Project Documentation | Martin |
| 4 | Issue Tracking | Martin |
| 5 | Software License | Martin |
| 6 | Plans for Software Evolvability and Modifiability | Yousif |
| 7 | Start on Architecture and Design Elements | Sayem (Back End), Mandeep (Front End) |
| 8 | Tech Stack Choices | Huayi (Tech Stack), Himanshu (CI) |
| 9 | Repository Structure | Theo, Talha, Himanshu |
| 10 | Spike Prototypes | Himanshu, Theo, Matt |
| 11 | Inspections | Himanshu, Theo, Matt |
| 12 | Process Structure (CI, Git Workflow, Review) | Talha, Himanshu, Theo |
| 13 | Plans for GitHub Actions and Build Pipeline(s) | Himanshu, Theo, Matt |
| 14 | Build/Test Status Reporting | Himanshu, Theo, Matt |
| 15 | Plans for Testability | Himanshu, Theo, Matt |
| 16 | Plans for Investments in Testability | Himanshu, Theo, Matt |
| 17 | Initial Thoughts on Top 10 Risks | Talha |

***

# Deliverable Descriptions
## 1. Project Brief
A CMS/API that will allow Archaeologists to input data in a standardized way while maintaining shíshálh artifact data ownership.

## 2. Roles Within Team
![Graphical Representation of Team Roles](https://i.imgur.com/BhkeNPM.png)
For this presentation the leadership group wanted to present. For the following deliverables we're excited to have more of the team speak about what they're working on. We discussed making two teams that each consist of devs and testers which would remove some of the hurdles that may occur between test-dev communication. Instead we decided on having a 'buddy' or 'pair' system where scrum teams will be organized with their Role leader and each tester has a respective developer. For now we put Jonathan with

## 3. Project Documentation
The team experimented with Confluence, and decided that the integration that GitHub's Wiki offered would be better for this project. For meeting notes which are often a collaborative effort we are using Google Docs, with important architectural decisions being put onto the wiki. The wiki will act as our single source of truth.

There are some issues with GitHub's Wiki, for one it doesn't have support for sub-pages which means that a thoroughly large project can hat integrations with Jira become increasingly difficult to navigate. The team intends to address this by utilizing Section headers which can be navigated in a similar manner.

Since there will be sufficient complexity to this project from user and administrator standpoints a well written manual for both cases is important. The team has yet to decide on a solution to write said manual.

## 4. Issue Tracking

When the team decided against using Confluence the advantages of Jira were subsided. GitHub's issue tracking and Kanban board are east to use, familiar to those of us with Gitlab experience and well integrated.

## 5. Software License

The software license chosen was GPLv3. The team feels its best that users have the right to view, modify and learn from the system we create. In the interest of providing researchers with better tools to collect and analyze data it's not in the interest of academic integrity for the tooling properties to be hidden.

We chose against the AGPLv3 as the license would confer upon anyone using the API to get access to the back-end's source code could produce unnecessary burdens for the IT administration teams operating the tool.

![the logo for GNU](https://www.gnu.org/graphics/gerwinski-gnu-head.png)

## 6. Plans for Software Evolvability and Modifiability

(1) Plans for the Software Evolvability - Over time but also throughout the process

The primary goal of software evolvability is to ensure the system will be capable of adapting to changes during both the development phase and throughout the project due to evolving requirements. The stakeholder indicated the project is a research tool developed using an existing dataset; therefore, the system will be designed to remain flexible and adaptable rather than to be confined to a fixed set of features. If there are any changes to how researchers need to use the system, it should be possible to add new artifact categories, tags, and data types into the system and support those additions without having to fundamentally redesign the system for each addition.

A central API will be used to route all interactions with the database, which will allow for the introduction of new features or client applications while keeping changes to the backend minimal. Although the primary focus will be developing the desktop version of the product, the backend system will be designed to support other platforms in the future if needed.

(2) Plans for Software Modifiability

for the modifiability aspect, the main goal is to make certain changes feel more safe and more easier than usual. When something changes to the backend or database should not cause the rest of the system to fail or require large rewrites.To support this, the client will never connect directly to the database and will instead go through the API. The client, backend, and database will remain separated so changes stay contained to one part of the system. This makes bug fixes, updates, and small improvements easier to apply and test without affecting unrelated areas of the project (future teams can update parts of the system without needing to understand or change everything at once.”) .


## 7. Architecture and Design Elements
### Back End Architecture 
![Back End](https://i.ibb.co/pBVnWL6S/s-EARCH-Architecture-Diagram-drawio-3.png)

### Front End Architecture 
<img width="1241" height="571" alt="chart_371_ui01" src="https://github.com/user-attachments/assets/edc0b21d-5ac5-414b-96d2-5182dd56f290" />

## 8. Main Tech Stack Choices

(1) Cross-platform Development with Flutter

According to the stakeholders, the short-term goal of the project is a desktop app that satisfies the basic requirements, but the long-term goal of the project will be a mobile app eventually.
So for the frontend, a cross-platform solution fits the needs of the project.
Flutter is the most mature and popular choice of all the major cross-platform solutions.

(2) Self-hosted Supabase

Supabase provides most of the features that are necessary for the current project, including an tightly integrated system of authentication, Postgres database for tabular SQL data and Supabase Storage for storing large files.
Cybersecurity will be a major concern for this project. Using a mature self-hosted cloud solution will be the most secure way, and it significantly lowers the workload of backend development so we can save time.

(3) Self-hosted PowerSync

One nice-to-have of the project features is offline usage. To address this requirement, self-hosted PowerSync should solve it. PowerSync provides the offline local SQLite database Flutter can use, and it synchronizes and handles conflicts with Supabase.

Backend Testing:

Supabase Unit Testing will involve unit Testing with pgTAP

Integration Tests and API testing will increase reliability by using Flutter's integrated testing systems. Powersync natively supports flutter and can allow direct API and local DB testing on the clientside.

Frontend Testing:

Frontend testing will mainly consist of built in flutter technologies, this includes flutters 'integration tests' package and it's built it unit and widget testing. Flutter's end to end testing framework is vast and SHOULD cover most testing situations for direct front end implementation.

## 9. Repo structure

Repo structure will involve both the CLIENT and SERVER existing in the same repo, all testing will also be embedded in the repo along all source code. The structure will have a MASTER/main that will require the CI pipeline to be completed in order to merge, development branches are allowed and do not need to follow CI pipeline until they are "merged" with the master. Large branches are heavily discouraged.

## 10. Spike prototypes

Spike prototypes will be strongly time limited in order to stop scope creep and not spend too much time on prototyping. Spike prototypes will be setup before development begins and clear timelines will be given. Team members shall consistently communicate progess and rely on SCRUM daily meetings in order to communicate about blockers and shifts required to requirements due to experimentation on their prototype.

## 11. Inspections

Inspections will involve an AC (Acceptance criteria) objective set on epics/features. This will involve clear output on who is required to review the acceptance criteria and that feature/ticket CANNOT be set to complete until the acceptance criteria are done. Acceptance Criteria can include, clear manual testing, stakeholder requirements that must be finished/completed in this 'inspection' or automated testing that must PASS before the ticket can be closed.

## 12. Process Structure (CI, Git Workflow, Review)

<img width="2832" height="869" alt="figma CI" src="https://github.com/user-attachments/assets/6d1635dd-9177-44ee-82bb-32ebbc157714" />
(1.) Process Structure will involve an initial "git commit" or git review that will trigger a basic suite of tests to do, smoke tests, static analysis (code style enforcement and general static analysis), general available unit tests on direct code and a build end to end to check for compilation errors and build blockages. This will BLOCK the code from going through if it fails any of these steps, including static analysis.

(2.) Second step will involve a github review involving at least 2 developers, preference for reviews are owners/managers of that area of code, however that is not necessary. This peer review is vital and a strong emphasis on code quality and readability will be involve this review.

(3.) End to end integration test. This will involve the majority of all available tests, limiting it to under an hour. This will NOT include large smoke tests and long term stress testing, large tests will be done in the NIGHTLY test.

## 13 Plans for Github Actions and Build Pipelines

Number 12 already discusses the basic walk through for build pipelines and it's associated github actions. Direct actions are not set in stone and are dependent on what programs are needed to accomplish the build. Basic logging capacities are available with git hub actions and Logging severity already exists in Dart for Flutter. Github actions notifications will be enabled only on if a failed task occurs. Basic html reports are already available to allow a clean output on git commit testing, nightly tests, final git pull tests and unit testing.

## 14 Build/Test Status Reporting

Reporting will be focused around git hub actions executing CI and automated testing. GITHUB ACTIONS will handle basic error reporting for developers and research is continuing on potential VECTOR log collection and Grafana log centralization. As of writing, the focus will be on basic log collections using stdout and stderr and programmatic log escalation.

https://www.figma.com/board/65vrI0GSwVvoEc71tZ4CWB/Untitled?node-id=0-1&t=JSkvbLKMbN9d288m-1

## 17 Initial Thoughts on Top 10 Risks
| Rank | Risk | Likelihood | Consequence | Score |
|---|---|---|---|---|
| 1 | External academic workload reducing project capacity | 8 | 7 | 56 |
| 2 | Inconsistent team attendance impacting coordination | 8 | 6 | 48 |
| 3 | Unclear or evolving stakeholder requirements | 6 | 8 | 48 |
| 4 | Stakeholders unable to maintain niche tech stack | 6 | 7 | 42 |
| 5 | Misconfigured security rules causing data exposure | 4 | 10 | 40 |
| 6 | Self-hosted insfrastructure feasability and reliability concerns | 5 | 8 | 40 |
| 7 | PowerSync breaking changes or sync instability | 5 | 7 | 35 |
| 8 | Loss of early momentum on initial deliverables | 5 | 7 | 35 |
| 9 | Unauthorized access to API or database services | 3 | 10 | 30 |
| 10 | Team members dropping the course | 3 | 8 | 24 |

# Presentation as shown on 2026-01-26
[ID0 Presentation.pdf](https://github.com/user-attachments/files/24812567/ID0.Presentation.pdf)
