# ⚡ CollabCode — Real-Time Collaborative Code Editor

A professional, high-performance, real-time collaborative code editor built for developers to collaborate instantly. Powered by React, Node.js, Yjs CRDTs, and WebSockets, and fully containerized with Docker for seamless deployment on AWS.

---

## 🚀 Key Features

- **Real-Time Collaboration**: Multiple users can edit the same file simultaneously without conflicts, powered by **Yjs CRDTs** (Conflict-free Replicated Data Types).
- **Monaco Editor Integration**: Offers a rich coding experience with syntax highlighting, autocomplete, and code folding (the same core engine that powers VS Code).
- **Active Collaborator List**: A live sidebar showing active users currently collaborating in the session.
- **Multi-Stage Dockerization**: Optimized Docker build structure that builds the frontend and bundles it directly with the Node.js backend into a single production-ready container.
- **AWS Cloud Ready**: Designed to be easily deployed to AWS using Amazon ECR (Elastic Container Registry) and ECS (Elastic Container Service) with AWS Fargate.

---

## 🛠️ Tech Stack

### Frontend
- **Framework**: React 19 (Functional Components, Hooks)
- **Build Tool**: Vite (Ultra-fast hot module replacement)
- **Styling**: Tailwind CSS v4 (Modern, utility-first CSS framework)
- **Editor**: Monaco Editor (`@monaco-editor/react`)
- **Sync/CRDTs**: `yjs`, `y-monaco`, `y-socket.io`

### Backend
- **Runtime**: Node.js
- **Framework**: Express.js
- **Real-time Communication**: Socket.io & `y-socket.io` (for WebSocket synchronization and connection state)

### DevOps & Cloud
- **Containerization**: Docker (Multi-stage build)
- **Deployment**: Configured for AWS (Amazon ECR & Amazon ECS Fargate)

---

## 📐 How it Works

```mermaid
graph TD
    A[User A - Monaco Editor] <-->|Yjs CRDTs| B(SocketIOProvider)
    C[User B - Monaco Editor] <-->|Yjs CRDTs| D(SocketIOProvider)
    B <-->|WebSockets| E[Node.js + Express Backend]
    D <-->|WebSockets| E
    E <-->|y-socket.io Server| F((Shared Document State))
```

1. **Yjs CRDTs** ensure that regardless of typing speed, network latency, or editing location, all collaborative inputs are merged seamlessly without overwriting anyone's code.
2. **Socket.io** maintains a persistent, bi-directional WebSocket connection between client browsers and the backend server.
3. The **Multi-stage Dockerfile** creates an intermediate container to compile the frontend assets (`npm run build`) and copies the resulting bundle into the backend server's public folder, ensuring a single lightweight production server image.

---

## 📦 Getting Started

