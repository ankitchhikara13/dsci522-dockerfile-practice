# DSCI 522 Dockerfile Practice

This repository contains my DSCI 522 Individual Assignment 2 project. It uses `uv` to manage a small Python environment
with exact dependency versions recorded in `pyproject.toml` and `uv.lock`.
Python 3.14 is pinned in `.python-version`, and the dependencies are
`cowsay==6.1` and `numpy==2.5.5`.

The Dockerfile installs the locked environment. GitHub Actions is configured
to publish the image to Docker Hub.

## Build and test locally

```sh
docker build --tag dsci522-test .
docker run --rm dsci522-test uv run python -c \
  "import cowsay, numpy; cowsay.cow(f'numpy says 1 + 2 + 3 = {numpy.sum([1, 2, 3])}')"
```

## Publish to Docker Hub

Create a Docker Hub access token with Read & Write permissions. In this GitHub
repository, add repository Actions secrets named `DOCKER_USERNAME` (your
lowercase Docker Hub username) and `DOCKER_PASSWORD` (the access token). Push
the Dockerfile, `uv.lock`, and workflow to GitHub; then run **Publish image to
Docker Hub** from the Actions tab if it does not start automatically.

The workflow publishes `latest` and `sha-<7-character-commit-id>` tags to
`<your-dockerhub-username>/dsci522-dockerfile-practice`.