A PDF of this document has been provided as outlined in the submission requirements, however it is highly encouraged to instead use the wiki page of the same name as formatting is far better. It can be confirmed that no modifications have been made after the due date by looking at the revision history.

# Source Code Repository
https://github.com/UniversityOfSaskatchewanCMPT371/term-project-winter2026-team1

# Software Architecture
## **System Architecture**  
   This is a mostly CRUD program for archaeological research purposes. For the scope of project implementation in this course, the stakeholders want a self-hosted postgres backend, and a desktop frontend that can be extended to mobile in the future. Additionally, they also list offline support as a nice-to-have feature as Internet connection on the field is not always guaranteed.  
   To address these requirements, we pick self-hosted Suapabase as the backend, self-hosted PowerSync as the sync layer between the frontend and the backend, and Flutter as the frontend, as Flutter projects can output to most platforms without too many issues in ideal situations.  
## **Frontend Architecture**  
   1. We are using clean architecture with Bloc, which allows for a separation of UI, Business logic & Data Layer.  
   2. Bloc is the state management package for event-driven frontend design, which is suitable for declarative UI framework. It can transition among different states based on events.  
   3. PowerSync provides the SQLite database for the frontend. The frontend will use the PowerSync SDK to communicate with the SQLite database.  
## **Use of architectural patterns**  
   1. Clean architecture & BLOC  
      The core of clean architecture is breaking down the application into different features. We make the presentation layer, domain layer and data layer for each individual feature, and organize accordingly. This gives a clean separation among different features and pages.   
   2. Offline first model with sync layer as powersync  
      The data is copied and saved locally. When there is a connection, PowerSync will seek to sync the changes with the backend. When there are multiple devices changing the same data, the conflict resolution rule is the last write prevails.  
## **Anticipated interfaces**  
   1. The flutter frontend is going to communicate with the Supabase backend via the powersync client, which in turn communicates with the powersync backend and is responsible for syncing data between the local sqlite database and the backend Supabase database.  
## **Design and architecture diagrams**  
   1. <img width="1241" height="571" alt="image1" src="https://github.com/user-attachments/assets/f45c6132-f150-4a0e-994a-549330c61681" />
        
   2. <img width="1178" height="684" alt="image2" src="https://github.com/user-attachments/assets/9d87b1c2-2d8d-4c85-8758-b8ca7578f886" />

## **Ontologies (if applicable)**  

# Spike Prototypes

## 1. Spike prototype CI Pipeline and Dockerized system:

The goal of this CI Pipeline was to test our initial docker setup in a github actions pipeline and assess the risk of using our containerized networking in CI Pipeline and test cases. The spike prototype assessed multiple technologies including, github actions, self hosted github runners, dockerized networks and flutter testing pipeline in github.

All the work done on this prototype was done in tandem in the branch “alt-folder-structure’’. It assessed and fixed our networking problems as well as did a rough test of CI pipelining. You can find our super basic yml files in the /.github/ directory. We did not add this directly to our CI as we are still waiting for github runners from the University. In the meantime we ran Theo’s self hosted github runner on a private network at home as a sanity check to ensure the tech stacked work. You can see this in the ‘x’ marked next the repo with all our failed attempts. They weren’t direct failures and were used to test our build pipeline.

The big thing we learned was that there is a major skill/learning curve associated with self hosting a complex system. Supabase, powersync and the flutter application all need to work in tandem on each developer's local system in order to function. Furthermore, the majority of the group does not have experience debugging complicated networking issues such as port conflictions or race conditions on build start ups. This alt-folder-structure addressed this struggle by facilitating the build system with only a few command using docker compose and automated key handling for the database API interactions. Due to the difficulty involved in this and general spike prototype exploring this, CI pipeline was minimal. The major change done is ‘develop’ mandates a pull request and must be code reviewed by 2 people in order to merge.

This investigation allowed us to gain confidence on our initial CI pipeline ideas as well as get up to speed on github actions and familiarize us with the tech stack interacting as a whole system. As a spike prototype goes, this will be used as inspiration for our main id2 feature but will inevitably be deleted.

You can view this spike prototype here: https://github.com/UniversityOfSaskatchewanCMPT371/term-project-winter2026-team1/tree/alt-folder-structure

# Spike Prototype: Integration Testing with Flutter and Chrome

## Goal

The goal of this spike was to check the feasability of implementing integration testing for our Flutter desktop application. One obvious risk of this is seeing if the integration tests are going to be able to run on all team members environments without needing platform specific dependencies. This spike tested two main technologies, Flutter's integration_test package, and ChromeDriver.
A large portion of information and code was taken from here:
https://docs.flutter.dev/testing/integration-tests

## Technologies Tested

- **Flutter integration_test package**: Flutter package for end-to-end testing
- **ChromeDriver**: Driver implementation for Chrome
- **Flutter drive command**: Flutters test driver for running integration tests on different platforms

## What Was Tested

All of the testing for this spike was done locally on my machine, I created a built in flutter counter app and tested the counter button, since it was done locally i will provide a screen recording example.

