# Bolt & Uber Fleet Integrations (Postman)

Structured Postman collections for integrating and validating:

- Bolt Fleet Integration API
- Uber Suppliers API

This repository demonstrates secure authentication handling, token management, automated request scripting, and structured endpoint validation using Postman.

---

## 📁 Repository Structure
bolt-uber-fleet-integrations/

├── postman_bolt_fleet_collection.json
├── postman_uber_suppliers_collection.json
├── Bolt ECO.postman_environment.json
├── Uber ECO.postman_environment.json
├── get_fleet_orders.sample.redacted.json
└── README.md


---

## 🔐 Authentication Flow

### Bolt Fleet API

Auth request:
`00 - Auth → 01 - Get Access Token (Client Credentials)`

- Token stored in environment as: `{{bolt_access_token}}`
- Automatic token refresh logic implemented at collection level
- Token expiry tracking using:
  - `bolt_token_expires_in`
  - `bolt_token_expires_at_ms`

All subsequent requests use:
Authorization: Bearer {{bolt_access_token}}


---

### Uber Suppliers API

Auth request:
`00 - Auth → Get Access Token (client_credentials)`

- Token stored as: `{{access_token}}`
- Used automatically in collection-level Bearer authentication

All requests use:

---

## 📡 Implemented Endpoints

### Bolt Fleet Integration API
- Get Companies
- Get Drivers
- Get Vehicles
- Get Fleet Orders

Includes:
- Dynamic timestamp generation
- Company ID auto-capture
- Token auto-refresh
- Pagination parameters

---

### Uber Suppliers API
- List Organizations
- Search Transactions

Includes:
- Automatic org_id storage
- Rolling time window logic (15-minute window cursor)
- Pagination via `pageToken`
- Time range filters

---

## 🧪 Example Response

A sanitized sample response for:

`Bolt → 40 - Orders → Get Fleet Orders`

File:
get_fleet_orders.sample.redacted.json


Sensitive data has been replaced with:

- "REDACTED"
- "XXXX"
- "ORDER-REF-XXXX"
- Masked phone numbers and UUIDs

No production data is exposed.

---

## ⚙️ Setup Instructions

1. Import both collection files into Postman:
   - `postman_bolt_fleet_collection.json`
   - `postman_uber_suppliers_collection.json`

2. Import environment files:
   - `Bolt ECO.postman_environment.json`
   - `Uber ECO.postman_environment.json`

3. Configure locally:
   - client_id
   - client_secret
   - base_url
   - scope

4. Run Auth requests first.

5. Execute required endpoints.

---

## 🔒 Security Practices

This repository does NOT contain:

- Real access tokens
- Client secrets
- API keys
- Production identifiers

All credentials must be configured locally inside Postman.

---

## 🚀 Key Features

- Environment-based credential management
- Automated token refresh logic (Bolt)
- Cursor-based pagination (Uber)
- Dynamic time window scripting
- Clean separation of collections
- Sanitized example response

---

## 🎯 Purpose

This project showcases real-world API integration workflows, authentication management, and structured endpoint validation for fleet and supplier systems using Postman.

---

## 📜 License

MIT License
