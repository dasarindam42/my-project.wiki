# Core Components

![Omnistore Core Components](images/page_1_img_3.jpeg)

## Infrastructure
- **GKE Cluster** (Multi-zone in `europe-west2`)
- **Cloud SQL (Postgres)**
- **Cloud Filestore** – Retailer feeds, enterprise data
- **Cloud Memorystore (Redis)** – Cache for Item, Price, Promotions
- **Cloud Functions** – Housekeeping tasks and automation
- **Cloud Storage** – Static content, batch data transfer
- **Cloud Pub/Sub** – Messaging and log streaming
- **Cloud DNS & Firewall Rules** – Service discovery and security

## Application Components
- **POS UI / Back Office UI**  
- **Digital Colleague** (API access + basket management)  
- **SymDs Services** (data sync with store)  
- **JMR Component, Payment Services, Ecrebo Services**
