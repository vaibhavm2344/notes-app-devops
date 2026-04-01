# Notes App

Simple full-stack note app. Built with React frontend, Express backend, MongoDB and Docker/Kubernetes.

## What is implemented

- React/Vite frontend UI for notes
- CRUD APIs in Express (`/api/notes`)
- Mongoose model in `Backend/models/noteModel.js`
- MongoDB config in `Backend/config/mongodb.js`
- Nginx proxy config (`nginx.conf`) directs `/api` to backend and `/` to frontend
- Docker Compose files:
  - `docker-compose.build.yml` (build images)
  - `docker-compose.prod.yml` (run services)
- Kubernetes manifests in `k8s/`
- Jenkins pipeline in `Jenkinsfile`

## Run Local

1. Backend:
   - `cd Backend`
   - `npm install`
   - set `.env` `MONGO_URI`
   - `npm run dev`
2. Frontend:
   - `cd Frontend`
   - `npm install`
   - `npm run dev`
3. or Docker Compose:
   - `docker compose -f docker-compose.build.yml build`
   - `docker compose -f docker-compose.prod.yml up -d`

## K8s deploy

`kubectl apply -f k8s/`

## CI/CD

- Jenkinsfile builds and pushes Docker images and deploys with `kubectl apply -f k8s/`

## Notes

- App supports create/read/update/delete notes.
- Data is persisted in MongoDB.