Testing goes as follows:
1. Launch flutter app in chrome
2. Verify initial UI state (counter should be at 0)
3. Simulate user interaction (click the button to increment counter)
4. Assert expected behavior (counter increments to 1)

### Testing Approach

Three different approaches were tested for running these integration tests:

1. **Mac desktop target** Required full Xcode installation and CocoaPods, too many platform specific dependencies
2. **IOS Simulator**: Also required Xcode, wasn't very appropriate for our desktop first application, may be used if we make it to cross platform developement for this project
3. **Chrome with flutter drive**: Successfully ran tests with only Chrome and ChromeDriver - no platform-specific tooling required

## What Was Learned

### platform specific barriers

Attempts to use flutter test on mac had problems:
- Required full Xcode installation 
- Required CocoaPods for mac flutter apps
- Command line tools alone were insufficient
- A completely different setup is required on Windows/Linux
- This approach would have created too much inconsistency across environments 

### ChromeDriver Version Matching 

ChromeDriver and Chrome browser versions must match exactly. 
**Solution**: Install ChromeDriver matching the Chrome version using:
'$' npx @puppeteer/browsers install chromedriver@144 --path ~/.cache/puppeteer

### flutter drive vs flutter test

flutter has two commands for integration testing:
- `flutter test`: simpler but limited platform support 
- `flutter drive`: more complex but supports web targets like Chrome which is very convenient for us

## Findings

- **Chrome based integration testing is most viable optioin**: all team members can run integration tests regardless of OS, requires only the Chrome browser and ChromeDriver installation

- **Tests run successfully in browser**: Flutter's web driver works correctly for integration testing purposes, successfully simulated a user action and verified state of the program

4. **Flutter drive requires background process**: We need ChromeDriver running as a separate process on port 4444 before test is executed

## Decision

### Use Chrome for Integration Testing

Based on this spike we will use Chrome based integration tests for the main project rather than platform specific simulators so that:
- All team members can run tests without requiring platform specific dependencies
- We can have a consistent test environment across the team

## Implementation Guide

### 1. Check Chrome Version
Visit `chrome://settings/help` to find your chrome version

### 2. Install Matching ChromeDriver
```bash
npx @puppeteer/browsers install chromedriver@144 --path ~/.cache/puppeteer
```
replace 144 with your chrome version

### 3. Add Dependencies to pubspec.yaml
this can be done by running:
```bash
flutter pub add 'dev:integration_test:{"sdk":"flutter"}'
```

pubspec.yaml should now resemble something like:
```yaml
dev_dependencies:
  flutter_test:
    sdk: flutter
  integration_test:
    sdk: flutter
```

### 4. Create Test Environment
```bash
mkdir -p integration_test test_driver
```

Create `test_driver/integration_test.dart`:

add this to `integration_test.dart`:
```dart
import 'package:integration_test/integration_test_driver.dart';
Future<void> main() => integrationDriver();
```

### 5. Write the Integration Test
Create test files in `integration_test/` following the pattern:

```dart
import 'package:integration_test/integration_test.dart';
import 'package:flutter_test/flutter_test.dart';
// import your app

void main() {
  IntegrationTestWidgetsFlutterBinding.ensureInitialized();

  testWidgets('user flow description', (tester) async {
    // this is where youd write the test 
  });
}
```

### 6. Run Tests
In one terminal start ChromeDriver and leave it running
```bash
npx chromedriver --port=4444
```
this is going to be different on windows and linux but i don't have those setup so i can't test it

In another terminal, run tests:
```bash
flutter drive --driver=test_driver/integration_test.dart --target=integration_test/[test_file].dart -d chrome
```

## Conclusion
terminal output should resemble this on passed test:

❯ flutter drive   --driver=test_driver/integration_test.dart   --target=integration_test/app_test.dart   -d chrome
Resolving dependencies... 
Downloading packages... 
  characters 1.4.0 (1.4.1 available)
  matcher 0.12.17 (0.12.18 available)
  material_color_utilities 0.11.1 (0.13.0 available)
  meta 1.17.0 (1.18.1 available)
  test_api 0.7.7 (0.7.9 available)
Got dependencies!
5 packages have newer versions incompatible with dependency constraints.
Try `flutter pub outdated` for more information.
Launching integration_test/app_test.dart on Chrome in debug mode...
Waiting for connection from debug service on Chrome...              7.0s
This app is linked to the debug service: ws://127.0.0.1:50405/rAAP7Ed8YCM=/ws
Debug service listening on ws://127.0.0.1:50405/rAAP7Ed8YCM=/ws
A Dart VM Service on Chrome is available at: http://127.0.0.1:50405/rAAP7Ed8YCM=
The Flutter DevTools debugger and profiler on Chrome is available at: http://127.0.0.1:50405/rAAP7Ed8YCM=/devtools/?uri=ws://127.0.0.1:50405/rAAP7Ed8YCM=/ws
Starting application from main method in: org-dartlang-app:/web_entrypoint.dart.
00:00 +0: end-to-end test tap on the floating action button, verify counter
00:00 +1: (tearDownAll)
00:00 +2: All tests passed!
Application finished.


