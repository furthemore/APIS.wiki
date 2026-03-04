# Installation
APIS has some dependencies that will need to be installed on the server.

## Docker compose (recommended)

Our repo's [docker compose](https://github.com/furthemore/APIS/blob/production/docker-compose.yaml) has everything you need to run a fresh instance of APIS.

### Prerequisites:
* Install [Docker](https://docs.docker.com/engine/install/) with the [compose plugin](https://docs.docker.com/compose/install/) (or another container runtime like [Podman](https://podman.io/).
* git, or a [direct download](https://github.com/furthemore/APIS/archive/refs/heads/production.zip) of this repo.

1. Clone this repo: `git clone https://github.com/furthemore/APIS.git && cd APIS`
2. Copy and populate the environment file: `cp example.env .env`
  1. Carefully inspect `.env` and populate fields as necessary.
  2. For production:
     1. `DJANGO_SECRET_KEY=` should be set to a random string, you can generate one with `openssl rand -base64 32`.
     1. `DJANGO_DEBUG=0` - **_Do not use debug in production!!_**
2. Start the app: `docker compose up -d`
3. Watch the logs: `docker compose logs -f`
4. The app should be available at `http://localhost:8080`

## Manual install

N.B. None of our developers use Windows, so APIS probably will not run bare-metal on Windows without significant headache.  If you must use windows, you'll need to either use the Docker container or WSL, but YMMV.

## Merchant Account
The current implementation is Square.  We are looking to add support for other merchant gateways, but don't have a generic enough framework to support others at the moment.  PRs are welcome.

For testing or development, you can create a developer account and use the [a sandbox token](https://developer.squareup.com/docs/devtools/developer-dashboard).  Populate the appropriate values as environment variables.

### Square webhook configuration
TODO


