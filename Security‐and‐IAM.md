**🔐 Security & Identity: The "Handshake"**

The most critical security feature of the UIW Sentinel Agent is the elimination of static service account keys through a Keyless Architecture.

**1. Workload Identity Federation (The Handshake)**

Instead of storing high-risk, long-lived JSON keys in GitHub Secrets, we implemented Workload Identity Federation. This allows GitHub Actions to request short-lived, identity-based access tokens directly from Google Cloud via OpenID Connect (OIDC).

Technical Configuration:

* Workload Identity Pool: github-pool

* OIDC Provider: github-provider

* Identity Mapping: Access is strictly restricted via an attribute condition. Only the msgonza4/sentinel-agent-gcp repository is authorized to exchange tokens and assume the sentinel-bot identity.

**2. Least Privilege Principle (RBAC Hardening)**

The sentinel-bot service account is strictly limited to specific Role-Based Access Control (RBAC) roles. This minimizes the "blast radius" in the event of a repository compromise.

Current Permissions:

* Deployment: roles/run.admin & roles/iam.serviceAccountUser (For serverless orchestration).

* AI Orchestration (New): roles/aiplatform.user (Allows the agent to utilize Cloud Opus 4.6 without administrative overhead).

* Data Persistence: roles/datastore.user (For secure Firestore CRUD operations).

**3. Model Integrity & Drift Defense**

Per professor feedback regarding Spec-Driven Development, our security model now includes Integrity Monitoring:

* The System Spec: A locked configuration file that defines the "Source of Truth" for the agent's behavior.

* Drift Prevention: By using the Vertex AI Model Registry, we ensure that the model’s reasoning remains within the security parameters defined in the Spec, preventing unauthorized "logic drift" or malicious prompt injections.



Phase 2 Validation: Least Privilege Verification
On 4/1/2026, the team transitioned from the roles/editor primitive to granular RBAC roles. A connectivity test was executed via GitHub Actions to verify that the sentinel-bot identity could successfully authenticate and interact with the Vertex AI Platform under the restricted roles/aiplatform.user scope.
Result: SUCCESS. Handshake maintained; Attack surface reduced.