## Still WIP (msv)

### In your local git workspace for the usagov-2021 repository, edit .circleci/config/yml in your editor

```
❯ pwd
/srv/usagov-2021

❯ ls -l .circleci
total 40
-rw-r--r-- 1 ubuntu ubuntu   567 Mar 28  2024 config.pr-check.yml
-rw-r--r-- 1 ubuntu ubuntu 36840 Feb 19 11:37 config.yml
```

### Find the build-and-deploy workflow in `config.yml`, and add your branch name to the following jobs

In the following example we'd like to deploy **USAGOV-2222-my-feature-branch** to the dev CF space

```
  build-and-deploy:
    jobs:
      - approve-build-and-push-container:
          type: approval
          filters:
            branches:
              only:
                - dr
                - dev
                - stage
                - prod
                - USAGOV-2222-my-feature-branch
      - build-and-push-container:
          requires:
            - approve-build-and-push-container
          filters:
            branches:
              only:
                - dr
                - dev
                - stage
                - prod
                - USAGOV-2222-my-feature-branch
      - approve-dev-deployment:
          type: approval
          requires:
            - build-and-push-container
          filters:
            branches:
              only:
              - dev
              - USAGOV-2222-my-feature-branch
      ...
      ...
      - deploy-to-cloudgov-dev:
          requires:
            - approve-dev-deployment
          filters:
            branches:
              only:
              - dev
              - USAGOV-2222-my-feature-branch
       ...
       ...
```

## Commit and push this change to github

## The CircleCI workflow for Deployment of your branch to dev should now be available

## *Remember to remove the feature branch lines when your testing is complete - those should not be merged to dev.*
