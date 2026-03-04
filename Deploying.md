# Github actions

Deploying the Furthemore instance of APIS is handled via a [this Github Actions pipeline]( https://github.com/furthemore/APIS/actions/workflows/docker.yml).  Other events with code forks may find it useful to configure their deployment on a VPS or remote VM in a similar manner.

The action takes the following steps:
* Builds a docker container and tags that image according to the environment (production, staging)
* SSH into the server to pull and recreate the backend containers.