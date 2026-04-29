Component Breakdown (The Building Blocks)

A. Source Control & Trigger (GitHub): The "Source of Truth" where a "Push Event" to the repository triggers the CI/CD pipeline. This removes the need for human interaction to start the analysis. 

B. Orchestration (GitHub Actions): The Automation Engine that performs a Keyless OIDC Handshake via Workload Identity Federation. It builds the container image and deploys it to Google Cloud Run.  

C. Compute Layer (Google Cloud Run): The "Agent" Brain (Serverless). It operates statelessly, waking up only when an email is submitted to the API, and shutting down after saving the results. 

D. Intelligence Layer (Vertex AI / Gemini 2.5 Pro): The AI Reasoning engine. The Agent sends a Linguistic Analysis Request, and the AI returns a Threat Score ($Score \in [0, 1]$) and identifies specific threat vectors like "Urgency" or "Credential Harvesting".  

E. Storage Layer (Cloud Firestore): A NoSQL Database in Native Mode. The Agent acts as a bridge, writing the validated threat intelligence as a structured JSON document only after the analysis is complete

Architecture Principles Applied: 

Loosely Coupled: Because the system uses an API-first approach, the Cloud Run agent can still process data even if the storage or intelligence layers are undergoing maintenance, logging errors without crashing the entire pipeline.  

Observability & Guardrails: Guided by System Specification V1.0 (Zero-Trust Guardrails), every step generates a log entry in Google Cloud Logging. This allows us to trace a sample from the initial GitHub push until the final "flagged" or "clean" result is stored.  