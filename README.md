# Password Manager on Kubernetes

A full-stack password manager (React, Node.js, MongoDB) packaged with Docker and deployed on a 3-node Kubernetes cluster.

> The application code comes from [Ayotomiwaadeleye/Password-Manager](https://github.com/Ayotomiwaadeleye/Password-Manager). My work is the DevOps layer around it: the Dockerfiles, the Nginx configuration and the Kubernetes manifests in this repo.

## What I built

- A multi-stage Dockerfile that builds the React (Vite) frontend and serves it with Nginx.
- A Dockerfile for the Node.js/Express backend.
- Versioned images published to Docker Hub.
- Kubernetes manifests: a namespace, MongoDB on a PersistentVolumeClaim, a backend with 3 replicas and a frontend with 3 replicas, each behind a Service.
- An Nginx reverse proxy, so only the frontend is exposed and API requests reach the backend through an internal Service.
- Readiness probes on the frontend and backend.
- Secrets created with kubectl and kept out of Git.

## Screenshot

![Password manager dashboard](docs/dashboard.png)

## Architecture

    Browser
       |
       v
    Frontend Service (NodePort) --> 3 x Nginx pods serving the React app
       |
       |  requests to /api/ are proxied
       v
    Backend Service (ClusterIP) --> 3 x Node.js/Express pods
       |
       v
    MongoDB Service (ClusterIP) --> 1 pod with a 1 GB PersistentVolumeClaim

## Repo layout

    Dockerfile            frontend image: builds the Vite app, serves it with Nginx
    nginx.conf            serves the React app and proxies /api/ to the backend
    src/                  React frontend source
    server/               Node.js/Express backend
    server/Dockerfile     backend image
    k8s/00-namespace.yaml namespace for all resources
    k8s/01-mongo.yaml     MongoDB: PersistentVolumeClaim, Deployment, Service
    k8s/02-backend.yaml   backend: 3 replicas, Service, readiness probe
    k8s/03-frontend.yaml  frontend: 3 replicas, NodePort Service, readiness probe
    .env.example          setting names for the frontend (no real values)
    server/.env.example   setting names for the backend (no real values)

## How to run it

You need Docker, kubectl, a Kubernetes cluster (I used kind with one control-plane and two worker nodes) and your own free Clerk app for the login keys.

**1. Build and push the images.** Replace YOURUSER with your Docker Hub username, and update the image names in `k8s/02-backend.yaml` and `k8s/03-frontend.yaml` to match.

    docker build --build-arg VITE_CLERK_PUBLISHABLE_KEY=<your publishable key> -t YOURUSER/password-manager-frontend:v9 .
    docker build -t YOURUSER/password-manager-backend:v9 ./server
    docker push YOURUSER/password-manager-frontend:v9
    docker push YOURUSER/password-manager-backend:v9

**2. Create the namespace.**

    kubectl apply -f k8s/00-namespace.yaml

**3. Create the Secret.** The keys are never stored in Git. The encryption key must be 64 hex characters.

    kubectl create secret generic backend-secret -n password-manager \
      --from-literal=CLERK_API_KEY=<your Clerk secret key> \
      --from-literal=ENCRYPTION_KEY=$(openssl rand -hex 32) \
      --from-literal=DATABASE_URL=mongodb://mongo:27017/passwordmanager

**4. Deploy the database, backend and frontend.**

    kubectl apply -f k8s/01-mongo.yaml -f k8s/02-backend.yaml -f k8s/03-frontend.yaml
    kubectl get pods -n password-manager

Wait until every pod shows 1/1 Running.

**5. Open the app.**

    kubectl port-forward -n password-manager svc/frontend 8080:80

Then visit http://localhost:8080.

## What I learned

- **Browser code runs in the browser.** The frontend originally called `http://localhost:5000/api/passwords`. In a cluster, `localhost` is the user's own computer, not the backend. I changed the call to a relative `/api/passwords` path and let Nginx proxy `/api/` to the backend Service.
- **Vite bakes `VITE_` variables in at build time.** The Clerk publishable key has to be passed as a Docker build argument. The secret keys never go through `ARG` or `ENV`: they live in a Kubernetes Secret.
- **Read the code before writing the manifests.** The backend lists both `pg` and `mongoose`, but `app.js` only uses MongoDB, so I deployed MongoDB.
- **Key formats matter.** The code reads `ENCRYPTION_KEY` as hex for `aes-256-ctr`, so it must be 64 hex characters.
- **Secrets in logs and in Git.** I removed lines that printed the keys to the logs. The original repo had `.env` files committed, so I started a clean history with `.env` ignored and `.env.example` files instead.
- **Why MongoDB has one replica.** It stores data on a single disk, so more copies would need a replica set, not just a higher replica count.

## Known limitations and next steps

- MongoDB has no username or password. It is only reachable inside the cluster, but a real deployment would add authentication.
- The app is opened with `kubectl port-forward`. An Ingress would be the next step.
- Images are built and pushed by hand. A GitHub Actions pipeline to build and push on every commit is planned.
