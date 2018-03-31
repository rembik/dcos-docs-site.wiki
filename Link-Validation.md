To run [Html Proofer](https://github.com/gjtorikian/html-proofer) on the container and
output any broken links from the built html:

1. Run `make docker-site-build` (Can skip if already built)

2. Run `make docker-site-run`

3. Run `make docker-site-check-links`

Also run by the [*-test Jenkins builds](https://github.com/mesosphere/dcos-docs-site/wiki/Deployment#continuous-integration).