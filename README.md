# ⚡ CollabCode — Real-Time Collaborative Code Editor

A professional, high-performance, real-time collaborative code editor built for developers to collaborate instantly. Powered by React, Node.js, Yjs CRDTs, and WebSockets, and fully containerized with Docker for seamless deployment on AWS.

---

## 🚀 Key Features

- **Real-Time Collaboration**: Multiple users can edit the same file simultaneously without conflicts, powered by **Yjs CRDTs** (Conflict-free Replicated Data Types).
- **Monaco Editor Integration**: Offers a rich coding experience with syntax highlighting, autocomplete, and code folding (the same core engine that powers VS Code).
- **Active Collaborator List**: A live sidebar showing active users currently collaborating in the session.
- **Multi-Stage Dockerization**: Optimized Docker build structure that builds the frontend and bundles it directly with the Node.js backend into a single production-ready container.
- **AWS Cloud Ready**: Designed to be easily deployed to AWS (EC2, ECS, or Elastic Beanstalk) using the Docker image.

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
- **Deployment**: Configured for AWS (Elastic Beanstalk, EC2, ECS)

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

## ☁️ Deploying to AWS

This project is fully containerized, making it simple to deploy to AWS using several methods:

### Option A: AWS Elastic Beanstalk (Recommended for Beginners)
1. Initialize an Elastic Beanstalk application using the Web Console or CLI.
2. Choose **Docker** as the platform.
3. Upload the project zip (containing `dockerfile`, `Backend/`, `Frontend/`, and `.dockerignore`).
4. AWS will automatically build the Docker image and deploy it on an EC2 instance.

### Option B: AWS EC2 (Virtual Server)
1. Launch an EC2 instance (Ubuntu/Amazon Linux) and install Docker.
2. Clone your repository onto the instance.
3. Build and run your Docker container:
   ```bash
   docker build -t collab-code-editor .
   docker run -d -p 80:3000 collab-code-editor
   ```
4. Configure the EC2 Security Group to allow inbound traffic on Port 80 (HTTP).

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
