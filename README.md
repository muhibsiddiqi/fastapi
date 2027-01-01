# FastAPI Deployment Practice

A small FastAPI application used to explore serving a Python API in Docker and automating deployment with GitHub Actions.

## Run locally

```bash
python -m venv .venv
# Activate the environment for your operating system
python -m pip install -r requirements.txt
uvicorn main:app --reload
```

Visit `http://localhost:8000/` for the example response or `http://localhost:8000/docs` for the interactive API documentation.

## Run with Docker

```bash
docker build -t fastapi-app .
docker run --rm -p 8000:80 fastapi-app
```

## Repository structure

| Path | Purpose |
| --- | --- |
| `main.py` | Example FastAPI endpoint |
| `requirements.txt` | Python dependencies |
| `Dockerfile` | Container configuration |
| `.github/workflows/` | Deployment workflow experiments |

The original alternate Dockerfile is preserved at `examples/Dockerfile.experimental`.

The GitHub Actions configurations are experiments involving deployment to an EC2 host. They require separate infrastructure and action secrets. Deployment has not been verified here. Review the workflows before enabling or merging deployment changes.

## Source

Forked from [tjdevops1/fastapi](https://github.com/tjdevops1/fastapi). This fork includes a change to the Docker deployment workflow. The original application is a simple example rather than a full production API.
