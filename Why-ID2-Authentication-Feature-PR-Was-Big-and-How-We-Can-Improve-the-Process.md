# Why ID2 Authentication Feature PR Was Big and How We Can Improve the Process

This document explains why the PR #101 was big and discusses about how we can implement changes in the process to make future feature PRs easier to manage.

# Reason

1. One single feature is one coherent testable object. The way the architecture is setup requires every file in a feature to be linked up and initialize together. Hence, having a complete feature for PR can allow reviewers and testers to boot up the application and see how it works. This also unblocks all testing methods.


2. The initial branch setup and PRs for develop branch and dockers took too much time which caused the authentication feature development only had short amount time to complete. Breaking this PR into several small PRs would require sufficient time to go through the process, but we didn't have enough time for this ID. However, the project is fully set up now and we can address this process concern.


# How We Can Improve It?

As the team moves into a more pair programming-oriented and slow pace, we can have several smaller PRs rather than a big one.

General Guideline:

### First PR

The assigned team divides the feature into different use cases together in pair programming. The use case division result can then be the first PR with class and method stubs.

### Second PR
The team should then design the interfaces for repository and API together, and define the preconditions and postconditions together. This can then be the second PR. 

The testers can start writing unit tests on the interfaces.

### More PRs

The UI + Bloc development PR

Domain Layer + Data Layer PR

Data Migration PR


## Note

This may change depending on special cases. It is up to the team to approve of going against the process for special cases.

## SideNote

The team was still able to get some decent review in for the PR despite the size