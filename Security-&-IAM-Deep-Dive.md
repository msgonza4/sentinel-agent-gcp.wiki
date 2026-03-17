🔐 Security & Identity: The "Handshake"
The most critical security feature of the UIW Sentinel Agent is the elimination of static service account keys.


**Workload Identity Federation**

   Instead of storing high-risk JSON keys in GitHub Secrets, we implemented Workload Identity Federation. This allows GitHub Actions to request short-lived access tokens directly from Google Cloud.

**Technical Configuration:**

* Pool: github-pool

* Provider: github-provider (OIDC)

* Identity Mapping: We restricted access so that only the msgonza4/sentinel-agent-gcp repository can assume the sentinel-bot identity.



**Least Privilege Principle**

   The sentinel-bot service account is strictly limited to the roles necessary for deployment and AI processing, reducing the blast radius in the event of a repository compromise.