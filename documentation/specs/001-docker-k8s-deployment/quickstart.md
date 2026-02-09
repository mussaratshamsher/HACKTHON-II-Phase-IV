# Quickstart Guide: Full-Stack App Docker & Kubernetes Deployment

**Branch**: `001-docker-k8s-deployment` | **Date**: 2026-02-07
**Input**: Generated from implementation plan for Full-Stack App Docker & Kubernetes Deployment.

## Local Development Setup with Docker Compose

This guide will help you set up and run the full-stack application (Next.js frontend and Python backend) locally using Docker Compose.

### Prerequisites

-   Docker Desktop (or Docker Engine and Docker Compose) installed and running on your machine.

### Steps

1.  **Clone the repository:**
    ```bash
    git clone <repository-url>
    cd <repository-name>
    ```

2.  **Navigate to the project root:**
    Ensure you are in the directory containing the `docker-compose.yml` file and the `backend/` and `frontend/` directories.

3.  **Build and run the containers:**
    ```bash
    docker-compose up --build
    ```
    This command will:
    *   Build the Docker images for both the frontend and backend services based on their respective Dockerfiles.
    *   Start both containers.
    *   (Optional) Use `docker-compose up --build -d` to run in detached mode.

4.  **Access the application:**
    *   **Frontend**: Open your web browser and navigate to `http://localhost:<frontend-port>` (check `docker-compose.yml` for the exact port, commonly 3000 for Next.js).
    *   **Backend**: The backend API will be accessible from the frontend container and usually at `http://localhost:<backend-port>` for direct testing (check `docker-compose.yml` for the exact port, commonly 8000 for Python/FastAPI).

5.  **Stop the containers:**
    When you are done, stop the running containers:
    ```bash
    docker-compose down
    ```

## Kubernetes Deployment (Free Tier)

This guide provides an overview of deploying the containerized full-stack application to a Kubernetes cluster, with an emphasis on free-tier services.

### Prerequisites

-   A running Kubernetes cluster (e.g., Minikube for local testing, or a cloud provider's free-tier Kubernetes offering like GKE Autopilot Free Tier, OCI Free Tier).
-   `kubectl` configured to connect to your cluster.
-   Docker images for your frontend and backend pushed to a container registry (e.g., Docker Hub, Google Container Registry).

### Steps

1.  **Build and Push Docker Images:**
    *   Ensure your `Dockerfile.frontend` and `Dockerfile.backend` are correctly configured.
    *   Build images:
        ```bash
        docker build -f Dockerfile.frontend -t your-registry/your-frontend-app:latest .
        docker build -f Dockerfile.backend -t your-registry/your-backend-app:latest .
        ```
    *   Push images to your container registry:
        ```bash
        docker push your-registry/your-frontend-app:latest
        docker push your-registry/your-backend-app:latest
        ```

2.  **Configure Kubernetes Manifests:**
    *   Navigate to the `kubernetes/` directory within your project.
    *   Edit the `.yaml` files (`frontend-deployment.yaml`, `backend-deployment.yaml`, `secrets.yaml`, `configmaps.yaml`) to:
        *   Update image names to point to your pushed images (e.g., `your-registry/your-frontend-app:latest`).
        *   Populate `secrets.yaml` with your actual sensitive environment variables (encoded in Base64).
        *   Populate `configmaps.yaml` with non-sensitive configuration.

3.  **Apply Kubernetes Manifests:**
    ```bash
    kubectl apply -f kubernetes/
    ```
    This command will deploy all resources defined in the `kubernetes/` directory.

4.  **Verify Deployment:**
    *   Check pod status:
        ```bash
        kubectl get pods
        ```
    *   Check service status:
        ```bash
        kubectl get services
        ```
    *   Check Ingress status:
        ```bash
        kubectl get ingress
        ```

5.  **Access the Application:**
    *   Obtain the external IP or hostname from your Ingress resource (e.g., `kubectl get ingress`).
    *   Open your web browser and navigate to the external address.

6.  **Cleanup (Optional):**
    To remove all deployed Kubernetes resources:
    ```bash
    kubectl delete -f kubernetes/
    ```
