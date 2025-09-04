# Networking

## Connectivity
- **Cloud Interconnect (5Gbps)** connects Kingfisher DC with GCP.
- **Ingress Controller** handles **internal API traffic**.
- **Tyk API Gateway** exposes **external APIs** to Scan & Go app.
- **Hybrid access** allows Digital Colleague and POS systems to reuse existing connectivity.

## Traffic Management
- **Envoy + Istio** → Routing, east-west traffic control
- **mTLS** → Secure communication between services
- **Blue-Green & Canary Deployments** supported
- **Outlier Detection** for failing services

## Architecture Diagrams
### Omnistore Microservices Deployment (GCP + On-Prem)
![Microservices Deployment](images/page_1_img_4.png)

### Omnistore Monolithic Services Network (Datacenter + Store)
![Monolithic Services](images/page_1_img_5.png)

### Omnistore Microservices Network (GCP + Store)
![Microservices Network](images/page_1_img_6.png)

## Assumptions
- Existing Kingfisher DC is reused for authentication and integration.
- Tyk API Gateway handles **DDoS protection, orchestration, proxy, and caching**.