## Prototype 2
[Spike Prototype App Demo](https://youtu.be/SGLVhzJ9ZfA)


## Prototype 3 pgTAP
We planned to use pgTAP to make unit tests for our database, the prototype was to use basic pgTAP commands for learning purposes.

What was learned:
- that pgTAP provides many functions to do assertions and commands that can be used to count the number of assertions that passed and failed

how to assert that 
- a table exists
- a table has a specified column
- that 2 things are equal (in this case, how to check if the contents of a row in the database was what was expected)



# CI Pipeline Configuration
CI Pipeline status:

Due to the difficulties involved in setting up the builds and the lack of readily available runners. The major pipeline work was not met for id1. Major pieces were developed as spike prototype for the CI pipeline but will be discarded. Steps have been taken to get access self hosted runners early on in id2 and the spike prototype above has given us confidence in completing the following for id2:

1. Blocking git pulls if flutter analyze requirements are not met
2. Initializing/setting up flutter_lints to our project
3. Enforce a commit style using commit-msg hooks (regex check)
4. Setting up a nightly build that runs and moves all daily ‘develop’ changes to main
5. Setting up a build end-to-end test that verifies all systems can come up
6. Enforcing and blocking a git pulls based on the outcome of a unit test suite
7. Setting up an integration test that blocks the git pull if it fails.


This is being tracked here and in more detail. Once refinement is set and our sprint starts these will be completed for id2: https://github.com/UniversityOfSaskatchewanCMPT371/term-project-winter2026-team1/issues/12

# Smoke Test
Since the tests have not been written due to needing a more developed system design, some of the tests we plan to have include:
- creating a new user
- adding an element to the database (Ex a new artifact or dig site)
- try to search for the new entry using the search feature
- try to do a search that excludes that new entry


# Requirements document
This section describes the system's initial requirements, our goals for the upcoming milestone (ID2), and the team's strategy for transitioning from early prototypes to a functional implementation. Stakeholder meetings, Discord conversations, and internal team planning provide the foundation for these criteria.

Initial Requirements

    a) Functional Requirements (user-facing)

These specifications outline the functions that users of the system must be able to do.

    1) Through an application interface, the system must enable the researchers to access data. Direct access to the database is not allowed.

    2) A desktop application is the main development platform. In the future, additional platforms might also be taken into consideration.

    3) Artifacts and sites must be able to be searched and filtered using attribute qualities by the system.

    4) Artifacts must be arranged according to a standardized classification scheme.

    5) The search results must be shown in an easy-to-read table that resembles a spreadsheet.

    6) User authentication and basic role management (admin and normal user) must be part of the system.

    7) New records for sites, levels, and artifacts must be able to be made by users.

    8) Newly created records must be editable and updatable by users.

    9) Advanced search functions should be supported by the system; these will be improved in subsequent phases.

    10) Results should be able to be exported from the system in CSV or Excel formats.

    b) Non-functional requirements (System qualities)

These requirements would be used to describe how the system would perform and operate. 
    1) Stakeholder data ownership must be maintained, and the system must be self-hosted.

    2) Encrypted connections (TLS/HTTPS) must be used for all client-backend communication.

    3) When a connection is available, the system should enable synchronization for offline use.

    4) Functionality and usability should take precedence over aesthetic appeal in the user interface.

    5) Real stakeholder data cannot be moved externally and must stay on authorized hardware.

    6) For routine research use, the system should be dependable and stable.


## Requirements for the next deliverable(ID2)

The main focus for ID2 will be to deliver a usable prototype that supports core research workflows, and by the it should include the following:- 

    1) A functional desktop application with role-based access and login.

    2) An actual database is linked to a functional search interface.

    3) A table that shows the results of the search.

    4) a minimum of one finished process (site, level, or item).

    5) An update/edit function for newly created records.

    6) Encrypted communication is safe.

    7) Basic features for exporting data (if possible).

    8) clear documentation on the system's deployment.


# Test Cases and Test Matrix

| Test number | Location | Feature                                     | Test Level        |
|-------------|----------|---------------------------------------------|-------------------| 
| 1           |          |  Allow user to add an entry to the database | Unit, Integration |
| 2           |          |  Display database content to the user       | Unit, Integration |
| 3           |          |  search feature                             | planned           | 
| 4           |          | manage added data entries                   | planned           |
| 5           |          | user authentification / role system         | planned           |
| 6           |ID1/pgTAP | database schema validation                  | Unit              |


# Test Report

Incremental Deliverable 1 primarily served to develop our understanding of testing a Flutter application. This included individual unit tests, testing multiple components in integration tests, validating Flutter widgets (akin to a UI test) and testing our database structure using PostgreSQL pgTAP tests. Throughout the process of creating spike prototypes, one of the most important advancements in testing was incorporating code validation into an automatic process through our build pipeline. This will ensure that full product development will be well tested, with multiple testing levels included each time the automation is triggered. While spike prototype testing remained rudimentary, this provides us with a good platform of understanding as we move into the next deliverable. 

# Risks
## Risk List and Risk Report

