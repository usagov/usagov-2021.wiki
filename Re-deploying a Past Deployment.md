
# Re-deploying a Past Deployment

## Why would we want to do this?

1. Rollback a deployment, if an unacceptable error is discovered during Production deployment
1. Restoration of the latest Production environment as part of Disaster Recovery

## How to do this

There are several ways to re-deploy the previous deployment.

1. We can use CircleCI
1. We can use command line scripts

### CircleCI

Deployment with CircleCI is the standard method of deployment

#### CircleCI Personnel Prerequisites

1. Assumes reader is proficient at navigating CircleCI projects and workflows

### CircleCI Pros

1. Saves logs
1. Used most often for deployment

### CircleCI Cons

#### CircleCI Technical Prerequisites

1. Our container image repository is intact, and accessible
1. Our GitHub repository is intact, and accessible
1. Cloud.gov is accessible and our Production, Shared Egress and Tools spaces are intact
1. Jira is accessible and our tickets are intact (not required, but highly recommended)
1. CircleCI is accessible, with our environment intact

#### CircleCI Steps

1. Log in to CircleCI, and access the USA.gov Organization page
1. Select the usagov-2021 Project
1. Select the prod branch
1. Find the most recent, sucessfully completed, build-and-deploy workflow
1. Make a note of the build number at the left side of the above workflow
1. Find the most recent ticket for Production Deployment
1. Find the Post-deployment motd comment, and make sure the build id matches the one in CircleCI
1. Restart the CircleCI workflow, and proceed with the standard Production deployment process (there should be a runsheet linked in the above Jira ticket)

### Command Line

Using the command line is slightly more complex

#### Command Line Personnel Prerequisites

1. Assumes reader is proficient at the Linux/Unix command line

#### Command Line Technical Prerequisites

1. Our container image repository is intact, and accessible
1. Our GitHub repository is intact, and accessible
1. Cloud.gov is accessible and our Production, Shared Egress and Tools spaces are intact

#### Command Line Pros

1. Fewer steps than CircleCI

#### Command Line Cons

1. Logs are not saved

#### Command Line Steps

1. 
