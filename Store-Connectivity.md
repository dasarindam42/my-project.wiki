# Store & Data Center Connectivity

## Digital Colleague
![Digital Colleague Flow](images/page_1_img_8.png)

- Connects via **Tyk API Gateway** to GCP Omnistore services.
- Uses **Azure AD** for authentication and oAuth tokens.
- Reuses existing **SAML + SAP + ATG integration**.

## POS & Store Servers
![POS & Store Connectivity](images/page_1_img_7.png)

- POS terminals connect to Omnistore services in GCP via ingress endpoints.
- Store servers synchronize **transactions and master data** with GCP.

## Active Directory
- **AD Synchronization** between Kingfisher DC and GCP.
- AD remains the **identity provider** for the ecosystem.
