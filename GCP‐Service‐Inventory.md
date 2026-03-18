**🏢 GCP Service Inventory**

Per the CIS 4355 Project Guide, we have identified 30+ enabled services that power the Sentinel Agent architecture. Below are the core components categorized by their service models.

**1. IaaS Foundations (Underpinning our PaaS)**

Even though we utilize serverless tools like Cloud Run, the following Infrastructure-as-a-Service (IaaS) components are the physical managed layer of our environment:

* Compute Engine: Provides the raw virtual machine resources for our container and AI execution.

* VPC Networking: Manages secure internal communication, firewalls, and load balancing.

* Cloud Storage: Provides the persistent object storage layer for deployment artifacts.

**2. Primary Project Services (PaaS & Serverless)**

* Compute: Cloud Run (Serverless environment for the Sentinel Agent).

* Database: Cloud Firestore (NoSQL Document Storage for real-time findings).

* CI/CD: Cloud Build & Artifact Registry (Automated pipeline from GitHub).

* Messaging: Pub/Sub (Facilitates "loosely coupled" asynchronous communication).

* Identity: Workload Identity Federation (Keyless OIDC "Handshake" for security).

**3. Agentic AI Layer (Vertex AI Ecosystem)**

Following professor guidance, the "Intelligence" layer has been upgraded from basic APIs to a professional Agentic Framework:

* Vertex AI Platform (aiplatform.googleapis.com): The central hub for our autonomous workflow and model management.

* Cloud Opus 4.6 (Model): The high-reasoning LLM used as the "Brain" for threat detection.

* Vertex AI Agent Builder: Orchestrates the autonomous behavior of the Sentinel without manual scripting.

* Vertex AI Model Registry: Used to version our "System Spec" and monitor the model for Drift.