# DSCI 522 Individual Assignment 2

This project is part of DSCI 522: Data Science Workflows. It provides hands-on
practice for Milestone 2 by building a Docker image for a small Python project
and publishing it to Docker Hub with GitHub Actions.

## Project environment

- Python version: 3.14, pinned in `.python-version`
- Dependency manager: `uv`
- Dependencies, pinned to exact versions in `pyproject.toml` and `uv.lock`:
  - `cowsay==6.1`
  - `numpy==2.5.5`

The `Dockerfile` installs the Python environment from the committed lock file.
The `.venv/` directory is excluded from Git.

## Build and test locally

With Docker Desktop running, build the image from the repository root:

```sh
docker build --tag dsci522-test .
```

Run a container to verify both dependencies are available:

```sh
docker run --rm dsci522-test uv run python -c \
  "import cowsay, numpy; cowsay.cow(f'numpy says 1 + 2 + 3 = {numpy.sum([1, 2, 3])}')"
```

## Publish to Docker Hub  

The GitHub Actions workflow at
`.github/workflows/publish-dockerhub.yml` builds the image and publishes the
`latest` and `sha-<7-character-commit-id>` tags.

To configure publishing, add these repository secrets in GitHub under
**Settings → Secrets and variables → Actions**:

- `DOCKER_USERNAME`: your lowercase Docker Hub username
- `DOCKER_PASSWORD`: a Docker Hub access token with Read & Write permissions

The workflow runs when a push changes the `Dockerfile`, a lock file, or the
workflow itself. It can also be started manually from the repository's
**Actions** tab. The Docker Hub repository is created on the first successful
push; make sure it is public.

## Repository links

- GitHub: https://github.com/ankitchhikara13/dsci522-dockerfile-practice
- Docker Hub image: `https://hub.docker.com/r/<your-dockerhub-username>/dsci522-dockerfile-practice`

Replace `<your-dockerhub-username>` with your Docker Hub username before
committing this README.