### 📋 Prerequisites
Ensure you have the following installed on your machine:
- [Node.js](https://nodejs.org) (v20 or higher recommended)
- [Docker](https://www.docker.com) (optional, for containerized running)

---

### 🖥️ Local Development (Without Docker)

#### 1. Clone the repository
```bash
git clone https://github.com/vansh1105/docker-aws.git
cd docker-aws
```

#### 2. Start the Backend Server
```bash
cd Backend
npm install
npm run dev
# Server will run on http://localhost:3000
```

#### 3. Start the Frontend App
```bash
cd ../Frontend
npm install
npm run dev
# Frontend development server will run on http://localhost:5173
```

---

### 🐳 Running with Docker Locally

To run the entire application in a containerized environment exactly as it would run in production:

#### 1. Build the Docker Image
```bash
docker build -t collab-code-editor .
```

#### 2. Run the Container
```bash
docker run -p 3000:3000 collab-code-editor
```
Open your browser and navigate to `http://localhost:3000` to access the application.

---

## ☁️ Deploying to AWS (ECR & ECS Fargate)

This project is deployed to AWS using **Amazon ECR (Elastic Container Registry)** to store our Docker image and **Amazon ECS (Elastic Container Service)** with **AWS Fargate** (serverless container hosting) to run our application.

Here is the step-by-step guide to deploying this project:

### 📦 Phase 1: Push the Docker Image to AWS ECR

#### 1. Install AWS CLI & Configure
Make sure you have the AWS CLI installed and configured with your credentials:
```bash
aws configure
```

#### 2. Create an AWS ECR Repository
Create a private repository to host your Docker image. You can do this via the AWS Console or using the CLI:
```bash
aws ecr create-repository --repository-name collab-code-editor --region <your-region>
```

#### 3. Authenticate Docker with Amazon ECR
Retrieve the login token and authenticate your local Docker client to your ECR registry:
```bash
aws ecr get-login-password --region <your-region> | docker login --username AWS --password-stdin <aws-account-id>.dkr.ecr.<your-region>.amazonaws.com
```

#### 4. Build, Tag, and Push the Image
Build the production Docker image locally, tag it for your ECR repository, and push it to AWS:
```bash
# Build the image locally
docker build -t collab-code-editor .

# Tag the image for ECR
docker tag collab-code-editor:latest <aws-account-id>.dkr.ecr.<your-region>.amazonaws.com/collab-code-editor:latest

# Push the image to ECR
docker push <aws-account-id>.dkr.ecr.<your-region>.amazonaws.com/collab-code-editor:latest
```

---

### 🚀 Phase 2: Deploy to Amazon ECS using AWS Fargate

#### 1. Create an ECS Cluster
1. Navigate to the **Amazon ECS** console.
2. Click **Create cluster**.
3. Enter a cluster name (e.g., `CollabCode-Cluster`).
4. Select **AWS Fargate (serverless)** as the infrastructure option and click **Create**.

#### 2. Create a Task Definition
1. In the ECS left sidebar, click **Task definitions** and select **Create new task definition** -> **Create new task definition**.
2. **Task definition configuration**:
   - **Task definition family**: `collab-code-task`
   - **Infrastructure requirements**: Select **AWS Fargate**.
   - **Operating system/Architecture**: `Linux/X86_64`
   - **Task size**: Set CPU to `0.5 vCPU` and Memory to `1 GB` (or appropriate small sizes).
3. **Container details**:
   - **Name**: `collab-code-container`
   - **Image URI**: Enter your ECR Image URI (e.g., `<aws-account-id>.dkr.ecr.<your-region>.amazonaws.com/collab-code-editor:latest`).
   - **Port mappings**:
     - **Container port**: `3000`
     - **Protocol**: `TCP`
     - **App protocol**: `HTTP`
4. Click **Create** to register the Task Definition.

#### 3. Run and Deploy the ECS Service
1. Inside your created ECS cluster, go to the **Services** tab and click **Create**.
2. **Deployment configuration**:
   - **Application type**: Service
   - **Task definition**: Select family `collab-code-task` and revision `latest`.
   - **Service name**: `collab-code-service`
   - **Desired tasks**: `1`
3. **Networking**:
   - **VPC**: Choose your default VPC.
   - **Subnets**: Choose all available subnets.
   - **Security group**: Create a new Security Group and **edit the Inbound Rules** to allow TCP traffic on **Port 3000** from **Anywhere (0.0.0.0/0)** so that users can connect to the editor and WebSocket server.
   - **Public IP**: Ensure it is set to **Turned on** (so your tasks get public IPs to be reachable).
4. Click **Create** to deploy the service.

#### 4. Access your Application
1. In the ECS cluster, open the **Tasks** tab.
2. Click on the running task to open its details.
3. Find the **Public IP** under the network configuration.
4. Access the application in your browser at `http://<your-task-public-ip>:3000`.

---

## 📂 Project Structure

```text
├── Backend/                 # Node.js + Socket.io Server
│   ├── server.js            # Entry point for backend & WebSocket sync
│   ├── package.json         # Backend dependencies
│   └── public/              # Production frontend assets (built dynamically)
├── Frontend/                # React + Vite App
│   ├── src/                 # React components and pages
│   │   ├── app/             # Editor implementation and styling
│   │   └── main.jsx         # App mounting
│   ├── package.json         # Frontend dependencies
│   └── vite.config.js       # Vite configuration
├── dockerfile               # Multi-stage production Docker build recipe
├── .dockerignore            # Excludes node_modules and logs from Docker context
└── .gitignore               # Excludes dependency and build files from Git
```

---

## 👤 Author
- **Vansh Gandhi** — [GitHub](https://github.com/vansh1105)
