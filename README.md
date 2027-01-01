# DigiProfile – Docker Compose & Kubernetes Deployment

A complete hands-on DevOps project demonstrating containerization and deployment of a multi-service Java web application using Docker, Docker Compose and Kubernetes on AWS.

The project covers building custom Docker images, pushing images to Docker Hub, creating Kubernetes manifests, configuring persistent storage, managing application secrets, and deploying a multi-container application on an AWS Kubernetes cluster created using kOps.

---

## Project Overview

DigiProfile is a Java-based web application deployed using a multi-service architecture.

The application consists of:

- **Java Application:** Runs on Apache Tomcat.
- **MySQL:** Stores application data.
- **Memcached:** Provides caching.
- **RabbitMQ:** Provides message queuing.
- **Nginx:** Acts as a reverse proxy to the application.

The application was first containerized using Docker and Docker Compose and then deployed on Kubernetes using individual YAML manifests.

## Technologies Used

| Category | Technologies |
|---|---|
| Cloud Platform | AWS |
| Containerization | Docker |
| Container Orchestration | Kubernetes |
| Kubernetes Cluster Management | kOps |
| Container Registry | Docker Hub |
| CI/CD Foundation | Git, GitHub |
| Build Tool | Maven |
| Programming Language | Java |
| Application Server | Apache Tomcat |
| Web Server | Nginx |
| Database | MySQL |
| Caching | Memcached |
| Message Broker | RabbitMQ |
| Persistent Storage | AWS EBS |
| Configuration Management | Kubernetes Configurations and Secrets |
| Networking | Kubernetes Services and Ingress |

---

## Project Architecture

The application uses a multi-tier architecture.

### Application Flow

```text
                   USER / BROWSER
                         |
                         |
                       NGINX
                         |
                         |
                  JAVA APPLICATION
                    (Tomcat:8080)
                         |
          _______________|_______________
          |              |              |
          |              |              |
        MYSQL         MEMCACHED       RABBITMQ
       (3306)          (11211)         (5672)
          |
          |
     AWS EBS STORAGE
     (Persistent Volume)
```

### Kubernetes Architecture

```text
                  AWS CLOUD
                      |
                      |
               kOps Kubernetes
                   Cluster
                      |
          __________________________
          |                        |
       Control Plane            Worker Nodes
                                   |
                  ______________________________
                  |             |              |
                  |             |              |
              NGINX Pod      App Pod        DB Pod
                  |             |              |
              Web Service   App Service    DB Service
                                |              |
                            Tomcat:8080    MySQL:3306
                                               |
                                           PVC / PV
                                               |
                                            AWS EBS

                  Additional Services:
                  - Memcached Deployment
                  - RabbitMQ Deployment
```

---

## Docker Containerization

Created custom Dockerfiles for the application, database and web server.

### 1. Application Dockerfile

- Used a multi-stage Docker build.
- Maven used to compile and package the Java application.
- Generated WAR artifact.
- Copied the WAR file into the Tomcat image.
- Application runs on port 8080.

### 2. Database Dockerfile

- Used MySQL 8.0.33 base image.
- Added the database backup SQL file.
- Configured automatic database initialization through the MySQL entrypoint directory.

### 3. Web Server Dockerfile

- Used the Nginx base image.
- Added custom Nginx configuration.
- Configured Nginx as a reverse proxy to the application container.

### Docker Image Build Commands

**Application Image**

```bash
docker build -t arshansheikh/digiprofile-app:v1 \
-f Docker-files/app/Dockerfile .
```

**Database Image**

```bash
docker build -t arshansheikh/digiprofile-db:v1 \
-f Docker-files/db/Dockerfile Docker-files/db/
```

**Web Server Image**

```bash
docker build -t arshansheikh/digiprofile-web:v1 \
-f Docker-files/web/Dockerfile Docker-files/web/
```

### Docker Hub Images

All three custom images were successfully built and pushed to Docker Hub.

