<div align="center">

# 🚀 Chatly — End-to-End DevOps Delivery

**One real-time messaging application · Three GitHub repositories · One delivery workflow**

![Portfolio](https://img.shields.io/badge/Portfolio-End--to--End_DevOps-0c8599?style=for-the-badge) ![AWS](https://img.shields.io/badge/Cloud-AWS-232F3E?style=for-the-badge&logo=amazonwebservices) ![Jenkins](https://img.shields.io/badge/CI%2FCD-Jenkins-D24939?style=for-the-badge&logo=jenkins) ![Kubernetes](https://img.shields.io/badge/Orchestration-Kubernetes-326CE5?style=for-the-badge&logo=kubernetes)

![Chatly project hero](docs/assets/chatly-platform-hero-4k.jpg)

**[Application](https://github.com/Engg-Sayed-Abdul-Qayum/Chatly-Messaging)** · **[Infrastructure](https://github.com/Engg-Sayed-Abdul-Qayum/Chatly-Infra)** · **[Deployment](https://github.com/Engg-Sayed-Abdul-Qayum/Chatly-Deployment)**

</div>

## 🎯 Project at a glance

- **Product:** Chatly / Chatterly — a demo real-time messaging web application.
- **Application:** React, TypeScript, Vite, Node.js, Express and Socket.IO.
- **Infrastructure:** Terraform-provisioned AWS resources and Ubuntu server tooling.
- **Delivery:** Jenkins pipelines build, publish, retrieve and deploy Docker images.
- **Runtime:** Kubernetes-in-Docker (**kind**) on EC2, using three Chatly replicas.
- **Objective:** Demonstrate the journey from source change to browser-accessible service.

## 🏗️ How the repositories connect

![Three-repository architecture](docs/assets/three-repository-architecture-4k.png)

| Repository | Responsibility | Explore |
|---|---|---|
| **01 · Chatly-Messaging** | React frontend, Socket.IO backend, app CI, Docker build, image push to AWS ECR | [Source & pipelines](https://github.com/Engg-Sayed-Abdul-Qayum/Chatly-Messaging) |
| **02 · Chatly-Infra** | Terraform VPC, EC2, networking, IAM, ECR, S3, and Ubuntu setup scripts | [Infrastructure code](https://github.com/Engg-Sayed-Abdul-Qayum/Chatly-Infra) |
| **03 · Chatly-Deployment** | ECR image retrieval, image health test, Kubernetes rollout and checks | [Deployment code](https://github.com/Engg-Sayed-Abdul-Qayum/Chatly-Deployment) |

## 🎞️ Animated end-to-end workflow

![Animated delivery pipeline — all stages remain visible](docs/assets/delivery-flow.gif)

- **1 · Developer pushes code** to the `Chatly-Messaging` GitHub repository.
- **2 · Application CI** checks source, dependencies, syntax and frontend build.
- **3 · Application CD** builds the Docker image and publishes `chatly-ecr-repo:latest` to Amazon ECR.
- **4 · Deployment CI** authenticates to ECR, selects a recent image digest and pulls it onto the Kubernetes Jenkins agent.
- **5 · Deployment CD** tests the container, checks `/health`, configures image-pull credentials and updates the Kubernetes Deployment.
- **6 · Kubernetes** performs a rolling update, verifies service endpoints and checks host access.
- **7 · End user** opens Chatly through the EC2 host port mapping and sends messages using Socket.IO.

> **Integration note:** The four Jenkinsfiles describe individual jobs; their cross-job handoffs are **not all explicitly defined in code**. Configure success-only downstream triggers in Jenkins before describing the whole chain as automatically orchestrated. The application CD job reclones `main`; pinning the tested commit and passing the image digest between jobs are recommended next steps.

## 🔄 Pipeline responsibilities

| Workflow | Main stages | Source |
|---|---|---|
| **Application CI** | Git checkout → environment and AWS checks → `npm ci` → optional tests → frontend build | [Jenkinsfile](https://github.com/Engg-Sayed-Abdul-Qayum/Chatly-Messaging/blob/main/Jenkins/CI/Jenkinsfile) |
| **Application CD** | Clone → Dockerfile check → image build → ECR login → tag, push and verify | [Jenkinsfile](https://github.com/Engg-Sayed-Abdul-Qayum/Chatly-Messaging/blob/main/Jenkins/CD/Jenkinsfile) |
| **Deployment CI** | Agent checks → Docker/AWS validation → latest ECR digest → Docker pull | [Jenkinsfile](https://github.com/Engg-Sayed-Abdul-Qayum/Chatly-Deployment/blob/main/Jenkins/CI/Jenkinsfile) |
| **Deployment CD** | Container smoke test → secret refresh → rollout → endpoints/health checks → conditional rollback | [Jenkinsfile](https://github.com/Engg-Sayed-Abdul-Qayum/Chatly-Deployment/blob/main/Jenkins/CD/Jenkinsfile) |

## 🌐 What happens when a user opens Chatly?

```mermaid
flowchart LR
    A[Browser / user] --> B[EC2 host :9090]
    B --> C[kind control plane mapping]
    C --> D[NodePort :30090]
    D --> E[chatly-service :80]
    E --> F[Chatly pods :4000]
    F <-->|Socket.IO| G[Other connected users]
```

- **Cluster:** One kind control-plane and two worker nodes (from the cluster YAML).
- **Namespace:** `chatly-development` · **Deployment:** `chatly-deployment` · **Replicas:** 3.
- **Networking:** EC2 `9090` → kind `30090` → Service `80` → container `4000`.
- **Health:** Startup, readiness and liveness probes call `/health`.
- **Availability:** RollingUpdate with `maxSurge: 1` and `maxUnavailable: 0`.
- **Messaging:** Socket.IO forwards messages and presence events; client-side state persists in browser storage.

## 🧱 AWS infrastructure foundation

```mermaid
flowchart TD
    T[Terraform root module] --> V[VPC + public/private subnets]
    T --> E[EC2 instances / Jenkins & kind host]
    T --> I[IAM instance profile]
    T --> R[Amazon ECR repository]
    T --> S[S3 resources / Terraform backend configuration]
    V --> E
    I --> E
    R -. container image .-> E
```

- **Terraform:** Provisions AWS components; does **not** itself deploy application pods.
- **Server scripts:** Install or configure tools such as Docker, Jenkins, AWS CLI, Node.js, kind and kubectl.
- **Image registry:** Amazon ECR holds the Docker image for deployment.
- **Separate concern:** Kubernetes manifests and Jenkins deployment jobs live in `Chatly-Deployment`.

## 🧪 Delivery validation and recovery

- **Before deployment:** Container image is inspected, run temporarily and tested through `/health`.
- **During deployment:** CD refreshes `ecr-secret`, patches the image and waits for the rollout.
- **After deployment:** Service endpoints, in-cluster health and EC2 host access are checked.
- **On failure:** CD attempts rollback only when a different, previously healthy digest-pinned image was captured.
- **Caution:** Automated functional tests are optional in the application CI; a successful build is not proof of complete test coverage.

## 🧭 Improvements before production

- [ ] Configure and verify all **success-only Jenkins downstream triggers**.
- [ ] Pass the **exact commit/image digest** between stages; avoid relying on mutable `latest` alone.
- [ ] Confirm kind cluster naming/context consistently and validate all external network access.
- [ ] Harden Terraform security groups, setup scripts and credentials handling.
- [ ] Add mandatory unit/integration tests, monitoring and durable messaging storage.

> **Scope:** This is a DevOps learning and portfolio system—not a claim of production-grade Chatly. The application has no production identity/authentication or durable database. The diagrams illustrate repository-defined architecture and intended integration, not independently verified live infrastructure.

## 💼 Interview-ready project summary

> **Chatly End-to-End DevOps:** Designed a three-repository project separating application development, Terraform-based AWS infrastructure and Kubernetes delivery. Implemented Jenkins workflows for code checks, Docker image publishing to Amazon ECR, image validation and rolling deployments to a multi-node kind cluster on EC2. Added readiness/liveness probes, service checks and conditional image rollback. Cross-job orchestration and production hardening remain configuration and improvement areas.

## 🔗 Explore the complete project

- **Application repository:** [Chatly-Messaging](https://github.com/Engg-Sayed-Abdul-Qayum/Chatly-Messaging)
- **Terraform infrastructure:** [Chatly-Infra](https://github.com/Engg-Sayed-Abdul-Qayum/Chatly-Infra)
- **Kubernetes delivery:** [Chatly-Deployment](https://github.com/Engg-Sayed-Abdul-Qayum/Chatly-Deployment)

---

## 📁 Repository structure

```text
Chatly-DevOps-End-to-End/
├── README.md                          # Portfolio entry point
└── docs/
    └── assets/
        ├── chatly-platform-hero-4k.jpg       # Project banner
        ├── three-repository-architecture-4k.png  # Multi-repository architecture
        ├── delivery-flow.gif                  # Fixed-frame animated journey
        └── delivery-flow-preview.png          # Static fallback
```

*Learn. Automate. Improve. Repeat. 🚀*

---

## 👨‍💻 Author

**Engg. Sayed Abdul Qayum** · **DevOps Engineer | CI/CD | AWS | Docker | Kubernetes | Terraform**

Focused on automation, cloud infrastructure and reliable software delivery.

<p align="left">
  <a href="https://www.linkedin.com/in/sayed-abdul-qayum/"><img src="https://cdn-icons-png.flaticon.com/512/145/145807.png" width="38" height="38" alt="LinkedIn"/></a>&nbsp;&nbsp;
  <a href="https://github.com/Engg-Sayed-Abdul-Qayum"><img src="https://cdn-icons-png.flaticon.com/512/733/733553.png" width="38" height="38" alt="GitHub"/></a>&nbsp;&nbsp;
  <a href="https://mail.google.com/mail/?view=cm&fs=1&to=Engg.syedabdulqayum@gmail.com"><img src="https://cdn-icons-png.flaticon.com/512/5968/5968534.png" width="38" height="38" alt="Gmail"/></a>
</p>


