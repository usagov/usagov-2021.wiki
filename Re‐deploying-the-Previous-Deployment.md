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
1. Used most often for deployment, so will be familiar to a larger group of devs.

### CircleCI Cons

1. Forces are rebuild of the images, instead of using the images we already have stored in the image repository, from the previous build 1. This has 2 potential issues:
1. it invalidates the build number which is used to deploy the previous images, from the command line and
1. it introduces the possibility of errors during the CircleCI build process (such as outages), rare though they are.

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
1. The reader has cloned usagov-2021 repository and checked out the prod branch
1. Cloud.gov is accessible and our Production, Shared Egress and Tools spaces are intact

#### Command Line Pros

1. Fewer steps than CircleCI

#### Command Line Cons

1. Logs are not saved

#### Command Line Steps

1. Start in the usagov-2021 git workspace, with the prod branch checked out
1. Run `git fetch --all --tags` and `git pull`
1. Run `bin/deploy/git-annotation-parser.sh prod`

The last command should provide 3 command line sequences, one for each app (cms,waf,www).  The output will be similar to:

```
To deploy the waf, please execute the following command:

   ROUTE_SERVICE_APP_NAME=waf \
       ROUTE_SERVICE_NAME=waf-route-prod-usagov \
       PROTECTED_APP_NAMES=cms \
          bin/cloudgov/deploy-waf 12831 @sha256:ba6031bb3392a5e4ecfa9e16283482de2f553ad6a6e4e8db0fc485410fee074e

To deploy the cms, please execute the following command:
   bin/cloudgov/deploy-cms 12831 @sha256:de1f27dc11ac54966261ec71ec34f6d63ab27b9252c2bca2eef407187d2c2104

To deploy the static site, please execute the following command:
   bin/cloudgov/deploy-www 12831 @sha256:a36bef0cd9f11487030ee10da4c1bd1542450c2bd7579fbf034fe486837b0d52
```
