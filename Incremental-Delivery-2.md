# Preamble

In preparing this Document great care was taken to ensure that the experience of the Graders was prioritized.
Unfortunately the GitHub Wiki and markdown generally is not the most suited for creating a large outline as we have done.

Wiki styling is not as strong as the team would like. 
If you are viewing the document on the [CMPT371 sEARCH Team Wiki](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-winter2026-team1/wiki/Incremental-Delivery-2) The sidebar has been ordered in a tree as so:

- Topic
    - Subtopic (If Applicable)
        - Subtopic Section (If applicable)

Each of these topics is classified by their heading size in the document.


---

# Software Architecture and Development work

## UI High Fidelity Prototype
Below is a flow chart of our high fidelity ui design. following meetings regarding project scope we have decided to cut out all "nice to haves" in order to give us a better chance at getting this project completed. We have cut many potential freatures from the previous UI designs that were talked about in id1 and from early designs in id2. Some of these cut features would include having a page for the admin to control user accounts, an export feature, the ability to edit the spreadsheet directly, a settings window, and the delete feature. Although this may seem extreme it gives us a much better chance at delivering more professional product that is more within our scope and timeframe.
![alt text](image.png)

![alt text](image-1.png)
![alt text](image-2.png)

## Spike Prototype
Backend Initialization Test Script (Spike Prototype - Experiment)
A bash test script was written for testing that the Supabase backend, docker services are running properly and are accessible. This bash test script stops all currently running containers, starts the backend again, restarts the Supabase service from within the ubuntu_vm container, performs a few simple http calls to ensure the most common backend services are working properly, then cleans up after itself.

A short video (no audio) has been included to demonstrate what the test script does during its run time itself:

