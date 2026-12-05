# Flask App with Kubernetes and Terraform Files

A 2025 learning project that packages a small Flask app and includes Kubernetes manifests, Terraform configuration, and a GitHub Actions workflow. The app exposes one HTTP route that returns a greeting.

## Features

- Serves a greeting at `GET /` on port `5000` (`app/main.py`).
- Builds a Docker image from the Flask app (`app/Dockerfile`).
- Defines a Kubernetes Deployment with two replicas and a LoadBalancer Service (`k8s/`).
- Includes Terraform configuration for AWS resources (`terraform/`).
- Includes a GitHub Actions workflow that builds and pushes a Docker image and runs deployment commands over SSH on pushes and pull requests to `main` (`.github/workflows/ci-cd.yml`).

## Tech stack

- Python 3.10, Flask 2.3.2
- Docker
- Kubernetes
- Terraform and AWS provider
- GitHub Actions

## Project structure

```text
app/                  Flask app, requirements, and Dockerfile
k8s/                  Kubernetes Deployment and Service manifests
terraform/            AWS infrastructure configuration and outputs
.github/workflows/    CI/CD workflow
```

## Getting started

Run the app locally from the repository root:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r app/requirements.txt
python app/main.py
```

On Windows PowerShell, activate the environment with:

```powershell
.venv\Scripts\Activate.ps1
```

Then open `http://localhost:5000/`. The app listens on `0.0.0.0:5000`.

To build the container image from the repository root:

```bash
docker build -t flask-app ./app
```

The Kubernetes manifests and Terraform configuration are included, but a complete deployment sequence is untested. The Terraform output refers to an `module.eks` that is not declared in the repository, and `terraform/main.tf` also expects a public key file that is not included.

## Configuration

The Flask app has no environment variable configuration. Terraform declares `region` and `cluster_name` variables with defaults in `terraform/variables.tf`.

## Notes

The GitHub Actions workflow expects repository secrets for Docker Hub credentials and the SSH deployment host and key. The workflow applies manifests from `~/k8s` on the remote host; configure that host and its files to match before relying on deployment. Never commit secrets.

More projects: https://nguyenhaiminh.com
