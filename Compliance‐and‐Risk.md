**⚖️ Compliance & Risk Management (NIST RMF)**

We have mapped our Phase 1 progress and Phase 2 strategy to the NIST Risk Management Framework (RMF) to ensure academic and professional compliance.

**1. Categorize (Step 1)**

We identified the Sentinel Agent as a "Moderate" impact system. While it primarily processes public/private sentiment data, its role as a security "Sentinel" requires high integrity to ensure no malicious threats are missed during analysis.

**2. Select & Implement (Steps 2 & 3)**

We have selected and implemented the following security controls:

* Identity Management (AC-2): Utilizing Workload Identity Federation to eliminate static credentials (the "Handshake").

* Least Privilege (AC-6): Hardening the sentinel-bot service account to only access Vertex AI and Firestore resources.

* System Specification (SA-17): Implementing Spec-Driven Development to create a baseline for "Normal" AI behavior.

**3. Assess (Step 4)**

The effectiveness of these controls is assessed through:

* The "Handshake" Test: Verified by a successful OIDC token exchange between GitHub and GCP.

* Green Build Status: Automated CI/CD validation in GitHub Actions.

**4. Monitor (Step 6) - New Focus for Phase 2**

Following professor feedback, we are implementing a Continuous Monitoring strategy to prevent Model Drift:

* Drift Detection: We will use the Vertex AI Model Registry to compare real-time agent outputs against our original "System Spec."

* Automated Auditing: Any deviation (drift) from the security specification will be logged in Cloud Logging for immediate review.


Phase 2: Spec-Driven Integrity (NIST SA-17)
To ensure the Sentinel Agent operates within its intended security boundary, we have implemented a System Specification. This spec serves as the "Ground Truth" for auditing.

Integrity Check: If the Agent's reasoning output contradicts the Prohibited Actions in the Spec, it is logged as a Security Regression.

Drift Monitoring: We will periodically run "Test Phishing Sets" through the agent and compare the threat_score against the Spec to ensure consistency over time.
