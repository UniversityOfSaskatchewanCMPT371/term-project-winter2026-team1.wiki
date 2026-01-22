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

## 5. Software License (Martin)

The software license chosen was GPLv3. The team feels its best that users have the right to view, modify and learn from the system we create. In the interest of providing researchers with better tools to collect and analyze data it's not in the interest of academic integrity for the tooling properties to be hidden.

We chose against the AGPLv3 as the license would confer upon anyone using the API to get access to the back-end's source code could produce unnecessary burdens for the IT administration teams operating the tool.

![the logo for GNU](https://www.gnu.org/graphics/gerwinski-gnu-head.png)

## 6. Architecture and Design Elements
![Backend Architecture Diagram](https://i.imgur.com/hp5gQlX.png)
<img width="1241" height="571" alt="chart_371_ui01" src="https://github.com/user-attachments/assets/edc0b21d-5ac5-414b-96d2-5182dd56f290" />

8. Main Tech Stack Choices

(1) Cross-platform Development with Flutter

According to the stakeholders, the short-term goal of the project is a desktop app that satisfies the basic requirements, but the long-term goal of the project will be a mobile app eventually.
So for the frontend, a cross-platform solution fits the needs of the project.
Flutter is the most mature and popular choice of all the major cross-platform solutions.

(2) Self-hosted Supabase

Supabase provides most of the features that are necessary for the current project, including an tightly integrated system of authentication, Postgres database for tabular SQL data and Supabase Storage for storing large files.
Cybersecurity will be a major concern for this project. Using a mature self-hosted cloud solution will be the most secure way, and it significantly lowers the workload of backend development so we can save time.

(3) Self-hosted PowerSync

One nice-to-have of the project features is offline usage. To address this requirement, self-hosted PowerSync should solve it. PowerSync provides the offline local SQLite database Flutter can use, and it synchronizes and handles conflicts with Supabase.

## 12. Process Structure (CI, Git Workflow, Review)

<img width="2832" height="869" alt="figma CI" src="https://github.com/user-attachments/assets/6d1635dd-9177-44ee-82bb-32ebbc157714" />
(1.) Process Structure will involve an initial "git commit" or git review that will trigger a basic suite of tests to do, smoke tests, static analysis (code style enforcement and general static analysis), general available unit tests on direct code and a build end to end to check for compilation errors and build blockages. This will BLOCK the code from going through if it fails any of these steps.

(2.) Second step will involve a github review involving at least 2 developers, preference is preferred for owners of that area of code, however that is not necessary. This peer review is vital and a strong emphasis on code quality and readability will be involve this review.

(3.) End to end integration test. This will involve the majority of all available tests, limiting it to under an hour. This will NOT include large smoke tests and long term stress testing, this will be done in the NIGHTLY test.

https://www.figma.com/board/65vrI0GSwVvoEc71tZ4CWB/Untitled?node-id=0-1&t=JSkvbLKMbN9d288m-1