| Service | Docker Hub Image | Tag |
|---|---|---|
| Application | `arshansheikh/digiprofile-app` | v1 |
| Database | `arshansheikh/digiprofile-db` | v1 |
| Web Server | `arshansheikh/digiprofile-web` | v1 |

Pull images using:

```bash
docker pull arshansheikh/digiprofile-app:v1

docker pull arshansheikh/digiprofile-db:v1

docker pull arshansheikh/digiprofile-web:v1
```

---

## Docker Compose Deployment

Created a Docker Compose configuration to manage multiple application services together.

### Services

- `app01` – Java application running on Tomcat.
- `db01` – MySQL database.
- `mc01` – Memcached.
- `rmq01` – RabbitMQ.
- `webserver01` – Nginx reverse proxy.

### Important Docker Compose Commands

Start all services:

```bash
docker compose up -d
```

Build and start containers:

```bash
docker compose up -d --build
```

Check running containers:

```bash
docker compose ps
```

View logs:

```bash
docker compose logs -f
```

Stop services:

```bash
docker compose down
```

---

## Kubernetes Deployment

After containerizing the application, deployed the services on an AWS Kubernetes cluster using Kubernetes YAML manifests.

### Kubernetes Resources Created

| Resource | Purpose |
|---|---|
| Deployment | Manages application pods |
| Service | Provides internal service discovery and networking |
| Secret | Stores application configuration credentials |
| PersistentVolumeClaim | Requests persistent database storage |
| PersistentVolume | Represents provisioned persistent storage |
| Ingress | Defines external HTTP routing rules |

### Kubernetes Deployments

Created individual deployments for:

1. MySQL
2. Memcached
3. RabbitMQ
4. Java Application
5. Nginx Web Server

Each application component has its own Kubernetes Deployment and Service.

### Kubernetes Services

Configured ClusterIP services for internal communication.

| Service | Port |
|---|---|
| MySQL | 3306 |
| Memcached | 11211 |
| RabbitMQ | 5672 |
| Tomcat Application | 8080 |
| Nginx | 80 |

### Kubernetes Secrets

Created `app-secret.yaml` to provide environment variables securely to application containers.

Configured:

- MySQL root password
- MySQL database name
- MySQL username and password
- RabbitMQ username and password

Note: Kubernetes Secret values are Base64 encoded, not encrypted by default. Production credentials should be managed using appropriate secret-management practices.

### Persistent Storage

Configured PersistentVolumeClaim for MySQL database storage.

- Requested storage: 3Gi
- Access mode: ReadWriteOnce
- Storage provider: AWS EBS through the Kubernetes EBS CSI provisioner.
- Default StorageClass: `kops-csi-1-21`

This allows database data to persist beyond the lifecycle of an individual MySQL pod.

### Ingress Configuration

Created an Ingress resource to define external HTTP routing.

Configured hostname:

```text
digiprofile.sheikhinfo.xyz
```

Ingress routes incoming application traffic to the Nginx Kubernetes Service.

An operational external route requires an installed Ingress Controller and corresponding DNS configuration.

---

## Kubernetes Project Structure

```text
Docker-Compose-Kubernetes-Deployment/
│
├── Docker-files/
│   │
│   ├── app/
│   │   └── Dockerfile
│   │
│   ├── db/
│   │   ├── Dockerfile
│   │   └── db_backup.sql
│   │
│   └── web/
│       ├── Dockerfile
│       └── nginx.conf
│
├── kubedefs/
│   │
│   ├── app-deployment.yaml
│   ├── app-service.yaml
│   ├── app-secret.yaml
│   │
│   ├── db-deployment.yaml
│   ├── db-service.yaml
│   ├── db-pvc.yaml
│   │
│   ├── mc-deployment.yaml
│   ├── mc-service.yaml
│   │
│   ├── rmq-deployment.yaml
│   ├── rmq-service.yaml
│   │
│   ├── web-deployment.yaml
│   ├── web-service.yaml
│   │
│   └── ingress.yaml
│
├── src/
├── .env.example
├── .gitignore
├── docker-compose.yml
├── pom.xml
└── README.md
```

---

## Kubernetes Deployment Commands

### Apply Kubernetes Manifests

