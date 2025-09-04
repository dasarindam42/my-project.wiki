# Security

![Identity & Federation](images/page_1_img_10.png)

## Authentication & Identity
- **Active Directory (On-Prem)** remains the primary identity provider.
- **Google Cloud Identity** can act as a **federated provider** for GCP workloads.
- Integration with **Azure AD** for oAuth tokens.

## Access Control
- **Cloud IAM** → Role-based access control
- **Secrets Manager** → Secure API keys and credentials
- **KMS (Key Management Service)** → Data encryption

## Network Security
- **Firewall Rules** at cluster and VPC level
- **Private Endpoints** for secure API access
- **TLS + mTLS** for service-to-service communication
