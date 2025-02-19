## Still WIP (msv)

## Edit .circleci/config/yml in your editor

### Find the build-and-deploy workflow, and add your branch name to the following sections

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

## Deployment of your branch to dev should now be available in the workflow