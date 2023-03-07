When we talk about deployment in this article, there's really two major steps we're talking about:

1. Testing, building, and releasing our repository via CI/CD
2. Running the API in a production environment

> ℹ️ This article will discuss automatic deployments to remote servers, which primarily applies to RPI TV's infrastructure. If you're a third party and wish to take advantage of this, you may be able to do so by forking this repository or setting up triggers on your own CI/CD system.

# Summary

- When you submit a pull request to the `master` branch:
  - the test suite will be run.
- When a commit is pushed to the `master` branch:
  - the Docker container will be built.
  - the Docker container will be pulled and deployed to the staging environment.
- When a commit is pushed to the `release` branch:
  - the test suite will be run.
  - the Docker container will be built.
  - the docker container will be pulled and deployed to the production environment.

These workflows are defined within the [`/.github/workflows`](https://github.com/rpitv/glimpse-api/tree/master/.github/workflows) directory.

> ❗ This is not all implemented yet. See issue [#73](https://github.com/rpitv/glimpse-api/issues/73)

# Building Locally

The project can be built locally via the `npm run build` command. This will build the Nest project and put the entry point at `/dist/src/main.js`. After building, you can run the project with `npm run start:prod` (or simply `node dist/src/main`).