Create application secrets:

```bash
kubectl apply -f kubedefs/app-secret.yaml
```

Create persistent storage:

```bash
kubectl apply -f kubedefs/db-pvc.yaml
```

Deploy database:

```bash
kubectl apply -f kubedefs/db-deployment.yaml
kubectl apply -f kubedefs/db-service.yaml
```

Deploy Memcached:

```bash
kubectl apply -f kubedefs/mc-deployment.yaml
kubectl apply -f kubedefs/mc-service.yaml
```

Deploy RabbitMQ:

```bash
kubectl apply -f kubedefs/rmq-deployment.yaml
kubectl apply -f kubedefs/rmq-service.yaml
```

Deploy Java application:

```bash
kubectl apply -f kubedefs/app-deployment.yaml
kubectl apply -f kubedefs/app-service.yaml
```

Deploy Nginx:

```bash
kubectl apply -f kubedefs/web-deployment.yaml
kubectl apply -f kubedefs/web-service.yaml
```

Apply Ingress:

```bash
kubectl apply -f kubedefs/ingress.yaml
```

Alternatively, apply all manifests:

```bash
kubectl apply -f kubedefs/
```

### Important Kubernetes Commands

Check all pods:

```bash
kubectl get pods
```

Check services:

```bash
kubectl get svc
```

Check deployments:

```bash
kubectl get deployments
```

Check persistent volume claims:

```bash
kubectl get pvc
```

Check persistent volumes:

```bash
kubectl get pv
```

Check StorageClasses:

```bash
kubectl get storageclass
```

Check Ingress:

```bash
kubectl get ingress
```

Check resources across namespaces:

```bash
kubectl get all -A
```

Check pod logs:

```bash
kubectl logs <pod-name>
```

Describe a pod:

```bash
kubectl describe pod <pod-name>
```

Check deployment rollout:

```bash
kubectl rollout status deployment/<deployment-name>
```

---

## Deployment Verification

Successfully deployed the following application components on the Kubernetes cluster.

| Component | Kubernetes Resource | Status |
|---|---|---|
| MySQL | Deployment | Running |
| Memcached | Deployment | Running |
| RabbitMQ | Deployment | Running |
| Java Application | Deployment | Running |
| Nginx | Deployment | Running |

All five application components reached the `Running` state.

Database persistent storage was also successfully provisioned after configuring the correct default StorageClass.

---

## GitHub Version Control

Used Git and GitHub to manage the project source code and Kubernetes configuration files.

Important commands:

```bash
git status

git add .

git commit -m "Deploy DigiProfile application on Kubernetes"

git push origin main
```

Docker images are maintained separately on Docker Hub, while application source code and deployment manifests are maintained in GitHub.

---

## Key DevOps Concepts Practiced

Through this project, I gained hands-on experience with:

- Docker image creation and containerization.
- Multi-stage Docker builds.
- Docker Compose multi-container orchestration.
- Docker Hub image repositories.
- Kubernetes Deployments and ReplicaSets.
- Kubernetes Services and internal DNS.
- Kubernetes Secrets and environment variables.
- PersistentVolume and PersistentVolumeClaim.
- AWS EBS persistent storage.
- AWS Kubernetes cluster management using kOps.
- Nginx reverse proxy configuration.
- Kubernetes Ingress resources.
- Git and GitHub version control.
- Application troubleshooting and pod lifecycle management.

---

## Future Improvements

- Configure and verify external Ingress access.
- Implement HTTPS using TLS certificates.
- Configure Jenkins-based CI/CD pipelines.
- Automate Docker image builds and pushes.
- Implement Kubernetes monitoring using Prometheus and Grafana.
- Improve production secret management.
- Configure resource monitoring and application health probes.

---

## Author

**Arshan Sheikh**

DevOps / Cloud Engineering Learner

GitHub: `arshansheikh`

Project: `Docker-Compose-Kubernetes-Deployment`

---

*This project was developed as a hands-on DevOps learning project to understand containerization, orchestration, cloud infrastructure, persistent storage and application deployment.*
