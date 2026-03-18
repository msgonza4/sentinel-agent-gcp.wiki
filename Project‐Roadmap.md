**📅 Project Roadmap**

Following the successful completion of Phase 1, the UIW Sentinel Agent project will proceed according to the following timeline.

**Phase 2: Autonomous AI Agent Development (Current Focus)**

Following professor feedback, we are pivoting from manual script-coding to an Agentic Framework to optimize development time and system intelligence.

* Orchestration with Vertex AI: We will utilize Vertex AI as the primary platform to host our security agent.

* Model Selection: Integration of Cloud Opus 4.6 (via Vertex AI) as the "Reasoning Engine" for identifying suspicious sentiment and security threats.

* Spec-Driven Development: We will define a formal System Specification (Spec) for the agent to follow. This ensures the model remains anchored to our security goals and prevents Model Drift (where AI performance degrades over time).

* Agent Autonomy: Instead of simple prompting, the "Sentinel" will be configured as an autonomous agent capable of utilizing GCP tools to analyze data and flag risks without manual intervention.


**Phase 3: Deployment & Integration**

* Deploy the Python agent to Cloud Run.

* Connect the agent to Cloud Firestore for result persistence.

* Finalize the "loosely coupled" communication via Pub/Sub.


**Phase 4: Verification & Final Audit**

* Execute end-to-end system testing.

* Perform a final Security Audit of IAM roles.

* Prepare the final project presentation and documentation.