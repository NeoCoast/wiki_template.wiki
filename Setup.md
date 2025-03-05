# Setup

## Requirements
Before downloading the repo you'll need:
- Ruby 3.4.2
- [Sidekiq](https://github.com/sidekiq/sidekiq)
- [Link to another repo or webpage](https://github.com/NeoCoast/)

## Deployment
Deploys are done automatically through [GitHub actions](https://github.com/features/actions). When a branch is merged to `dev`, the staging environment will be deployed, meanwhile when a branch is merged to `main` the production environment will be deployed.

