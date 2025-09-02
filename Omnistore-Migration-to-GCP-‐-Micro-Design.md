# 🏗️ Omnistore Microservices Deployment Architecture  
### [Hybrid Model: GCP + On-Premise]

This document outlines the hybrid deployment architecture of the Omnistore microservices system, supporting both in-store and cloud-based environments.

![Omnistore Deployment Architecture](https://github.com/yourusername/your-repo-name/raw/main/diagrams/omnistore-architecture.png)

---

## 🧭 Overview

This architecture enables a robust, scalable, and secure microservices-based retail environment across on-premise stores and Google Cloud Platform (GCP). It uses Apache Tomcat to deploy microservices as WAR files and PostgreSQL with schema-level separation.

---

## 🏬 On-Premise (Store-Level) Components

| Component | Description |
|----------|-------------|
| **POS Terminal** | UI interface for sales and checkout |
| **Apache Tomcat (Store)** | Hosts multiple WAR-based microservices |
| **SymmetricDS** | Handles real-time data synchronization with cloud |
| **PostgreSQL (Local)** | Contains 10 schemas, each simulating a microservice DB |
| **Node.js Server** | Backend for POS or admin functions |
| **Active Directory (LDAP)** | Centralized identity and authentication |
| **Digital Colleague / Scan & Go** | Handheld devices or kiosks for self-checkout or assistance |
| **Payment Services** | Local payment integrations via devices and POS |

> 🟢 **Note:** Symmetric DS is deployed as a WAR inside Tomcat for ease of distribution.

---

## ☁️ GCP Components

| Component | Description |
|----------|-------------|
| **Apache Tomcat (GCP)** | Mirrors store microservices in the cloud |
| **PostgreSQL (Cloud)** | Centralized, cloud-hosted relational database |
| **TYK API Gateway** | Handles API security, caching, throttling, and monitoring |
| **Cloud Connect** | Secure link between GCP and on-prem |
| **Kingfisher DC** | Private data center assumed for partial workloads |
| **Ecrebo / Verifone** | Third-party integrations (e.g., payments, loyalty) |

> 🟢 **GCP services are exposed via two endpoint types:**
> - Internal: Store ↔ GCP communication  
> - External: Customer-facing APIs via TYK gateway

---

## 🔄 Data Synchronization

- **SymmetricDS** synchronizes store-side PostgreSQL data with the centralized cloud.
- The local DB uses **10 schemas** inside one instance to simulate DB-per-microservice.

---

## 🔐 Security and Connectivity

| Feature | Purpose |
|--------|---------|
| **TYK API Gateway** | Protects external APIs from DDoS, handles rate limits |
| **Active Directory** | Provides role-based access control (RBAC) |
| **Private Link (MPLS)** | Secure connection from store to Kingfisher DC |
| **Cloud Connect** | Secure channel to GCP services |
| **Public Internet** | Only used for specific exposed services (e.g., Scan & Go apps)

---

## 🧠 Key Design Decisions

- Microservices are packaged as **WAR** files and deployed on **Tomcat**.
- Store systems remain partially autonomous for offline support.
- GCP handles orchestration, monitoring, and analytics.
- API traffic is routed and secured through **TYK Gateway**.

---

## 📌 Interview Summary Snippet

> _“This architecture enables a hybrid cloud-store deployment for retail microservices. Stores host core POS services locally for performance and resilience, while GCP provides centralized data processing and orchestration. Services are exposed securely via TYK, with synchronization maintained through SymmetricDS. It’s a modern, secure, and scalable architecture tailored for real-world retail needs.”_

---

## 📁 Related Pages

- [Application Architecture in GCP](Application-Architecture)
- [Cloud Infrastructure / Resources](Cloud-Infrastructure)
- [Architecture Decisions](Architecture-Decisions)
- [Deployment View](Deployment-View)
