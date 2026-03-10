# 🚀 Deployment Guide: Docker -> Artifact Registry -> Cloud Run -> Cloud Scheduler

This comprehensive guide provides a step-by-step walkthrough for deploying a containerized Python application to Google Cloud Platform (GCP), from Docker image creation to scheduled execution via Cloud Scheduler. Follow these instructions to set up a secure and efficient pipeline.

## Table of Contents
- [Prerequisites](#prerequisites)
- [Phase 1: Artifact Registry Setup](#phase-1-artifact-registry-setup)
- [Phase 2: Build and Push the Docker Image](#phase-2-build-and-push-the-docker-image)
- [Phase 3: Deploy to Cloud Run](#phase-3-deploy-to-cloud-run)
- [Phase 4: Security & IAM Setup](#phase-4-security--iam-setup)
- [Phase 5: Cloud Scheduler Configuration](#phase-5-cloud-scheduler-configuration)
- [Routine Updates (Cheat Sheet)](#routine-updates-cheat-sheet)

## Prerequisites
Before starting, ensure you have the Google Cloud CLI (`gcloud`) installed and authenticated, and that the following APIs are enabled in your GCP project:

- `Artifact Registry API` (`artifactregistry.googleapis.com`)
- `Cloud Run API` (`run.googleapis.com`)
- `Cloud Scheduler API` (`cloudscheduler.googleapis.com`)

You can enable them quickly via terminal:

```bash
gcloud services enable artifactregistry.googleapis.com run.googleapis.com cloudscheduler.googleapis.com
```

## Phase 1: Artifact Registry Setup
First, we need to create a secure repository in GCP to store our Docker images.

1.  Create the Docker repository:

```bash
gcloud artifacts repositories create <repository_name> \
    --repository-format=docker \
    --location=<region> \
    --description="Docker repository for data extraction jobs"
```
2.  Authenticate local Docker with GCP:
This configures your local Docker client to seamlessly push to the Artifact Registry in your specified region.

```bash
gcloud auth configure-docker <region>-docker.pkg.dev
```

## Phase 2: Build and Push the Docker Image
With the repository ready, we compile the code into an image and push it to the cloud.

1.  Build the image:

    > **Note:** The `--platform linux/amd64` flag ensures compatibility with Cloud Run, which is critical if you are building the image on an ARM-based machine (like Apple Silicon M1/M2/M3).

```bash
docker build --platform linux/amd64 -t <region>-docker.pkg.dev/<project_id>/<repository_name>/<image_name>:<tag> .
```
2.  Push the image to Artifact Registry:

```bash
docker push <region>-docker.pkg.dev/<project_id>/<repository_name>/<image_name>:<tag>
```

## Phase 3: Deploy to Cloud Run
Now we create a fully managed service from our uploaded image. We will lock it down so it cannot be accessed publicly.

1.  Deploy the service:

```bash
gcloud run deploy <cloud_run_service_name> \
    --image=<region>-docker.pkg.dev/<project_id>/<repository_name>/<image_name>:<tag> \
    --region=<region> \
    --no-allow-unauthenticated \
    --set-env-vars="ENV_VAR_1=value1,ENV_VAR_2=value2"
```
    > **Note:** Upon successful deployment, the terminal will output a Service URL (e.g., `https://<cloud_run_service_name>-xxx.a.run.app`). Copy this URL; you will need it for Phase 5.

## Phase 4: Security & IAM Setup
To trigger the secure Cloud Run service, we must create a dedicated Service Account (SA) and grant it the exact permissions it needs—nothing more.

1.  Create a dedicated Service Account:

```bash
gcloud iam service-accounts create <scheduler_sa_name> \
    --display-name="SA for Cloud Scheduler to invoke Cloud Run"
```
2.  Grant Invoker permissions strictly to the specific Cloud Run service:
Instead of granting project-wide access, we bind the role specifically to the service we just deployed.

```bash
gcloud run services add-iam-policy-binding <cloud_run_service_name> \
    --region=<region> \
    --member="serviceAccount:<scheduler_sa_name>@<project_id>.iam.gserviceaccount.com" \
    --role="roles/run.invoker"
```

## Phase 5: Cloud Scheduler Configuration
Finally, we set up the cron job that will wake up and execute the Cloud Run endpoint using OpenID Connect (OIDC) authentication.

1. Granting Invoker role to the Service Account:

```bash
gcloud run services add-iam-policy-binding <cloud_run_service_name> \
    --member="serviceAccount:<service_account_name>@<project_id>.iam.gserviceaccount.com" \
    --role="roles/run.invoker" \
    --region=<region>

2.  Create the Scheduler Job:
Replace `<cloud_run_service_url>` with the URL generated at the end of Phase 3.

```bash
gcloud scheduler jobs create http <scheduler_job_name> \
    --location=<region> \
    --schedule="<cron_schedule>" \
    --time-zone="<time_zone>" \
    --uri="<cloud_run_service_url>/<your_api_endpoint>" \
    --http-method=GET \
    --no-allow-unauthenticated \
    --oidc-service-account-email="<service_account_name>@<project_id>.iam.gserviceaccount.com"
```
(Example parameters: `--schedule="20 18 * * 1-5"` for weekdays at 18:20, `--time-zone="Europe/Warsaw"`).

## Routine Updates (Cheat Sheet)
Once the infrastructure is configured, future code updates require only three commands:

```bash
docker build --platform linux/amd64 -t <region>-docker.pkg.dev/<project_id>/<repository_name>/<image_name>:<new_tag> .
```
```bash
docker push <region>-docker.pkg.dev/<project_id>/<repository_name>/<image_name>:<new_tag>
```
```bash
gcloud run deploy <cloud_run_service_name> --image=<region>-docker.pkg.dev/<project_id>/<repository_name>/<image_name>:<new_tag> --region=<region>
```