# Preamble

In preparing this Document great care was taken to ensure that the experience of the Graders was prioritized.
Unfortunately the GitHub Wiki and markdown generally is not the most suited for creating a large outline as we have done.

Wiki styling is not as strong as the team would like. 
If you are viewing the document on the [CMPT371 sEARCH Team Wiki](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-winter2026-team1/wiki/Incremental-Delivery-2) The sidebar has been ordered in a tree as so:

- Topic
    - Subtopic (If Applicable)
        - Subtopic Section (If applicable)

Each of these topics is classified by their heading size.

**When viewed as a PDF the sidebar sectioning is not included**

# Software Architecture and Development work

## UI High Fidelity Prototype

## Spike Prototype

## Database Schema

# CI/CD Work

CI/CD work done for ID2 was focused on github action bringup and ensuring functionality for integration and units tests in a flutter applications. The original intention was to finish log aggregation and log storage setup using grafana, loki and vector however this was delayed to ID2 to focus on helping setup processes in place for proper scrum development. Basic prototyping was setup and functional for this log aggregation, however this was not pushed to main to keep the project simple until all developers and testers are brought up to speed on the entirety of the project.

The buildmaster during ID2 was focused on working with the team and helping facilitate pair/group programming. You can see the status of ID2 here: 

https://github.com/UniversityOfSaskatchewanCMPT371/term-project-winter2026-team1/issues/12

 In order to not avoid going over scope we have massively scaled back our CI pipeline plans. This includes the removal of a planned develop to main nightly merge. This instead simply moves merges all changes in develop to main at midnight everyday. The skeleton for this merge will remain in place in case there is enough time at the end of the term to implement a larger end-to-end stress test.

# Testing

## Smoke Test

## Test Cases and Test Matrix

[Matrix Google Sheet](https://docs.google.com/spreadsheets/d/1y12ZRJDmjRK-49orWvJAHjTo6w618gmC6XA3q7lU7lc/edit?usp=sharing)


## Test Report

## Test Plan

[Test Plan Google Doc](https://docs.google.com/document/d/1HsWIPYCeK9r9Tg8hK1BjGLF4AMCa5uSxRIs9Pk946_g/edit?usp=sharing)


## Spike Prototype (If Applicable)

Our spike prototype for this sprint was repurposed from an early attempt at an integration test.

# Project Organization
## Sprints
A major change made from the previous deliverable is that we have attempted to divvy up our deliverables into smaller, more manageable sprints. This had mixed results. While teams had familiarity with the concept, in execution we ran into difficulty scheduling during the break week.

### Project Board
The Project Board utilization changed this sprint. Previously each team (Dev/Test/Leads) had separate project boards. This was abysmal for navigation and determining what was being worked on at a glance. As a result the old projects have been closed and all integrated into the 'sEARCH' project group. Now everyone's issues are highlighted under one area. 

## Risks

## Roles

## Inspections

## Activity Reporting

## AI Usage Reporting

## Stakeholder Meeting Notes

[Stakeholder Meeting Notes](https://docs.google.com/document/d/1YOduGfGzgr2AP9yBv8e2u6h7zZ8aznwRddiXmQeG1pg/edit?tab=t.yu9jvbkcqghh)

For this deliverable's meeting the team chose to limit it to the stakeholder with the strongest grasp of the schema (Bennett). The project at the time was in a state where further discussion of schema issues with the section of the team that has expertise in archaeology would result in the scope seeming oberwhelming.
This opportunity was very helpful for the team in getting feedback on a number of open questions. The major questions were regarding the database schema. 


## Meeting and Tutorial Videos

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



## ID2 Presentation Slides



