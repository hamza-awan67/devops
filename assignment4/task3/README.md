# Task 3: Guestbook Application Deployment & Ingress Exposure

## Steps Executed
1. Deployed `redis-leader` (Deployment + Service).
2. Deployed `redis-follower` (Deployment + Service).
3. Deployed `frontend` (Deployment + Service).
4. Applied `guestbook-ingress.yaml` to expose the frontend at `http://guestbook.local` via Nginx Ingress Controller.
