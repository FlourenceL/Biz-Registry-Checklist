# 📋 Business Name Registration Application

A full-stack web application for registering, managing, and tracking business name registrations. Built with **ASP.NET MVC** and **ASP.NET Web API**, backed by **Azure SQL Server** and **Azure Blob Storage**, and deployed to **Azure App Services** with **CI/CD pipelines** via **Azure DevOps**.

---

## 📌 Table of Contents

- [Tech Stack](#-tech-stack)
- [Architecture Overview](#-architecture-overview)
- [Features](#-features)
- [User Input Fields](#-user-input-fields)
- [Project Structure](#-project-structure)
- [Prerequisites](#-prerequisites)
- [Setup & Configuration](#-setup--configuration)
- [Deployment](#-deployment)
- [CI/CD Pipeline](#-cicd-pipeline)
- [Project Completion Checklist](#-project-completion-checklist)
- [Optional Features](#-optional-features)
- [Contributors](#-contributors)
- [License](#-license)

---

## 🛠 Tech Stack

| Layer             | Technology                          |
|-------------------|-------------------------------------|
| Frontend          | ASP.NET MVC (Razor Views)           |
| Backend API       | ASP.NET Web API                     |
| Database          | Azure SQL Server                    |
| File Storage      | Azure Blob Storage                  |
| Hosting           | Azure App Service                   |
| Secrets Manager   | Azure Key Vault                     |
| Data Access       | Entity Framework / ADO.NET          |
| Authentication    | ASP.NET Identity                    |
| Caching           | In-Memory / Distributed Cache       |
| CI/CD             | Azure DevOps Pipelines              |

---

## 🏗 Architecture Overview

```
┌──────────────────┐         HTTP Calls         ┌──────────────────────┐
│                  │ ───────────────────────────▶│                      │
│   ASP.NET MVC    │                             │   ASP.NET Web API    │
│   (Frontend)     │ ◀─────────────────────────  │   (Backend)          │
│                  │         JSON Responses       │                      │
└──────────────────┘                             └──────────┬───────────┘
        │                                                   │
        │                                          ┌────────┴────────┐
        │                                          │                 │
        ▼                                          ▼                 ▼
 Azure App Service                          Azure SQL Server   Azure Blob Storage
                                            (Data Storage)     (Image Uploads)
        │
        ▼
 Azure Key Vault
 (Connection Strings & Secrets)
```

- **ASP.NET MVC** serves the UI and calls the Web API for all data operations.
- **ASP.NET Web API** handles business logic, data retrieval, and manipulation.
- **Azure SQL Server** stores all registration records.
- **Azure Blob Storage** stores uploaded applicant pictures.
- **Azure Key Vault** securely stores connection strings and secrets.

---

## ✨ Features

### Core Features
- ✅ **List** — Home page displays all business name registration records
- ✅ **Add** — Create a new business name registration
- ✅ **Edit** — Update an existing registration record
- ✅ **Delete** — Remove a registration record

### Layout & UI
- ✅ **Master Page** applied to all pages (`_Layout.cshtml`)
  - **Header**: Logo + Navigation Menu
  - **Body**: Page-specific content
  - **Footer**: Copyright information

### Authentication & Authorization
- ✅ User Registration page
- ✅ Login page
- ✅ Protected routes — unauthenticated users are redirected to Login

### Validation
- ✅ Client-side validation (jQuery / Unobtrusive Validation)
- ✅ Server-side validation (Data Annotations / FluentValidation)
- ✅ API-level validation with proper HTTP error responses

### Error Handling
- ✅ Global exception handler configured
- ✅ Custom Error page — exceptions redirect here instead of crashing

### Caching
- ✅ MVC caching (e.g., `[ResponseCache]`, `IMemoryCache`)
- ✅ Web API caching (e.g., `IMemoryCache`, `IDistributedCache`)
- ✅ Cache invalidation on Create/Update/Delete

### Data Access
- ✅ Entity Framework or ADO.NET
- ✅ Stored Procedures (optional)

---

## 📝 User Input Fields

### 1. Type of Registration
| Field                | Control Type     | Notes                                   |
|----------------------|------------------|-----------------------------------------|
| Registration Type    | Radio Buttons    | **New** / **Renewal**                   |
| Certification Number | Textbox          | Shown only if **Renewal** is selected   |
| Date Registered      | Date Picker      | Shown only if **Renewal** is selected   |

### 2. Tax Identification Number
| Field       | Control Type  | Notes                                 |
|-------------|---------------|---------------------------------------|
| TIN Option  | Radio Buttons | **With TIN** / **Without TIN**        |
| Owner's TIN | Textbox       | Shown only if **With TIN** is selected|

### 3. Owner's Information
| Field              | Control Type         |
|--------------------|----------------------|
| Last Name          | Textbox              |
| First Name         | Textbox              |
| Middle Name        | Textbox              |
| Applicant's Picture| File Upload (→ Azure Blob Storage) |
| Date of Birth      | Calendar / Date Picker |
| Place of Birth     | Textbox              |
| Civil Status       | Radio Buttons / Dropdown (Single, Married, Widow/er, Legally Separated, Annulled) |
| Complete Address   | Textarea             |
| Telephone Number   | Textbox              |
| Mobile Number      | Textbox              |
| Email Address      | Email Input          |
| Citizenship        | Dropdown List        |

### 4. Business Name Territorial Scope
| Field            | Control Type  | Options                                      |
|------------------|---------------|----------------------------------------------|
| Territorial Scope| Radio Buttons | Barangay, City/Municipality, Regional, National |

### 5. Proposed Business Name
| Field                  | Control Type |
|------------------------|--------------|
| Proposed Name Option 1 | Textbox      |
| Proposed Name Option 2 | Textbox      |
| Proposed Name Option 3 | Textbox      |

### 6. Business Details
| Field              | Control Type          |
|--------------------|-----------------------|
| Complete Address   | Textarea              |
| Province           | Textbox / Dropdown    |
| Municipality/City  | Textbox / Dropdown    |
| Barangay           | Textbox / Dropdown    |
| Region             | Dropdown List         |
| Landline Number    | Textbox               |
| Mobile Number      | Textbox               |

### 7. Philippine Standard Industrial Classification
| Field                  | Control Type  | Options                                                              |
|------------------------|---------------|----------------------------------------------------------------------|
| Main Business Activity | Radio Buttons | Manufacturer/Producer, Wholesaler, Service, Importer, Retailer, Exporter |

### 8. Partner Agencies (Core Agencies Registration)
| Field     | Control Type |
|-----------|--------------|
| PhilHealth| Checkbox     |
| SSS       | Checkbox     |
| Pag-IBIG  | Checkbox     |

---

## 📁 Project Structure

```
Solution/
├── BusinessNameRegistration.MVC/          # ASP.NET MVC Project (Frontend)
│   ├── Controllers/                       # MVC Controllers
│   ├── Views/
│   │   ├── Shared/
│   │   │   ├── _Layout.cshtml             # Master Page (Header, Body, Footer)
│   │   │   └── Error.cshtml               # Custom Error Page
│   │   ├── Home/
│   │   │   └── Index.cshtml               # List Page
│   │   ├── Registration/
│   │   │   ├── Create.cshtml              # Add Page
│   │   │   ├── Edit.cshtml                # Edit Page
│   │   │   └── Delete.cshtml              # Delete Confirmation Page
│   │   └── Account/
│   │       ├── Login.cshtml               # Login Page
│   │       └── Register.cshtml            # Registration Page
│   ├── Models/                            # View Models
│   ├── Services/                          # HTTP Client Services (API calls)
│   ├── wwwroot/                           # Static files (CSS, JS, images, logo)
│   └── appsettings.json                   # Configuration (API base URL, etc.)
│
├── BusinessNameRegistration.API/          # ASP.NET Web API Project (Backend)
│   ├── Controllers/                       # API Controllers
│   ├── Models/                            # Data Models / Entities
│   ├── Data/                              # DbContext / ADO.NET Data Access
│   ├── Services/                          # Business Logic & Blob Storage Service
│   ├── StoredProcedures/                  # SQL scripts for stored procedures (optional)
│   └── appsettings.json                   # Configuration (Key Vault references)
│
├── azure-pipelines-mvc.yml                # CI/CD Pipeline for MVC
├── azure-pipelines-api.yml                # CI/CD Pipeline for Web API
└── README.md                              # This file
```

---

## 📋 Prerequisites

- [.NET SDK](https://dotnet.microsoft.com/download) (version 6.0 or later)
- [Visual Studio 2022](https://visualstudio.microsoft.com/) or VS Code
- An active **Azure Subscription** with the following resources provisioned:
  - Azure SQL Server + Database
  - Azure Blob Storage Account + Container
  - Azure App Service (x2 — one for MVC, one for API)
  - Azure Key Vault
  - Azure DevOps Organization + Project

---

## ⚙ Setup & Configuration

### 1. Clone the Repository
```bash
git clone https://dev.azure.com/<your-org>/<your-project>/_git/<your-repo>
cd <your-repo>
```

### 2. Azure SQL Database
- Run the database migration or SQL scripts to create the required tables.
- If using stored procedures, execute the scripts in `StoredProcedures/`.

### 3. Azure Blob Storage
- Create a container (e.g., `applicant-photos`) in your storage account.
- Set the access level as needed (Private recommended + SAS tokens).

### 4. Azure Key Vault
- Store the following secrets in Key Vault:
  | Secret Name            | Description                              |
  |------------------------|------------------------------------------|
  | `SqlConnectionString`  | Azure SQL Database connection string     |
  | `BlobStorageConnection`| Azure Blob Storage connection string     |
- Enable **Managed Identity** on both App Services and grant them `Get` & `List` permissions on Key Vault secrets.

### 5. App Configuration
- Update `appsettings.json` in both projects to reference Key Vault:
  ```json
  {
    "KeyVault": {
      "VaultUri": "https://<your-keyvault-name>.vault.azure.net/"
    }
  }
  ```
- Set the API base URL in the MVC project's configuration:
  ```json
  {
    "ApiSettings": {
      "BaseUrl": "https://<your-api-app>.azurewebsites.net/api"
    }
  }
  ```

### 6. Run Locally
```bash
# Start the Web API
cd BusinessNameRegistration.API
dotnet run

# In a separate terminal, start the MVC app
cd BusinessNameRegistration.MVC
dotnet run
```

---

## 🚀 Deployment

### Publishing to Azure App Service

**Option A — Visual Studio**
1. Right-click the project → **Publish**
2. Select **Azure** → **Azure App Service**
3. Choose or create the target App Service
4. Click **Publish**

**Option B — Azure CLI**
```bash
# Build and publish the API
cd BusinessNameRegistration.API
dotnet publish -c Release -o ./publish
az webapp deploy --resource-group <rg> --name <api-app-name> --src-path ./publish

# Build and publish the MVC app
cd BusinessNameRegistration.MVC
dotnet publish -c Release -o ./publish
az webapp deploy --resource-group <rg> --name <mvc-app-name> --src-path ./publish
```

### Post-Deployment Checklist
- [ ] Verify both apps are accessible via their Azure URLs
- [ ] Confirm HTTPS is enforced
- [ ] Confirm App Service → Configuration has correct environment variables
- [ ] Confirm Managed Identity has access to Key Vault

---

## 🔄 CI/CD Pipeline

CI/CD is configured via **Azure DevOps Pipelines**.

### Build Pipeline (CI)
- Triggered on push/PR to `main` branch
- Steps:
  1. Restore NuGet packages
  2. Build the solution
  3. Run unit tests (if applicable)
  4. Publish build artifacts

### Release Pipeline (CD)
- Triggered after a successful build
- Deploys build artifacts to Azure App Service:
  - MVC App → `<mvc-app-name>.azurewebsites.net`
  - Web API → `<api-app-name>.azurewebsites.net`

### Verify
- Push a code change → confirm auto-build → confirm auto-deploy → verify changes on live site.

---

## ✅ Project Completion Checklist

Use this checklist to verify all requirements are met before final submission.

### MVC ↔ Web API Integration
- [ ] All data retrieval in MVC goes through Web API endpoint calls
- [ ] All data manipulation (Create, Update, Delete) goes through Web API endpoint calls
- [ ] API base URL is configurable (not hardcoded)
- [ ] `HttpClient` properly set up (e.g., `IHttpClientFactory`)
- [ ] API responses are properly deserialized and error-handled in MVC controllers

### CRUD Features
- [ ] **Home / List** page displays all records
- [ ] **Add** page creates a new record
- [ ] **Edit** page loads and saves existing records
- [ ] **Delete** page removes a record
- [ ] Redirects back to list after Add/Edit/Delete
- [ ] No orphaned data (e.g., blob images cleaned up on delete)

### User Input Fields
- [ ] Section 1 — Type of Registration (radio buttons + conditional fields)
- [ ] Section 2 — Tax Identification Number (radio buttons + conditional TIN field)
- [ ] Section 3 — Owner's Information (all fields + file upload to Blob Storage)
- [ ] Section 4 — Territorial Scope (radio buttons)
- [ ] Section 5 — Proposed Business Name (3 textboxes)
- [ ] Section 6 — Business Details (all fields)
- [ ] Section 7 — PSIC Main Business Activity (radio buttons)
- [ ] Section 8 — Partner Agencies (checkboxes: PhilHealth, SSS, Pag-IBIG)

### Input Validation
- [ ] Client-side validation present
- [ ] Server-side validation present
- [ ] API-level validation returns proper `400 Bad Request`
- [ ] Required fields enforced
- [ ] Email format validated
- [ ] Phone/mobile number format validated
- [ ] Date of Birth is valid and not in the future
- [ ] File upload validates image type and size
- [ ] Validation error messages are user-friendly

### Authentication & Authorization
- [ ] User Registration page works
- [ ] Login page works
- [ ] Passwords are hashed
- [ ] Unauthenticated users redirected to Login
- [ ] Logout functionality works
- [ ] `[Authorize]` attribute on protected controllers/actions
- [ ] Web API endpoints are secured
- [ ] MVC passes auth token/cookie when calling API

### Master Page / Layout
- [ ] `_Layout.cshtml` applied to all pages
- [ ] Header contains logo + navigation menu
- [ ] Footer contains copyright information
- [ ] Layout is consistent across all pages

### Error Handling
- [ ] Global exception handler configured
- [ ] Custom Error page exists
- [ ] Unhandled exceptions redirect to error page
- [ ] Web API returns proper HTTP error codes (`400`, `404`, `500`)
- [ ] MVC gracefully handles API failures

### Azure Blob Storage
- [ ] Applicant picture uploads to Azure Blob Storage
- [ ] Blob URL/reference stored in database
- [ ] Images display correctly on Edit/Detail views
- [ ] Blob cleanup on record deletion
- [ ] Container access level is appropriate

### Azure SQL Server
- [ ] Database hosted on Azure SQL
- [ ] Tables properly structured for all form fields
- [ ] Entity Framework or ADO.NET used for data access
- [ ] Stored procedures created and called (optional)
- [ ] Connection string is NOT hardcoded

### Azure Key Vault
- [ ] Connection string stored in Key Vault
- [ ] Both apps retrieve secrets from Key Vault at runtime
- [ ] Managed Identity configured for App Services
- [ ] No secrets committed to source control

### Caching
- [ ] MVC caching implemented
- [ ] Web API caching implemented
- [ ] Cache invalidated after Add/Edit/Delete
- [ ] No stale data served after changes

### Azure App Service Deployment
- [ ] MVC app published and accessible
- [ ] Web API app published and accessible
- [ ] App settings configured in Azure portal
- [ ] HTTPS enforced

### CI/CD Pipeline (Azure DevOps)
- [ ] Source code in Azure DevOps repo
- [ ] Build pipeline (CI) triggers on commit/PR
- [ ] Build restores packages, compiles, and publishes artifacts
- [ ] Release pipeline (CD) deploys to App Service
- [ ] End-to-end pipeline runs without errors
- [ ] Code change → auto-build → auto-deploy → reflects on live site

### Final Sanity Checks
- [ ] Full walkthrough: Register → Login → Add → View → Edit → Delete → Logout
- [ ] Test with invalid inputs
- [ ] Test with unauthenticated user
- [ ] Test image upload with various file sizes/types
- [ ] Check browser console for JavaScript errors
- [ ] Check application logs for unhandled exceptions
- [ ] Test on at least 2 browsers (Edge + Chrome)
- [ ] Confirm live Azure URL works

---

## 🌟 Optional Features

- [ ] Sorting on the list page (by name, date, etc.)
- [ ] Search functionality on the list page
- [ ] Pagination on the list page

---

## 👥 Contributors

| Name | Role |
|------|------|
|      |      |
|      |      |
|      |      |

---

## 📄 License

This project is developed for academic/training purposes.

---

> **Last Updated:** May 2026
