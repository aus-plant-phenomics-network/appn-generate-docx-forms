# Marimo YAML-to-DOCX application

A single-page marimo frontend mounted in FastAPI. The `POST /yamltodocx` endpoint writes the uploaded YAML into an isolated temporary directory, runs `generate-docx-form`, and streams the generated DOCX back to the browser.

## Prerequisites

- Python 3.11+
- Docker Engine, with the current user permitted to run `docker`
- A locally available Docker image named `generate-docx-form`

## Run

Open <http://127.0.0.1:8000/>. API documentation is available at <http://127.0.0.1:8000/docs>.

To use another converter image or timeout:

```bash
GENERATE_DOCX_IMAGE=my-image:tag DOCKER_TIMEOUT_SECONDS=180 python backend.py
```

## Request contract

```bash
curl -X POST http://127.0.0.1:8000/yamltodocx \
  -F 'output_filename_docx=my-form.docx' \
  -F 'yaml_file=@my-form.yaml;type=application/yaml' \
  --output my-form.docx
```

Both supplied `.yaml`/`.yml`/`.docx` extensions are removed before the server creates canonical `<stem>.yaml` and `<stem>.docx` names. Unsafe characters are replaced, path components are discarded, uploads are limited to 5 MiB, and each conversion receives a separate temporary working directory.

## Deployment note

Run this FastAPI process on a trusted Docker host. Exposing the Docker socket to a container is highly privileged and is not recommended for an internet-facing service. Add authentication, request-rate limits, and an allow-listed converter image (see below) before exposing the endpoint beyond a trusted network.



### Specifiy the build commands using the uv tool-

For this web application, I recommend using uv as a non-packaged application project, with dependencies recorded in pyproject.toml and locked in uv.lock. The uv sync command creates the virtual environment and installs the locked dependencies, while uv run executes the server inside that environment.

Option 1: Convert the downloaded project to uv

Extract the ZIP and enter the directory:

unzip marimo-yamltodocx-fastapi.zip
cd marimo-yamltodocx-fastapi


Initialize it as a non-packaged application:

```bash
uv init --bare
```

Add the required dependencies:


```bash
uv add \
  "fastapi>=0.115,<1" \
  "httpx>=0.27,<1" \
  "marimo>=0.19,<1" \
  "python-multipart>=0.0.9,<1" \
  "uvicorn[standard]>=0.30,<1"
```

This creates or updates:


```bash
pyproject.toml
uv.lock
.venv/
```

uv add records dependencies in pyproject.toml and updates the lockfile. The environment and lockfile are otherwise created automatically by project commands such as uv sync, uv lock, or uv run.

Start the application

Run the existing Python entry point:


```bash
uv run python backend.py
```

Then open:

http://127.0.0.1:8000/


FastAPI API documentation will be available at:

http://127.0.0.1:8000/docs



### Complete clean-build sequence

Starting from the downloaded ZIP, the full sequence is:

```bash
unzip marimo-yamltodocx-fastapi.zip
cd marimo-yamltodocx-fastapi

uv init --bare

uv add \
  "fastapi>=0.115,<1" \
  "httpx>=0.27,<1" \
  "marimo>=0.19,<1" \
  "python-multipart>=0.0.9,<1" \
  "uvicorn[standard]>=0.30,<1"

uv sync
uv run python backend.py
```

You technically do not need both uv add and uv sync during the initial setup because uv add resolves and installs the dependencies. Keeping uv sync in build or deployment instructions is nevertheless useful because it explicitly ensures that .venv matches uv.lock.

Reproducible deployment build

After committing both pyproject.toml and uv.lock, deployment can use:


```bash
uv sync --frozen
uv run --frozen python backend.py
```

The --frozen option means the deployment uses the existing lockfile without modifying it. This is preferable for repeatable builds.

Run through Uvicorn directly

Instead of executing the if __name__ == "__main__" block, you can invoke Uvicorn directly:


```bash
uv run uvicorn backend:app --host 0.0.0.0 --port 8000
```

For local development with automatic reload:


```bash
uv run uvicorn backend:app  --host 127.0.0.1  --port 8000 --reload
```

Do not use --reload in production.


#### Docker image prerequisite

The Python build does not build the generate-docx-form image. Before starting the web application, confirm that this image exists:


```bash
docker image inspect generate-docx-form
```

If the converter repository contains its Dockerfile, build it separately:


```bash
cd ../docker

docker build \
  --tag generate-docx-form \
  /path/to/appn-generate-docx-forms
```

Then start the web application:


```bash
uv run uvicorn backend:app \
  --host 0.0.0.0 \
  --port 8000
```

#### Useful uv maintenance commands

Update the lockfile within the declared version constraints:


```bash
uv lock --upgrade
```

Synchronize the environment afterward:


```bash
uv sync
```

Inspect installed dependencies:


```bash
uv tree
```

Check the application imports:


```bash
uv run python -m py_compile app.py backend.py
```


The key production commands are therefore:


```bash
uv sync --frozen
uv run --frozen uvicorn backend:app --host 0.0.0.0 --port 8000
```

