🏢 GCP Service Inventory
Per the CIS 4355 Project Guide, we have identified at least 9 services (with over 30 enabled in total) that power our architecture.

**IaaS Foundations (Underpinning our PaaS)**

Even though we utilize serverless tools like Cloud Run, the following Infrastructure-as-a-Service (IaaS) components are managed by Google on our behalf:

* Compute Engine: Provides the raw virtual machine resources for our container execution.

* VPC Networking: Manages the secure internal communication and load balancing.

* Cloud Storage: Provides the persistent object storage layer.



**Primary Project Services**

* AI: Cloud Natural Language API (Sentiment Analysis)

* Compute: Cloud Run (Serverless Agent)

* Database: Cloud Firestore (NoSQL Storage)

* CI/CD: Cloud Build & Artifact Registry

* Identity: Workload Identity Federation (IAM)

* Messaging: Pub/Sub (Asynchronous communication)