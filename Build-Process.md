# Build Process

[Docker Compose](https://docs.docker.com/compose/) and a [Multi-stage Dockerfile](https://docs.docker.com/engine/userguide/eng-image/multistage-build/) are
used to build the project.

## Description

### Building

1. `docker-compose build` is called and runs on `pdf` service in the production config.

2. Stage 1 `Dockerfile.pdf` builds the Metalsmith PDF version of the site

3. Stage 2 `Dockerfile.pdf` builds PDFs using Wkhtmltopdf on built html files

4. Stage 3 `Dockerfile.pdf` builds complete section PDFs by concatenating a folder tree populated with single PDFs

5. `docker-compose build` is called and runs on `docs` service in the production config.

6. Stage 1 `Dockerfile.docs` builds the Metalsmith production site.

7. Stage 2 `Dockerfile.docs` copies built files from previous stages into the final NGINX based image.

### Running

We end up with two images containing static html and pdfs.

Two volumes are used in the `docker-compose` file `build` and `build-pdf`. 

The `mesosphere/dcos-docs-pdf` image is run using `docker-compose up`, copies the pdf files to volume `build-pdf` and then shuts down.

Then the final image `mesosphere/dcos-docs-site` runs, copies files to volume `build`, and maps both volumes `build` and `build-pdf` to the folder NGINX serves.

## Building

1. Run `make docker-site-build`

    Environment Variables

    - `GIT_BRANCH` (String) Specifies a branch to point contribute link to on docs.

    - `ALGOLIA_UPDATE` (Boolean) Updates algolia index.

    - `ALGOLIA_CLEAR_INDEX` (Boolean) Clears algolia index before update.

    - `ALGOLIA_PROJECT_ID` (String) Algolia project id.

    - `ALGOLIA_PUBLIC_KEY` (String) Algolia API public key.

    - `ALGOLIA_PRIVATE_KEY` (String) Algolia API private key.

    - `ALGOLIA_INDEX` (String) Algolia index that is updated or cleared.

2. Run `make docker-pdf-build`

   Environment Variables

   - `GIT_BRANCH` (String) Specifies a branch to point contribute link to on docs.

3. Run `make docker-site-run`

4. Run `make docker-pdf-run`