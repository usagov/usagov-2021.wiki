# Emergency Plans
* [Backup and Restoration Instructions](https://github.com/usagov/usagov-2021/blob/dev/bin/snapshot-backups/README-DR.md) (rdME)

# Security Plans
* [SSIP](https://docs.google.com/document/d/12Z3fUsiIqYXogbxzcXfy8UokJkP-g6Pyj8-ocwrl_Pk/edit) (gdoc)


# Project Background
* [USAgov Handbook](https://docs.google.com/document/d/1bcHnwf_r--DQh3ANrmyjC1KjDB5WaaWPXwrccY3aEwg/edit#heading=h.z6ne0og04bp5) (gdocs)

# Onboarding and Set Up
* [Engineer Onboarding](https://docs.google.com/document/d/1S8xBlNtf0CgBQnFmaLsXzJYOnos3tBXH1aV5YsdpwaI/edit#heading=h.esq1fuhtax6y) (gdoc)
* [Setup Local Env](https://github.com/usagov/usagov-2021/blob/dev/README.md) (rdME)
* [Setup Benefit.gov Page](https://github.com/usagov/usagov-2021/blob/dev/docs/BenefitsSearch.md) (rdME)


# Project Workflow
```mermaid
graph TD

Ticket>Create Ticket]:::Reporter -->|Ready| Branch[Create branch]:::Assignee
Branch --> Dev[Make Changes]:::Assignee
Dev --> PR[Pull Request]:::Assignee
PR --> Test2([Test Locally]):::Approver
Test2 -->|No issues| Merge[Merge branch into DEV]:::Approver
Test2 -->|Needs work| Dev
Merge -->|DEV Deploy| ReviewDev([Review on DEV]):::Reporter
ReviewDev -->|Works| JIRAReadyStage>Ready for Stage]:::Reporter
ReviewDev -->|Needs work| Branch
JIRAReadyStage -->|STAGE Deploy| SanityTest([Integration Testing]):::Tester
SanityTest -->|No issues| JIRAReadyProd>Ready for Prod]:::Tester
SanityTest -->|Issues found| Branch
JIRAReadyProd -->|PROD Deploy| ReviewProd([Review on PROD]):::Reporter
ReviewProd -->|No issues| Done>Done]:::Reporter
ReviewProd -->|Needs work| Branch

classDef Assignee fill:#acf;
classDef Approver fill:#f96;
classDef Reporter fill:#fbf;
classDef Deployer fill:#bfb;
classDef Tester fill:#ffb;
```