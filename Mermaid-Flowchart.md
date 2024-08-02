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