| Rank | Description | Likelihood | Impact | Score | Why | Mitigation Strategies / Contingency Plans |
| -- | -- | -- | -- | -- | -- | -- |
| 1 | External academic workload reducing project capacity | 8 | 7 | 56 | - High likelihood due to concurrent assignments and examinations- Sustained external workload impacts velocity and availability- Affects entire team simultaneously and silently | Mitigation Strategy:- Have scoped sprint goals and conservative estimations- Prioritize core functionality over low priority features- Chosen strategy because workload is predictable and can be planned around with communication |
| 2 | Team members dropping the course | 7 | 8 | 56 | - High likelihood in this course, especially as the course goes on into the later months of the term- High impact due to code ownership and low bus factor- Redistributes workload unevenly | Contingency Plan:- Have someone shadowing for each accountable position who can take over when need be- Ensure shared documentation and code ownership- Chosen as mitigation is not possible once withdrawal occurs |
| 3 | Partial disengagement resulting in reduced effective contribution | 7 | 7 | 49 | - Likely in any long-term group project- Hard to detect early- Impacts team morale and overall productivity | Mitigation Strategy:- Use task tracking (Kanban style) with Github issues- Regular check ins during Scrum meetings with their team- Mitigation chosen to remove disengagement early |
| 4 | Inconsistent team attendance impacting coordination | 8 | 6 | 48 | - High likelihood due to schedule conflicts- Medium impact if asynchronous communication is available and readily used- Increases decision latency as deliverables go on | Mitigation Strategy:- Maintain written meeting summaries- Have issues that are pending approval- Mitigation chosen since attendance can be improved as time goes on |
| 5 | Unclear or evolving stakeholder requirements | 6 | 8 | 48 | - Early on requirements are inherently unstable and prone to change- Potentially high impact on architecture and data modeling- Particularly critical in this project due to data ownership concerns | Mitigation Strategy:- Capture decisions in meeting notes and Github wiki as source of truth- Validate assumptions during meetings with stakeholders- Mitigation chosen to reduce ambiguity early |
| 6 | Stakeholders unable to maintain niche stack | 6 | 7 | 42 | - Flutter, Supabase, PowerSync combination may be unfamiliar- Medium impact post handoff- Affects long term sustainability of the system | Mitigation Strategy:- Emphasize documentation and architectural decision clarity- Avoid unnecessary complications- Mitigation chosen since stack choice is already somewhat decided and promotes well written documentation |
| 7 | Misconfigured security rules causing data exposure | 4 | 10 | 40 | - Moderate likelihood due to complexity of rules- Extremely high impact given the sensitive archaeological data we are working with- Risk could possibly increase with self-hosting | Mitigation Strategy:- Peer review all security-related changes- Mitigation chosen to prevent occurrence and build a secure foundation |
| 8 | Self-hosted infrastructure feasibility and reliability concerns | 5 | 8 | 40 | - Self-hosting adds operational complexity- Failures can block development and testing | Mitigation Strategy:- Start with minimal, documented deployment and build from there- Avoid premature optimization- Mitigation chosen to reduce system fragility |
| 9 | Uncontrolled use of LLMs for code generation impacting academic and project integrity | 5 | 7 | 35 | - Increasing AI use in coursework- Potential impact on academic integrity and grading | Mitigation Strategy:- Establish team expectations for AI usage- Require declaration and review for AI assisted contributions- Mitigation chosen to prevent policy violations early on |
| 10 | Unauthorized access to API or database services | 3 | 10 | 30 | - Extremely high impact if it occurs due to sensitive data being exposed | Mitigation Strategy:- Restrict exposed endpoints- Enforce authentication from initial setup- Mitigation chosen as prevention is essential |

# Mini-Milestone plan
Milestones are generally defined by us to mean end-to-end user requirements fully implemented into our system. Mini-milestones are those that support incremental progress.
## Development Environment Setup
- Create a streamlined set-up such that any developer can easily onboard onto the project on their (Windows/Mac/Linux) Machine
- Document the set-up process to ensure it is understandable
- Ensure team 1 can construct and manage the project

## Authentication System
- Establish a login system
  - Account Creation can be done by CLI
- Create two user roles (Admin and User)
  - User has a tiny subset of permissions
## Search and Results Display
- Create a search interface
- Create a back-end call for the interface to utilize
- Display findings as a table
## Create Workflow
- Use the UI form to create entries
- Save to the database
  -Some form of input verification would be very nice to have, but is out of scope at the moment
## Edit and Export Features
- User is able to edit records
- Ability to export cells as CSV
## Testing and Demo Preparation
- Conduct system testing
- Implement smoke test suite

# Next Deliverable Plans
* Roles and Authentication Systems
* Search and table visualization
* Adding to the database
* Editing
* Requesting Deletion
* Enable Encryption
* Build a Test Suite
* Large "Blob" File-Handling


# Effort/Size Estimation
Effort and Size Estimation was not formally done for this deliverable. The plan currently is that the project manager will explain Estimation techniques and planning poker along with refinement strategies on Tuesday, February 3rd.

