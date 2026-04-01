**🛠️ Phase 1 Troubleshooting & Resolution Log**

This page documents the technical hurdles encountered during the Infrastructure phase and the logic used to resolve them. This serves as a "Lessons Learned" repository for the team.

**1. Workload Identity Provider "Invalid Argument"**

* The Error: ERROR: (gcloud.iam.workload-identity-pools.providers.create-oidc) INVALID_ARGUMENT

* The Cause: The initial command did not have a specific attribute condition, which is a security requirement to prevent unauthorized repositories from using the pool.

* The Fix: Added the --attribute-condition flag to specifically whitelist the msgonza4/sentinel-agent-gcp repository.


**2. Unknown Service Account Error**

* The Error: ERROR: (gcloud.iam.service-accounts.add-iam-policy-binding) NOT_FOUND: Unknown service account

* The Cause: Attempting to bind IAM roles to the sentinel-bot before the account was fully initialized in the Google Cloud global directory.

* The Fix: Manually verified project context with gcloud config set project and initialized the account creation via Cloud Shell prior to running the policy binding commands.


**3. GitHub Actions "Handshake" Failure**

* The Error: GitHub Action workflow failed on the auth step.

* The Cause: Mismatch between the Project Number and the Project ID in the .yml configuration.

* The Fix: Updated the deployment script to use the unique Project Number (330110560042) for the Workload Identity Provider string.


During Phase 1, we initially encountered a 'Merging Blocked' status due to Branch Protection Rules. While this is a critical security control for production environments (preventing unauthorized code injection), we temporarily adjusted the requirements to 'Zero Approvals' to accelerate our initial infrastructure build-out while maintaining the use of Pull Requests for version control.

Security Audit Observation: Phase 2 Initialization"

Issue: Service account sentinel-bot was found to have the roles/editor primitive role.

Risk: Excessive permissions (violation of Least Privilege) increased the project's attack surface.

Resolution: Performed IAM Hardening by stripping the Editor role and replacing it with granular roles: aiplatform.user, datastore.user, and run.admin. This aligns with NIST RMF control AC-6 (Least Privilege).


✅ Phase 2 Validation: Least Privilege Transition (Success)

Status: Completed verification of Keyless OIDC Handshake.

Hardening: Successfully removed roles/editor from sentinel-bot and replaced it with roles/aiplatform.user.

Test Result: GitHub Action phase2-iam-test.yml returned a Success status, confirming that the agent can perform AI reasoning under restricted permissions.

Compliance: This satisfies the principle of Least Privilege and validates our secure identity federation strategy.
