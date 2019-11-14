## Overview

To facilitate the review of changes to the components in the design system, a deployment system will be set up to create temporary instances of storybook applications for the React and Twig components.

These instances are created through a Docker images that are deployed on the AWS ECS service, providing a low cost solution that also makes to easy to stand up and tear down the instances.

## Status

The `Dockerfile` and the scripts that stand up the instances exist in the `dev_env_manager directory`. The scripts execute the following steps:

1) Create an image from the `Dockerfile` for the specified branch and component set (twig or react)
2) Tag the created image with the ECR repository and upload it to that repo
3) Create a new task with two containers for these instances and define a new service in the cluster, adding the task.
4) Start the service and retrieve the public IP address associated with the instance

These scripts need to be combined so that they can be executed with an `npm run` command and therefore integrated with the travisCI build process.

## To Do

- Add to the travisCI build process
- Create a script that can stop the service and associate tasks for a branch that has been merged
- Add a load balancer or other solution that can provide standard and expectable DNS names for the temporary instances