# GUI/Paper Prototypes
## Yousif's Prototype
<img width="747" height="560" alt="image" src="https://github.com/user-attachments/assets/f97e329f-8b8d-4b1c-9d19-223c71c596c1" />
<img width="747" height="560" alt="image" src="https://github.com/user-attachments/assets/fc556a09-c29c-4ebb-9e06-eae60d90f186" />
<img width="747" height="560" alt="image" src="https://github.com/user-attachments/assets/d70a85ee-65bb-4b06-b6f0-a44eebb79677" />

## Sayem's Prototype
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/c9ebbe2e-824b-4836-89b2-2a73babf29da" />

## Talha's Prototype
<img width="2944" height="2059" alt="image" src="https://github.com/user-attachments/assets/0b2a2cdb-b507-4e30-8d76-8c1757fac746" />

## Jake's Prototype
[Figma Link](https://www.figma.com/board/W88JK1JWOD3HydGdiq8V72/cmpt-371?node-id=0-1&p=f&t=1A70kdrvzmAgnbNe-0)
<img width="1357" height="405" alt="jakeFigma" src="https://github.com/user-attachments/assets/a6660fee-b95f-4467-9609-e2bc10dd7f88" />

# Role Documentation
<img width="1235" height="1260" alt="image" src="https://github.com/user-attachments/assets/c29b8faf-e885-48ab-80b3-44e7d3468653" />


## Shadowing Responsibilities
| Role | Shadow |
| --- | --- |
| Martin (PM) | Sayem |
| Theo (BM) | Himanshu |
| Talha (RM) | Yousif |
| Huayi (T/D Lead) | Jonathan |
| Matt (T/D Lead) | Tyler |


# sEARCH API/CMS ID1 Inspection Report
https://docs.google.com/document/d/1YOduGfGzgr2AP9yBv8e2u6h7zZ8aznwRddiXmQeG1pg/edit?tab=t.kqeq8p14zn2j

Review Date: 02/01/2026  
Reviewer(s): Huayi, Jonathan, Theo, Tyler, Martin  
Moderator: Martin  
Notetaker: Martin

Type of Review: Walkthrough   
Artifact: CI Building  
File(s) Reviewed: flutter.yml, flutter-linter.yml, github runner, action runner repo  
Author: Theo (Build Master)

Discussion: 

Defects Found:

* Theo had no access to runners and used his own self-hosted option, which is a security risk  
* Build failures are not linked to a notification service  
* No end-to-end testing framework

Rework Required:

* Setup of github runners on university VMs  
* Investigate browser testing frameworks like playwright

Type of Review: Walkthrough   
Artifact: Repo Folder Structure  
File(s) Reviewed: windows-docker-compose.yml, powersync Dockerfile  
Author: Jonathan, Theo

Defects Found:

* Windows Directory issues with docker-compose  
* Repo Branches need some sort of tagging  
* Final product should have some collaboration with the shíshálh nation  
* Setup required for supabase self hosting  
  * Difficulty in securing system  
* No clear release tagging system

Rework Required:

* Development Environment will require devs to use an Ubuntu VM/ WSL OR a rework to the windows compose file is needed  
* Simplification of production server and hardening

Type of Review: Walkthrough   
Artifact: Clean Architecture Repo Setup  
File(s) Reviewed: frontend/flutter\_counter clean\_architecture branch  
Author: Huayi

Defects Found:

* Far more complicated for developers to implement than MVC/MVVC  
  * MVC/MVVM were researched, but decided against  
* Overthinking

Rework Required:

* Better documentation to illuminate how clean Architecture works


# Activity Reporting
Google Sheet: https://docs.google.com/spreadsheets/d/1o4vFhKCiq02quuCC48cgvvDSpquEm_9buHUg7m_bFiY/edit?usp=sharing

Group Total Hours: 160.5

|NSID  |Total Hours|Name              |
|------|-----------|------------------|
|mat534|18         |Thingvold, Martin |
|qzl241|8          |Hassan, Talha     |
|brw789|6.5        |Evertman, Jacob   |
|huh742|51         |Huang, Huayi      |
|ytq183|2.5        |Warda, Yousif     |
|jxa417|4          |Berry, Matt       |
|trb702|26         |Buckley, Theo     |
|tsc221|3.5        |Chow, Tyler       |
|jtm813|14         |Mutakura, Jonathan|
|eav357|25         |Khondaker, Sayem  |
|Xtg264|2          |Bawa, Mandeep     |

## Breakdown By Activity
|Date  |NSID |Current Role      |Task Description                                                                                                  |Category                |Estimated Hrs|Actual Hrs|Status      |Notes                                                                           |
|------|-----|------------------|------------------------------------------------------------------------------------------------------------------|------------------------|-------------|----------|------------|--------------------------------------------------------------------------------|
|1/24/2026|mat534|Project Manager   |Create more chat spaces to accomodate separate teams                                                              |Planning                |0.25         |0.25      |Done        |                                                                                |
|1/22/2026|mat534|Project Manager   |Email Stakeholders to setup ID1 Planning meeting                                                                  |Planning                |1.5          |1         |Done        |                                                                                |
|1/25/2026|mat534|Project Manager   |Prepare for 01-25 Meeting                                                                                         |Planning/Docs           |0.5          |0.5       |Done        |                                                                                |
|1/26/2026|mat534|Project Manager   |Setup Activity Log Spreadsheet                                                                                    |Docs                    |2            |1         |Done        |Trying to add more validation rules to make entry easy                          |
|1/26/2026|qzl241|Risk Manager      |Created a test flutter app and did a flutter course                                                               |Spike Prototype         |3            |4         |Done        |                                                                                |
|2/1/2026|mat534|Project Manager   |Place Project Requirements in the Wiki                                                                            |Docs                    |1            |1         |Done        |Lost work due to a power surge.                                                 |
|1/27/2026|brw789|Test Team         |create low fidelity UI prototypes                                                                                 |UI/UX                   |1-2          |1.5       |Done        |                                                                                |
|1/27/2026|huh742|Dev Lead          |Docker backend self-hosting exploration                                                                           |Spike Prototype         |40           |40        |Done        |                                                                                |
|1/27/2026|qzl241|Risk Manager      |create low fidelity UI prototypes                                                                                 |UI/UX                   |1            |1         |Done        |                                                                                |
|1/25/2026|mat534|Project Manager   |Planning Stakeholder Meetings                                                                                     |Stakeholder Coordination|1            |1         |Done        |                                                                                |
|1/27/2026|ytq183|Dev Team          |created low fidelity sketches for the UI prototypes                                                               |UI/UX                   |1-2          |2.5       |Done        |                                                                                |
|1/27/2026|jxa417|Test Lead         |Created test team issues for spike                                                                                |Spike Prototype         |1            |1         |Done        |                                                                                |
|1/26/2026|jxa417|Test Lead         |Create workflow process templates                                                                                 |Docs                    |1            |2         |Needs Review|                                                                                |
|1/27/2026|trb702|Build Master      |Ensure stability in docker end-to-end                                                                             |Spike Prototype         |2            |14        |In Progress |                                                                                |
|1/30/2026|trb702|Build Master      |Spike prototype on CI                                                                                             |Spike Prototype         |2            |7         |In Progress |                                                                                |
|1/30/2026|qzl241|Risk Manager      |Eliciting Risks and Reordering Risks from ID1                                                                     |Docs                    |0.5          |1         |Done        |                                                                                |
|1/28/2026|trb702|Build Master      |Enable docker support on windows                                                                                  |Builds                  |2            |5         |In Progress |                                                                                |
|1/31/2026|tsc221|Test Team         |spike prototype for pgTAP                                                                                         |Spike Prototype         |1            |2.5       |Done        |                                                                                |
|2/1/2026|mat534|Project Manager   |Meeting to confirm project requirements                                                                           |Planning                |1            |1         |Done        |                                                                                |
|2/1/2026|mat534|Project Manager   |Setting wiki page for meetings, Roles, requirements                                                               |Docs                    |1            |1         |Done        |                                                                                |
|2/1/2026|tsc221|Test Team         |worked on the test matrix                                                                                         |docs                    |0.5          |1         |Done        |I haven't added people's tests yet, since I don't know the details              |
|2/1/2026|qzl241|Risk Manager      |Mitigation Planning for Risks Document                                                                            |Docs                    |1.5          |2         |Done        |                                                                                |
|1/26/2026|jtm813|Dev Team          |Worked on the local dev envoironment for the frontend to communicate with the backend via docker & a local network|Builds & Development    |1            |3         |Needs Review|                                                                                |
|1/28/2026|jtm813|Dev Team          |Continued work on the local development environment                                                               |Builds & Development    |1            |4         |Needs Review|Some people still experiencing errors on the local windows environment          |
|1/30/2026|huh742|Dev Lead          |Brick plugin exploration                                                                                          |Planning                |5            |5         |Done        |Too complex to use if PowerSync works                                           |
|2/1/2026|huh742|Dev Lead          |Meetings and documentations for ID1                                                                               |Docs                    |6            |6         |Done        |                                                                                |
|2/1/2026|jtm813|Dev Team          |Infrastructure & bug cleanup                                                                                      |Builds & Development    |3            |7         |Done        |                                                                                |
|2/1/2026|mat534|Project Manager   |Collecting all of the Documents in the wiki                                                                       |Docs                    |4            |4         |Done        |                                                                                |
|2/1/2026|brw789|Test Team         |Integration test spike prototype                                                                                  |Spike Prototype         |5            |5         |Done        |                                                                                |
|2/1/2026|jxa417|Test Lead         |modified test matrix and added test report for id1                                                                |Docs                    |1            |1         |Done        |                                                                                |
|2/1/2026|mat534|Project Manager   |Tagging Release and finishing Wiki                                                                                |Docs                    |1            |1         |In Progress |                                                                                |
|1/25/2026|eav357|Dev Team          |Flutter + Supabase setup and practice                                                                             |Spike Prototype         |3            |3         |Done        |                                                                                |
|1/26/2026|eav357|Dev Team          |Integrating PowerSync to Supabase and Flutter                                                                     |Spike Prototype         |2            |4         |Done        |                                                                                |
|1/28/2026|eav357|Dev Team          |Design UI prototype on Canva                                                                                      |UI/UX                   |1            |1         |Done        |                                                                                |
|1/28/2026|eav357|Dev Team          |Advanced Flutter + Supabase practice                                                                              |Spike Prototype         |3            |3         |Done        |                                                                                |
|1/29/2026|eav357|Dev Team          |Phase A (Supabase + Flutter) of spike prototype app including basic unit tests                                    |Spike Prototype         |4            |4         |Done        |                                                                                |
|1/30/2026|eav357|Dev Team          |Finish Phase A of spike prototype app                                                                             |Spike Prototype         |2            |2         |Done        |                                                                                |
|1/31/2026|eav357|Dev Team          |Phase B (Supabase + PowerSync + Flutter) of spike prototype app                                                   |Spike Prototype         |3            |4         |Done        |                                                                                |
|2/1/2026|eav357|Dev Team          |Finish Phase B of spike prototype app                                                                             |Spike Prototype         |4            |4         |Done        |                                                                                |
|1/26/2026|mat534|Project Manager   |Discussing Tooling Decisions                                                                                      |Planning                |0.25         |0.25      |Done        |                                                                                |
|1/31/2026|Xtg264|Dev Team          |Requirements section for ID 01 (point 4)                                                                          |Docs                    |2            |2         |Done        |                                                                                |
|2/1/2026|mat534|Project Manager   |Communication with developers throughout Project                                                                  |Communication           |6            |6         |Done        |I felt like this was a lot of my time sink, but it's very difficult to calculate|


# Stakeholder Meeting Notes
[Google Docs Link](https://docs.google.com/document/d/1YOduGfGzgr2AP9yBv8e2u6h7zZ8aznwRddiXmQeG1pg/edit?tab=t.a9jxt0b5lx3c)

## Stakeholder Meeting **Wednesday, Jan 28**

## **Duration:** 10:30am \- 

## **Attendees**

* Attendees: Huayi, Martin, Jake, Matt, Yousif, Sayem  
* Recorders: Tyler, Martin
* Stakeholder(s) present:  Dr Stuart, Bennett, Dr Clark,
### Note
This is the meeting notes in full, the software requirements are more clearly defined above. This has been used as our source of truth.

### **Goals**

- Refine specification requirements  
- Get feedback on UI prototypes  
 
### Must have features:

* An application that connects to the database  
  * Researchers cannot connect directly to the database  
* Desktop Client for said application  
  * The tools we’re using will be able to make mobile/web systems relatively easily, but we feel that’s out of scope for now.  
  * Staged building \- research oriented \-\> public/management oriented  
* Researchers are able to search the database, through filtering by different components  
* Artifacts are able to be categorized  
* Data visualization will be basic. Likely in the form of a spreadsheet  
  * We mocked up a few ideas  
  * Everything up to faunal sample is well defined:\>  
  * Make software good enough for refactoring

* Login System  
  * Basic Role System  
    * Admin check  
    * ‘User’ will have very limited permissions as a proof of concept for the project. Further development time would be needed to get this right. 

* Advanced Search  
  * This needs further refinement. Plain SQL seems like a surefire bet, or even SQL statements that go through “data sanitation”.

* All communication between ‘remote’ database and the researcher’s computer goes through HTTP/TLS Encryption

The data validation rules for the following two use cases could 

* “Add/Create”  
  * New site  
  * New level  
  * New artifact

* A way to Edit and Update new data  
  * Hoping to have strong data validation rules



- Some smaller projects letter them and use report descriptions  
- Could try to support both by keying?

### Maybe features

* Export to arcgis or other apps  
  * We can probably consider it in our UI, but the actual work may be out of scope  
* Photos/Audio/Large file handling  
  * Adding these may be problematic  
  * Just focus on images. (Can be small)  
* Online Functionality

### Open Questions

* How does data ownership work in your estimation?  
  * In creating new entries in the database  
  * In accessing the database, a copy is made on your machine.   
  * Expected and Understood
--- 
##  Meeting notes:

- DJRX6 (letter LAT/Long) num site discovery  
- Multiple fields, event search  
- Basic search goes through all fields and does some matching?  
- Advanced search AND OR, column based.  
- Collection date and Estimated age of artifact/fauna  
- Researchers should be able to add categories (add faunal/whatever)  
- Users should not be able to delete anything  
- Page to create more users is nice to have.  
- Arch branch in BC has a pretty similar component, form \-\> site with more info and if there’s more than one site a more csv oriented output makes sense

- Archaeology info
  - Depth below surface \- 10 cm increments  
  - Northing and easting

- Action causing deletion should be reviewed.
- Taxon, species, etc you can add more categories.
  - Not new column/schema. Rows.
- Logos\!\!

End of Martin's section of notes, beginning of Tyler's.
--- 
- Envisioned development/versions in steps

- Desktop to start, on a few machines in their offices  
  - Want it to grow to a public museum interface  
  - Then to mobile (they are using Ipads)  
  - ^ feature teams should have the ability to do the above  
- Does it need to have a uniform interface  
  - In the end yes, but it doesn’t have to  
- Research oriented then becoming more public and management oriented  
  - Up to us how we want to do it, whether it is just focusing on the first thing while having the other in mind (keep it possible)  
- Should be easy to upload data and download  
- Can we turn off powersync on mobile?  
  - Is afraid of someone messing up  
- What powersync does  
  - Provides a local database and a sync (server?) to sync with the server  
- Need to be careful about conflict resolution  
- Database dump file they provided  
  - Didn’t provide the entire schema  
  - Doesn’t have burn analysis  
  - Somewhat has the samples  
  - DO NOT TREAT IT AS THE DEFACTO SCHEMA THEY WANT  
  - Everything up to sample faunal(?) is pretty well defined  
    - Sites, levels, units, excavators, excavations,   
      - Also materials and material descriptors but not as important  
    - ER diagram  
  - Sent us a headers file, each header is a column in the CSV  
- CSV is totally denormalized  
- The faker data (can treat as valid data for our designs)  
- Do they plan to add columns later  
  - For us, they said we shouldn’t consider it  
  - We can treat the final schema as fixed  
  - If they do plan to add columns, they will make someone else refactor it  
- For data sets, making sure that they follow the format  
- Site generator will generate a properly formatted site  
- Depth(?) will be in 10cm increments   
- Column for northing(?) and easting (?)  
- Data types are likely to be strings  
- How should audio and images be stored  
  - There will be images (are pngs), but can be compressed jpegs  
  - Audio and video will be later thing  
  - Definitely not audio right now  
- Having an album of images would be nice  
  - Being able to flip through bear images, or site images  
  - Filter system for the images as well  
- What kind of search features should we aim for  
  - Location (site)  
  - Taxa represented (species and genera)  
    - How many large animals were found at a site  
    - Some will be unidentifiable  
      - Small mammal  
- Board numbers are latitude and longitude, last numbers are the order they were discovered  
  - I think is the site location number  
- Questions they would get  
  - How much cider charcoal was found at a site  
  - Number of large mammals at a site  
  - How many fish were found at a certain level  
- If general search is achievable, do it  
  - They cannot tell us which keys to index and columns to look at  
- How advanced search should look like  
  - Something like searching for research papers  
- How do you want the data entry to look like (sort of didn’t answer it)  
- Specific things we need to filter by  
  - The columns  
  - Once you select site, it should restrict what levels you have access to, etc  
- Need 2 dates, date it was found, and age

### For UI

Jake’s design

- It would be nice to have a list display  
- But also for some stuff like artifacts having a forum display all the information about that artifact would be nice  
  - Seem to like Jake’s(?) idea  
  - Would like the idea of a traditional list and one that has thumbnails  
    - Would be ideal for the museum (which isn’t a priority for us?)




Yousif’s UI design

- Researchers should be able to add categories  
  - Just because they found an albatross at a site, should have to have an admin to add it  
- Regular users should not be able to delete information or edit  
  - Should be admin role  
- Bennett likes how it has a page for inputting data and one for adding users (?)  
- Not sure between Jake’s design and Yousif’s

Sayem’s design

- Something wide open like that could be useful like being able to see some information already in the database while adding new data  
  - Like suggestions

- Something like excel or CSV would be fine for viewing it

Missed a bit that Martin said he got (something about CSVs and what it's like in some other places or what others did? (I’m really not sure what I missed but that’s my best guess))

Users

- Should be able to add items and categories  
  - Can add more items in the same column (add a new animal or something)  
  - Can only add rows  
- Cannot delete or change

- Not a column per category  
- Wouldn’t go off of what is in the database they have (there are columns they don’t use / don’t want)  
- For the online functionality  
  - Huayi was talking about cloud  
    - As soon as they start putting in interview data, that has to be on physical hardware (that is the sensitive data)  
    - The stuff we will be working with is fine for now  
  - They are fine if the sync happens months later, doesn’t have to be in real time  
  - Up to us whether we do cloud or local

- They can bring in the IT people in when we are ready  
- We would like to talk to the grad students at some point because they will be the end user  
- They like to see their logos on things  
- Emailed Martin the excel of how the data is currently set up, but keep in mind that they might not want all the columns

- And and ors (programming conditionals)  
  - Assume complete ignorance on it  
- Fine to share faunal excel data with team  
- Import export feature  
  - They think it is impossible to import with their current dataset  
- If we have questions about what should and shouldn’t be included, can ask them (Terry?)  
- Really don’t want people to be able to get into the backend and screw with things  
- Prof wanted us to ask about the licensing again  
  - Talked about copy left  
    - Martin thinks okay for academic purposes  
  - MIT license       
    - Is what we will go with (?)  
  - So long as people are allowed to change it later on, it is fine

- Local support  
  - Whoever who has access to the device has access to the system

- Reason why they were hesitant in giving us the excel (my notes are a mess in this section, Benett was just talking with Martin)  
  - Talk to (dr stuart?) for sample, faunal  
    - Something about a bag  
    - Way more complicated then it needs to be (?)  
  - Many things are either in a weird spot or are irrelevant  
  - Taxonomy has a really defined hierarchy  
    - Want to be able to search by shashal name, common name, and latin name  
  - Also want to be able to have shashal(?) things  
  - level , location details, and ???  




# Presentation Slides
To be submitted at a later date.