[Demo Video for the Spike Prototype](https://www.youtube.com/watch?v=PEL0L9McUlg)

As noted above, the method of testing described does not meet the criteria for a good integration test. This is because the test will only verify if a service is "available" to some extent and does not verify how the system reacts under normal conditions or how an end user would react when interacting with the system through actual workflows.

To increase the long term maintainability of future versions of the application, relying on a bash test script is also not a good idea. Flutter has provided an integration test framework that allows for UI interaction and complete workflow testing. Additionally, simple ping or connectivity checks can also be performed internally by these tests.

Therefore, the bash test script is viewed as a spike prototype versus a fully implemented test solution. Although the experience of developing the test script may provide insight to future testing approaches, Flutter's integration testing will be used going forward.
Since this work was experimental and was developed while the testing approach was being evaluated, the corresponding pull request was never completed nor merged and therefore will not be part of the final deliverable, since this was treated as a spike prototype and stayed under the Spike/supabase integration shell script branch, it was not merged into main. Only finalized deliverable work is required to be in main, and this was still under evaluation, so it was intentionally not included in the final submission. [Git Branch for the Spike prototype](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-winter2026-team1/tree/test/supabase-integration-shell-script/backend/tests)



## Database Schema

After discussion with Bennett, we have decided to design the schema ourselves from scratch using the given ER diagram and the database dump file. Below is the ER diagram for the first phase of the schema design:
<img width="1542" height="1542" alt="sEARCH_Basic_ER drawio (1)" src="https://github.com/user-attachments/assets/ab8837fe-505b-4768-bbfa-51012d311bc0" />

We are provided with the following bags from the other stakeholders to help us with the schema design:
<img width="500" height="500" alt="Bags" src="https://github.com/user-attachments/assets/0a6f95e9-21f4-4612-8b25-454fe8769968" />
<img width="500" height="500" alt="Bags1" src="https://github.com/user-attachments/assets/e88ff403-c950-42a3-9c65-0b523e719496" />

Below is a WIP of the PostgreSQL schema:
```sql
CREATE TABLE site (
    id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name TEXT NOT NULL,
    borden VARCHAR(8) NOT NULL UNIQUE, -- Limit 8 from the provided dump file
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now() -- For admin editing purposes
);

CREATE TABLE area (
    area_id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name TEXT NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now() -- For admin editing purposes
);

CREATE TABLE site_area (
    site_id INTEGER NOT NULL,
    area_id INTEGER NOT NULL, -- Using area_id instead of location_id for consistent naming
    PRIMARY KEY (site_id, area_id),
    FOREIGN KEY (site_id) REFERENCES site(id) ON DELETE CASCADE,
    FOREIGN KEY (area_id) REFERENCES area(area_id) ON DELETE CASCADE
);

CREATE TABLE unit (
    unit_id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    site_id INTEGER NOT NULL,
    name TEXT NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(), -- For admin editing purposes
    FOREIGN KEY (site_id) REFERENCES site(id) ON DELETE CASCADE

    -- For later
    -- FOREIGN KEY (excav_id) REFERENCES excavation(id) ON DELETE CASCADE,
);

CREATE TABLE level (
    level_id INTEGER GENERATED ALWAYS AS IDENTITY,
    unit_id INTEGER NOT NULL,
    parent_id INTEGER, -- Top-most level in a unit should not have a parent
    name TEXT NOT NULL,
    up_limit SMALLINT DEFAULT 0,
    low_limit SMALLINT DEFAULT 0,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(), -- For admin editing purposes

    -- Composite primary key as per the ER diagram
    PRIMARY KEY (level_id, unit_id),
    FOREIGN KEY (unit_id) REFERENCES unit(unit_id) ON DELETE CASCADE,
    FOREIGN KEY (parent_id, unit_id) REFERENCES level(level_id, unit_id) ON DELETE CASCADE,

    -- Below are from the provided dump file. Can be used if needed
    level_char VARCHAR(1),
    level_int SMALLINT,
    CONSTRAINT level_check CHECK (up_limit <= low_limit)
);
```
We will be discussing further with Bennett and hope to finish designing and implementing the schema by the end of next week.

## Architecture Guidance

Wiki Documentation containing architecture guidance is housed in the [Architecture Guide Page](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-winter2026-team1/wiki/ID2-Architecture-Guide)

## Why The Authentication PR Was Large
The authentication related issues got batched together failing the requirements outlined in the course schema. The explanation to why this occured is related [here](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-winter2026-team1/wiki/Why-ID2-Authentication-Feature-PR-Was-Big-and-How-We-Can-Improve-the-Process)

## Requirements

For detailed system requirements, see the [Requirements Document](Requirements.md).

---

# CI/CD Work

CI/CD work done for ID2 was focused on github action bring up and ensuring functionality for integration and units tests in our flutter application. The original intention was to finish log aggregation and log storage setup using Grafana, loci and Vector however this was delayed to ID3 or potentially even ID4 to focus on helping setup processes in place for proper scrum development. Basic prototyping for logging and initial setup on the dev machines given to us had begun but was quickly delayed in order for the build master to focus on rebuilding and reformatting the team. This remains a significant impact on the build master's workload.

As of id2 both aggressive linting and basic flutter unit tests are functional and blocking: ![[Pasted image 20260225203028.png]]

Unit tests are covered in the 'flutter test' and flutter lint covered the static analysis and code style linting.

Integration testing was not added to the CI pipeline as it was not completed for in time for ID2. Intentions are to integrate a smoke test based off integration testing and add it to the CI pipeline ASAP during id3. Build master remains on standby once testing improvements are done.

Nightly Merge Job:
![[Pasted image 20260225203241.png]]
Nightly merges are initialized and running. This fires off at midnight and merges all changes from 'develop' to 'main'. The hope was to protect this with aggressive tests however due to the lack of tests made in id2 it will likely be scaled back and as of writing simply merges develop to main.

The build master during ID2 was focused on working with the team and helping facilitate pair/group programming. You can see the status of ID2 CI Pipeline development here: 

https://github.com/UniversityOfSaskatchewanCMPT371/term-project-winter2026-team1/issues/12

 In order to not avoid going over scope we have massively scaled back our CI pipeline plans. This includes the removal of a planned develop to main nightly merge test. This instead simply moves merges all changes in develop to main at midnight everyday. The skeleton for this merge will remain in place in case there is enough time at the end of the project to implement a larger end-to-end stress test.

CI pull requests for ID2:
https://github.com/UniversityOfSaskatchewanCMPT371/term-project-winter2026-team1/pull/94
https://github.com/UniversityOfSaskatchewanCMPT371/term-project-winter2026-team1/pull/95
https://github.com/UniversityOfSaskatchewanCMPT371/term-project-winter2026-team1/pull/96

Continuing onto ID3 CI/CD scope will remain small in order to facilitate the build master aiding in managing and teaching the team going forward. The build master will remain on standby as more code is implemented and CI workloads can be tested. Shadowing may be taken into action should this role need to be redirected and Theo moves into a leadership position on teams directly.

The main goals for ID3 will be setting up all flutter loggers to aggregate to a central location for collection and automate test reporting to aggregate all test reports to a central location. As test activity ramps up we wish to have CI/CD centralize reporting in tandem with the test matrix, this will allow it to stay up to date on reports from the test team and help facilitate bug debriefs.

#### Versioning
Add notes on how CI versioning is planned here.

--- 


# Testing

## Test Cases and Test Matrix


[Test matrix](https://github.com/user-attachments/files/25566641/Test.matrix.xlsx)



## Test Report

Unfortunately we are missing our test reports due to the fact that we did not have any up and running tests in time for us to complete them for this deliverable. We have gone through many meetings and discussions to ensure that from now on we can be more on top of things as a group, and take on more responsibility and accountability as individuals. This is a top priority of ours and it will be one of the first things to be implemented at the start of id3, we will work harder and do better to make sure we can make good on this for the next deliverable.

## Test Plan

[Test Plan Google Doc](https://docs.google.com/document/d/1HsWIPYCeK9r9Tg8hK1BjGLF4AMCa5uSxRIs9Pk946_g/edit?usp=sharing)

## Mocking

https://github.com/UniversityOfSaskatchewanCMPT371/term-project-winter2026-team1/pull/106

Mocking in this project is done using the Mockito package, which lets us replace real dependencies with fake versions during testing. Instead of calling real Supabase services or running actual repository and usecase logic, we generate mock classes (using build_runner) from abstract interfaces like AbstractAuthenticationSignInApi, AuthenticationSignInUsecase, and AuthenticationUsecases. The generated mocks contains classes such as MockAbstractAuthenticationSignInApi, which behave like the real interface but allow us to control what they return using when(...).thenAnswer(...), and to check that certain methods were called using verify(...). This helps keep each test focused on one layer at a time. For example, repository tests mock the API, and cubit tests mock the usecase. By mocking only interfaces (not real implementations), we keep the tests clean, independent, and fast, and we avoid calling external systems or unrelated parts of the application.


https://github.com/UniversityOfSaskatchewanCMPT371/term-project-winter2026-team1/pull/108

(There is some error with Jake's account that is preventing us from seeing the pull request)
In this pull requests our some unit tests for AuthenticationSignInUsecase which uses a mock of AbstractAuthenticationSignInRepository to test the general cases for a valid user logging in, an invalid user, a valid user with an invalid password, and edge cases

As well as unit tests for AuthenticationSignInRepositoryImpl using a mock of AbstractAuthenticationSignInApi to test how it handles a valid user, invalid user, a valid user with an invalid password, and an empty password. With this one being commented to allow us to use it as a teaching resource to help the others learn about Mockito. 



## Spike Prototype

Our spike prototype for this sprint was repurposed from an early attempt at an integration test.

---

# Project Organization
## Sprints
A major change made from the previous deliverable is that we have attempted to divvy up our deliverables into smaller, more manageable sprints. This had mixed results. While teams had familiarity with the concept, in execution we ran into difficulty scheduling during the break week.
While attempts were made to have the team asynchronously perform retrospectives, accountability was not held in this regard. The solution we've come to is to ensure that all sprint related meetings are done in person.

## Project Board
The Project Board utilization changed this sprint. Previously each team (Dev/Test/Leads) had separate project boards. This was abysmal for navigation and determining what was being worked on at a glance. As a result the old projects have been closed and all integrated into the 'sEARCH' project group. Now everyone's issues for a sprint are Organized in two views (Backlog and Sprint). Backlog helps with organizing refinements and seeing what issues are ready to be put in.

The board did not get as much attention paid to it. For all future (planned) meetings a team member will begin with a team member displaying the sprint board.

## Retros
We had a very successful first retro, the second had little discussion due to being done asyncronously, which will not occur again.

<img width="603" height="561" alt="Retro" src="https://github.com/user-attachments/assets/a0089f04-9610-409a-a9b0-db57f6597d21" />


## Planning Poker
In our scrum teams, after refining an issue those refining it would estimate the difficulty of completing that issue for one person. When people gave different estimates, the outliers would explain why they were thinking/why they gave the issue that number, repeat until the scrum team agreed. Though we weren't very consistent doing it after the initial refinement meeting. Next milestone we intend to require issues have an estimate before they can be taken into the sprint

- 1 trivial, it should be completable in a single work session
- 2 some complexity
- 3 some amount of digging requires
- 5 this will take a full sprint

## Risks
#### Top 10 Risks
Rank | Description | Likelihood | Impact | Score | Why | Mitigation Strategies | Contingency Plans
-- | -- | -- | -- | -- | -- | -- | --
1 | Lack of responsibility and ownership across team members | 8 | 9 | 72 | - During this break we have seen this already and it has halted growth- Reduced accountability causes issues to be delayed- Affects entire team simultaneously and silently | Mitigation Strategy:- Mandate daily standups via Discord bot- Enforce in person meetings during the week- Require 2-3 person groups that will work closely together | N/A
2 | Lack of leadership in testing leading to low coverage and test failure | 7 | 9 | 63 | - Development has succeeded testing significantly- Prior test lead absence and shadowing breakdown created confusion- Gaps between dev and test effect release quality | Mitigation Strategy:- Temporary reassignment of test lead to Theo- Active supervision of test planning and implementation | N/A
3 | Inconsistent team attendance and engagement in meetings | 8 | 7 | 56 | - Affects communication between the team and decision latency- Missed meetings increase misunderstandings and irresponsibility | Mitigation Strategy:- Mandatory in-person meetings- Recorded sessions with required review if absent | N/A
5 | Risk of not finishing the project | 5 | 10 | 50 | - May not meet requirements of stakeholders due to lack of time- Deadlines in the academic setting amplifies the risk | Mitigation Strategy:- Rescope deliverables to focus and prioritize the features that are most important first- Update stakeholders frequently regarding the project status | N/A
4 | Lack of CI development due to insufficient automated tests | 6 | 8 | 48 | - CI pipelines depend on stable automated testing- Without testing code safety may degrade- Build master’s bandwidth is limited due to teaching responsibilities | Mitigation Strategy:- Prioritize minimal but stable integration tests- Assign CI responsibilities throughout the team | N/A
6 | Burnout and team stress | 7 | 6 | 42 | - Morale is down because of stalled progress- Academic and project workload is compounding over the term | Mitigation Strategy:- Sprint scoping must be realistic- Encourage pair programming to reduce isolation | N/A
7 | Large PRs reducing review quality and increasing defects | 7 | 6 | 42 | - Large changes are harder to review effectively- Increases the likelihood of missed defects | Mitigation Strategy:- Enforce small and early PR policy- Require linked issue and checklist in each PR | Contingency Plan:- Break large PR into smaller PRs before merge- Increase number of required reviewers for specifically complex changes
8 | Code changes occurring too close to deadline (code freeze) | 6 | 7 | 42 | - Late changes may introduce instability before submission- Testing window becomes chaotic and compressed | Mitigation Strategy:- Establish stricter deadlines for code freeze- Require approval from leadership roles for post-freeze changes | Contingency Plan:- Revert risky last-minute merges- Disable features that are not critical if instability occurs
9 | External academic workload reducing project capacity | 7 | 5 | 35 | - High likelihood due to concurrent assignments and examinations- Sustained external workload impacts velocity and availability- Affects entire team simultaneously and silently | Mitigation Strategy:- Have scoped sprint goals and conservative estimations- Prioritize core functionality over low priority features- Chosen strategy because workload is predictable and can be planned around with communication | N/A
10 | Uncontrolled use of LLMs for code generation impacting academic and project integrity | 5 | 7 | 35 | - Increasing AI use in coursework- Potential impact on academic integrity and grading | Mitigation Strategy:- Establish team expectations for AI usage- Require declaration and review for AI assisted contributions- Mitigation chosen to prevent policy violations early on | Contingency Plan:- Remove questionable code contributions until clarified

#### Risk Assesment Report
[Risk Assesment Report](https://docs.google.com/document/d/1tACKxrQRu73QXKkJGLgN6BZ4M1ppYo5qatCwqj0z3TI/edit?tab=t.0#heading=h.jo8gmg8ht1n5)


## Roles

Team roles undertook two major shifts. First we broke the teams into smaller chunks of 3-4 people. (Machu) Pichu, Helix and Aerodactyl. The intention was to have these smaller teams break down issues together and meet with their respective test/dev teams regularly through the week. The issue here was that the cross team communication between testers subsided significantly.
<img width="1268" height="1636" alt="371 Team 1 2026 OLD" src="https://github.com/user-attachments/assets/c445f0ee-8f1b-4775-a666-1c70ca25a60f" />


The solution to this was to divide the dev/test teams into four teams. 2-3 devs/testers a team. The further fragmentation has a much larger requirement. All work must be done together in person. This is to attempt to ensure knowledge sharing and completeness of the overall project. The dev/test meetings will still occur, with the two after classes being in person, and the remainder being optional, but preferably in person.

![New Team Roles](https://i.imgur.com/0X891ZQ.png)

Our Test Lead took a vacation which excacerbated the testing related issues. This made it very difficult for the test team to be organized.
As such we decided it best to reassign the test lead. 

Therefore the new Dev(ID3,5)/test(ID2,4) lead will be Himanshu. During this transition the team will offer as much support as possible to ensure his team's success.

### Shadowing
Himanshu will temporarily serve as the shadow of Build Master until a suitable replacement is determined.
Determination is set for Friday.

| Main Role | Shadow |
| ----- | --------- |
| Martin(PM) | Sayem |
| Theo(BM) | Himanshu |
| Huayi (TL/DL) | Jonathan |
| Himanshu (TL/DL) | Tyler |

## Inspections

Inspections remained relatively Informal for this deliverable as well. The team has been doing well performing these. Some desk checks and pair programming sessions were likely missed due to not being documented. Pair programming reporting may need to be made a bit easier. Deskchecks were consistent, both in person and online. These prove to be incredibly good ways to gain immediate feedback. Informal review was used, and the main barrier to formal inspection the team is facing is the planning involved to ensure it happens to the listed timeline.

[Feb 12 Meeting.pdf](https://github.com/user-attachments/files/25566717/Feb.12.Meeting.pdf)

[Feb 24 Meeting (at the end of the document).pdf](https://github.com/user-attachments/files/25566727/Feb.24.Meeting.at.the.end.of.the.document.pdf)


## Activity Reporting

Over the last Milestone activity reporting improved significantly from the last deliverable. The team still experienced challenges in spreading work evenly.
To address this we are hoping that our future policy of mandating in person pair programming can help this a little bit. More care will be taken to ensure that the teams themselves won't diverge.
The Project Manager will perform checks twice a week to ensure that activity report weightings are not heavily out of order as they have been with independent check-ins planned.


[371 Team 1 Activity Log.xlsx](https://github.com/user-attachments/files/25564151/371.Team.1.Activity.Log.xlsx)
[Activity Log Google Sheet](https://docs.google.com/spreadsheets/d/1o4vFhKCiq02quuCC48cgvvDSpquEm_9buHUg7m_bFiY/edit?usp=sharing)

## AI Usage Reporting

AI Usage Reporting was improved slightly from the last deliverable. More members of the team did file reports.

In addition the team identified that Copilot was incredibly strong in its ability to create summaries of meetings from Youtube's transcripts. More on this in [Meeting and Tutorial Videos](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-winter2026-team1/wiki/Incremental-Delivery-2#-Meeting-and-Tutorial-Videos)


### Refined AI Reporting System

An effort was undertaken by Leadership to improve the experience of developer Ai Usage logging. An [AI Usage Disclosure Google Form](https://docs.google.com/forms/d/e/1FAIpQLScxTB2I5smGZ-wi4fltegv7XpGPu6emACaI1wIIoLDDH1vcLg/viewform?usp=dialog) was created, but was not utilized due to some limitations. After some testing it proved simpler for developers to manually add their AI usage report to the [Team AI Usage Google Doc](https://docs.google.com/document/d/1zttVvM6asgWBzY2PDsKTHN_NKPznu9RMf4d92scJ6O0/edit?usp=sharing) that was created. This is disadvantageous for future work, because it lacks the tracking that the integrated Google Forms/Google Sheets system had. More work could be valuable to the team, but more discussion and thinking needs to go into what solution would work the best for us.

Current Possibilities include:
* Using Google Scripts to extract and analyse fields provided by the Google Doc
* Creating a plugin for Copilot that could automatically report chat logs to an API
    - This one is likely infeasible, but may work okay for our use case
* Finding an LLM Observability tool
    - Usage may be difficult for developers and cursory looks don't show any CoPilot support

Since sharing Google Apps Script projects is non trivial I have pasted the current version of the integration script in the dropdown below:
<details>
  <summary> The Code.gs file that integrates the AI Usage form into a document</summary>

```javascript
/**
 * Google Form → Sheet → Master Doc appender
 * Each submission becomes a new page/section in one Google Doc.
 *
 * Setup:
 * 1) Set MASTER_DOC_ID below.
 * 2) Install an "On form submit" trigger for onFormSubmit.
 */

const MASTER_DOC_ID = '1zttVvM6asgWBzY2PDsKTHN_NKPznu9RMf4d92scJ6O0';  
// <-- REQUIRED
const ADD_TOC_IF_MISSING = false;            // Auto-insert Table of Contents at top once

// These are the EXACT form question titles used to fetch values:
const FIELD_TITLES = {
  timestamp: 'Timestamp', // auto-added by Form/Sheet
  nsid: 'NSID',
  date: 'Date',
  tool: 'AI Tool',
  prompt: 'Prompt',
  response: 'Response',
  incorped: 'Was the response Incorporated into the system?',
  helpful: 'How helpful was it?',
  notes: 'Additional Notes?' // optional
};

function onFormSubmit(e) {
  // Use a lock to avoid race conditions with simultaneous submissions
  const lock = LockService.getDocumentLock();
  lock.waitLock(30000); // up to 30 seconds

  try {
    const nv = e && e.namedValues ? e.namedValues : {};
    const get = (key) => (nv[key] && nv[key][0]) ? String(nv[key][0]).trim() : '';

    const timestamp = get(FIELD_TITLES.timestamp) || new Date().toLocaleString();
    const nsid = get(FIELD_TITLES.nsid) || 'Unknown';
    const tool = get(FIELD_TITLES.tool) || '';
    const prompt = get(FIELD_TITLES.prompt) || '';
    const response = get(FIELD_TITLES.response) || '';
    const incorped = get(FIELD_TITLES.incorped) || '';
    const helpful = get(FIELD_TITLES.helpful) || '';
    const notes = get(FIELD_TITLES.notes) || '';

    const doc = DocumentApp.openById(MASTER_DOC_ID);
    const body = doc.getBody();
    var memberName = '';
    switch(nsid){
      case 'mat534':
      memberName = 'Martin Thingvold';
      break;
      case 'tsc221':
      memberName = 'Tyler Chow';
      break;
      case 'xtg264':
      memberName = 'Mandeep Bawa';
      break;
      case 'jtm813':
      memberName = 'Jonathan Mutakura';
      break;
      case 'jxa417':
      memberName = 'Matt Berry';
      break;
      case 'brw789':
      memberName = 'Jacob Evertman';
      case 'qzl241':
      memberName = 'Talha Hassan';
      break;
      case 'ytq183':
      memberName = 'Yousif Warda';
      break;
      case 'trb702':
      memberName = 'Theo Buckley';
      break;
      case 'eav357':
      memberName = 'Sayem Khondaker';
      break;
      case 'oer185':
      memberName = 'Himanshu Goyal';
      break;
      case 'huh742':
      memberName = 'Huayi Huang';
      break;
      default:
      memberName = 'Name not found';
      break;
    }
    var stars = '';
    switch(helpful){
      case 1:
      stars = '⭐';
      break;
      case 2:
      stars = '⭐⭐';
      break;
      case 3:
      stars = '⭐⭐⭐';
      break;
      default:
      stars = 'incorrect value provided.';
      break;
    }
    // Optionally add a TOC at the top once
    if (ADD_TOC_IF_MISSING) ensureToc_(doc, body);

    // If the doc already has content, add a page break before appending new entry
    if (body.getNumChildren() > 0) body.appendPageBreak();

    // Heading for this entry
    const headingText = `LOG: ${ timestamp} — ${memberName}`;
    const h = body.appendParagraph(headingText);
    h.setHeading(DocumentApp.ParagraphHeading.HEADING1);

    // Create a bookmark on the heading so we can share a direct link
    const bookmark = createBookmarkForParagraph_(doc, h);

    // Subheading with meta
    const meta = body.appendParagraph(`Submitted: ${timestamp}  |  Tool: ${tool}`);

    // Body sections
    appendLabeledSectionBox_(body, 'Prompt: ', prompt, '#E6F5CB');
    appendLabeledSectionBox_(body, 'Response: ', response,'#B1DCFC');
    appendLabeledSection_(body, 'Incorporated into System?', incorped);
    appendLabeledSection_(body, 'Out of three stars how helpful was this? ', stars);
    appendLabeledSection_(body, 'Additional Notes: ', notes);

    doc.saveAndClose();



  } catch (err) {
    console.error('onFormSubmit error:', err);
    
  } finally {
    lock.releaseLock();
  }
}

function appendLabeledSection_(body, label, content) {
  const p = body.appendParagraph(label);
  body.appendParagraph(content || '(no response)').setSpacingAfter(12);
}


// Helper: create a bookmark at the start of a paragraph
function createBookmarkForParagraph_(doc, paragraph) {
  // Ensure the paragraph has at least one text node
  if (paragraph.getNumChildren() === 0) {
    paragraph.appendText(''); // create an empty text node
  }
  const firstChild = paragraph.getChild(0);
  const textEl = firstChild.asText ? firstChild.asText() : null;
  if (!textEl) {
    // Fallback: ensure there is text to anchor to
    const fallbackText = paragraph.appendText('');
    return doc.addBookmark(doc.newPosition(fallbackText, 0));
  }
  const pos = doc.newPosition(textEl, 0);
  return doc.addBookmark(pos);
}


/**
 * Appends a labeled section where the response text sits inside
 * a 1x1 table cell with a light blue background.
 *
 * @param {Body} body - Document body
 * @param {string} label - Section label (e.g., "AI Output Summary")
 * @param {string} content - Response text to display in the box
 * @param {string=} hexColor - Optional hex color (default light blue)
 */
function appendLabeledSectionBox_(body, label, content, hexColor) {

  // Label as a subheading
  const p = body.appendParagraph(label);
  p.setHeading(DocumentApp.ParagraphHeading.HEADING4);

  // Create a 1x1 table to hold the content
  const table = body.appendTable([['']]);

  // Get the only cell
  const cell = table.getCell(0, 0);

  // Set background color for the “box”
  cell.setBackgroundColor(hexColor);

  // Optional: make the text normal paragraph style inside the cell
  // Clear the default empty paragraph in the cell
  while (cell.getNumChildren() > 0) {
    cell.removeChild(cell.getChild(0));
  }
  const contentPara = cell.appendParagraph(content && content.trim() ? content : '(no response)');
  contentPara.setHeading(DocumentApp.ParagraphHeading.NORMAL);

  // Optional spacing after the box
  body.appendParagraph('').setSpacingAfter(12);
}


function sanitize_(s) {
  return String(s || '').replace(/[<>&]/g, (m) => ({'<':'&lt;','>':'&gt;','&':'&amp;'}[m]));
}
```

</details>

## Stakeholder Meeting Notes

[Stakeholder Meeting Notes](https://docs.google.com/document/d/1YOduGfGzgr2AP9yBv8e2u6h7zZ8aznwRddiXmQeG1pg/edit?tab=t.yu9jvbkcqghh)

For this deliverable's meeting the team chose to limit it to the stakeholder with the strongest grasp of the schema (Bennett). The project at the time was in a state where further discussion of schema issues with the section of the team that has expertise in archaeology would result in the scope seeming oberwhelming.
This opportunity was very helpful for the team in getting feedback on a number of open questions. The major questions were regarding the database schema.
The team was given very helpful specific instruction on how to develop around an in-progress schema, which we discuss in [Database Schema](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-winter2026-team1/wiki/Incremental-Delivery-2#database-schema)

We also solicited feedback on our initial UI designs, including sections that are currently scoped as 'nice to haves'.


## Meeting and Tutorial Videos and Notes

[ID2 371 Meeting Notes.odt](https://github.com/user-attachments/files/25564080/ID2.371.Meeting.Notes.odt)

As part of the Course requirements is identifying sections of the system that can be updated we've tried out using our meeting recording transcriptions to get a simple meeting summary. This has been somewhat flawed, and more iteration is needed. Below are two meeting recordings and a tutorial recording. The summarized notes have been differently created to be used as an indication of how well copilot's transcription recording compares to human input.

With proper prompting Copilot could prove very capable at producing a useful summary for both the team, graders and future project contributors. 

[Team 1 Meeting: Schema and ID2 Retro 02/16/2026](https://www.youtube.com/watch?v=2TU90YPXOlI)

**AI Generated Meeting Summary. Output reviewed and edited by Martin**

The team discussed the challenges of designing a flexible and future‑proof database schema for archaeological data, emphasizing that the user interface should adapt dynamically to backend output rather than enforce rigid structures. They noted the complexity of the provided ER diagrams and schema resources, especially around excavation, assemblage, elements, and artifact data. Several dataset components—like botanical, burn, butchering, and fracture details—were confirmed as unnecessary for initial deliverables, reducing immediate scope. The group acknowledged that core entities specifically artifact samples and their properties still require significant clarification from stakeholder input. They also emphasized the need to define which information must be entered manually versus derived automatically.

The discussion then shifted to project logistics: virtual machines for development, task distribution, frontend work on a table view, and how schema progress affects UI development. They agreed to create a temporary minimal schema for ID2, focusing only on well-understood components, with refinement and expansion later. The team also coordinated upcoming meetings, expectations for the sprint, division of responsibilities, and the need for early code completion so testers can work before the freeze. Additional technical notes included using Supabase authentication (with built‑in hashing and salting), avoiding unnecessary password‑reset work for now, and ensuring teams collaborate across frontend and backend when refining issues.



[Spike Prototype: Understanding refinement - Learning Session | 02/08/2026](https://www.youtube.com/watch?v=I0dkcvxvexk)

**AI Generated Meeting Summary. Output reviewed, but not edited by Martin**

The meeting focused on explaining the refinement process and preparing teams for upcoming development sprints. Refinement was described as breaking down user stories or features into clear, manageable tasks so nobody feels lost about where to begin. The goal is to create issues small enough to understand, estimate, implement, and test. The group also discussed Agile Poker for estimating task complexity using point values, emphasizing the importance of overestimating rather than underestimating work and aiming for consistent weekly workloads. Backlog pruning was also introduced as a way to keep uncompleted or duplicate tasks organized and up to date.

The second half of the meeting involved knowledge sharing from spike prototypes, with demonstrations of integrating Flutter, Supabase, and PowerSync, as well as setting up integration tests with ChromeDriver. Teams discussed how to structure the GitHub repo moving forward, agreeing to merge previous prototype work into a clean architecture layout while maintaining small pull requests and strong documentation. Several responsibilities were clarified for backend setup, CI/CD, testing, and style guidelines. The meeting ended with planning for refinement sessions and confirmations on team roles and next steps.


[Pull Request Tutorial | 02/07/2026](https://youtu.be/NWb60D2d9kg)

**Human Generated Summary**
A demo exploring the different features around project management in GitHub. Specifically the demo explains how to format code reviews, how to reference issues and pull requests inside github and the changes made to the project board. In addition the review discusses some of the course expectations around pull requests and commits.

**Copilot's Summary**
The speaker walks the team through how to properly handle pull requests in their project, emphasizing expectations for reviews, comments, and commit quality. They show how to navigate GitHub’s pull request interface, link pull requests to issues, and use keywords like closes or resolves to automatically close issues upon merging. They highlight the importance of meaningful commit messages and properly documenting AI usage by referencing commit hashes in the LLM usage form. The speaker also demonstrates how to leave comments, make suggestions, and apply batch changes during code review, stressing the need for thoughtful reviewer feedback—something that was lacking in the previous evaluation.

They then discuss the updated project board, noting that team members should refine issues, break down larger feature requests into smaller tasks, and link everything appropriately for tracking. The pull request review process includes using the "Files changed" tab, leaving suggestions, and approving or requesting changes when ready. Throughout, the speaker reinforces that even small changes should follow good commit practices since they affect grading and code quality. The session ends with an invitation for questions after the walkthrough.


**Tutorial on Login Feature Architecture**

[explanation of the login feature and clean architecture | 02/22/26](https://www.youtube.com/watch?v=el7OIqW0y9E)


![alt text](image-3.png)
- red is path from front end to supabase
- green is the return back to the front end
- blue means that it might create an instance of it and return it
- some of the other files are parent classes or contracts

## ID2 Presentation Slides



