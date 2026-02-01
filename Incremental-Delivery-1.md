[text](url)# Broken Down Syllabus:
Broken down ID1 requirements as reported by Sayem: https://docs.google.com/document/d/1wSB3NsxT6_WrAgOC7b5O72Rhrkk7fqk-D_0S6tQa-gg/edit?usp=sharing


# Software Architecture
## Reasoning
## Diagrams

# Spike Prototypes

## 1. Spike prototype CI Pipeline and dockerized system:

The goal of this CI Pipeline was to test our initial docker setup in a github actions pipeline and assess the risk of using our containerized networking in CI Pipeline and test cases. The spike prototype assessed multiple technologies including, github actions, self hosted github runners, dockerized networks and flutter testing pipeline in github.

All the work done on this prototype was done in tandem in the branch “alt-folder-structure’’. It assessed and fixed our networking problems as well as did a rough test of CI pipelining. You can find our super basic yml files in the /.github/ directory. We did not add this directly to our CI as we are still waiting for github runners from the University. In the meantime we ran Theo’s self hosted github runner on a private network at home as a sanity check to ensure the tech stacked work. You can see this in the ‘x’ marked next the repo with all our failed attempts. They weren’t direct failures and were used to test our build pipeline.

The big thing we learned was that there is a major skill/learning curve associated with self hosting a complex system. Supabase, powersync and the flutter application all need to work in tandem on each developer's local system in order to function. Furthermore, the majority of the group does not have experience debugging complicated networking issues such as port conflictions or race conditions on build start ups. This alt-folder-structure addressed this struggle by facilitating the build system with only a few command using docker compose and automated key handling for the database API interactions. Due to the difficulty involved in this and general spike prototype exploring this, CI pipeline was minimal. The major change done is ‘develop’ mandates a pull request and must be code reviewed by 2 people in order to merge.

This investigation allowed us to gain confidence on our initial CI pipeline ideas as well as get up to speed on github actions and familiarize us with the tech stack interacting as a whole system. As a spike prototype goes, this will be used as inspiration for our main id2 feature but will inevitably be deleted.

You can view this spike prototype here: https://github.com/UniversityOfSaskatchewanCMPT371/term-project-winter2026-team1/tree/alt-folder-structure



Each spike must:
  * Address a specific technical risk or unknown
  * Be tightly scoped
  * Use one or two technologies
  * Explanation of findings from each spike
  * What was tested
  * What was learned
  * What decision it informed
  * Connection between spikes and planned system
  * How spike results influenced architecture or plans

## Prototype 2

## Prototype 3 pgTAP
We planned to use pgTAP to make unit tests for our database, the prototype was to use basic pgTAP commands for learning purposes.

What was learned:
- that pgTAP provides many functions to do assertions and commands that can be used to count the number of assertions that passed and failed

how to assert that 
- a table exists
- a table has a specified column
- that 2 things are equal (in this case, how to check if the contents of a row in the database was what was expected)




# Source Code Repository
https://github.com/UniversityOfSaskatchewanCMPT371/term-project-winter2026-team1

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
## Description

## Evidence

# Requirements document

# Test Cases and Test Matrix

# Test Report

# Risks
## Risk List

## Risk Report

# Mini-Milestone plan

# Effort/Size Estimation

# GUI/Paper Prototypes

# Role Documentation

# Review and Inspection Notes

# Stakeholder Meeting Notes

# Activity Reporting

# Presentation Slides
