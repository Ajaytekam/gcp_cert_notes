
```toc

```


## GCP Resource Hierarchy

1. Organization:
     - The **top-level container** for all GCP resources.
     - Usually mapped to a company’s **domain** in Google Workspace or Cloud Identity (e.g., `example.com`).
     * You only have **one Org node** per domain.
     * Policies applied here **flow down to all folders, projects, and resources**.****
     * Example: `Org = company.com`
2. Folders:
	* ***Optional layer** used to group projects.
	* Can represent **business units, departments, or environments** (e.g., Finance, R&D, Prod, Dev).
	- Supports **nested folders** (hierarchies within business units).
	- Useful for **delegating admin roles** or **enforcing org policies** at a department level.
	- Example: 
		- Org --> Folder: `Finance`
		- Org --> Folder: `Engineering`
3. Projects:
	- The **base unit of organization** in GCP.
	- **Required** for any resource (you cannot create a VM, bucket, DB without a project).
	- Contains:
	    - **Resources** (VMs, buckets, databases, etc.)
	    - **APIs & Services** enabled
	    - **Billing association**
	    - **IAM policies** specific to the project
	- Projects are identified by:
	    - **Project Name** (human-readable)
	    - **Project ID** (unique, immutable)
	    - **Project Number** (unique, system-generated)
	👉 Example:
		- Folder: `Engineering` --> Project: `eng-prod`
		- Folder: `Engineering` --> Project: `eng-dev`	
4. **Resources**
	- The actual **services you create and use**.
	- Examples:
	    - Compute Engine VM
	    - Cloud Storage bucket
	    - BigQuery dataset
	    - GKE cluster
	- Resources inherit IAM policies & org policies **from the project, folder, and organization**.
	👉 Example:
		- Project: `eng-prod` → Resource: `VM instance`
		- Project: `finance-prod` → Resource: `BigQuery dataset`

```mermaid
flowchart TD
    A[Organization: company.com] --> B[Folder: Finance]
    A --> C[Folder: Engineering]

    B --> D[Project: finance-prod]
    B --> E[Project: finance-dev]

    C --> F[Project: eng-prod]
    C --> G[Project: eng-dev]

    D --> H[Resource: BigQuery dataset]
    E --> I[Resource: Cloud SQL]
    F --> J[Resource: GKE cluster]
    G --> K[Resource: VM instance]

```


## IAM Basics 

- IAM = **Identity and Access Management**.
- Used to **grant granular access** to GCP resources.
- Ensures the **principle of least privilege** (give only the permissions needed, nothing more).

👉 Exam framing: _"How do you secure resources and delegate permissions at scale?"_ → **IAM**

### Identities (Who can access)

Identities are **principals** that access resources.

- **Google Accounts** → Individual users ( `ajaykt@evilcorp.com`).
- **Service Accounts** → Identities for applications, services, or VMs. ( `service-automation@landingzone-project.iam.gserviceaccount.com` )
- **Google Groups** → Manage permissions for groups of users. (`landingzone-admins@evilcorp.com`)
- **Cloud Identity / Workspace Domain** → Organization-level accounts.
- **AllAuthenticatedUsers** → Any Google account (not recommended).
- **AllUsers** → Anyone on the internet (public).

### Roles (What they can do)

Roles = Collection of permissions.

> Note: you can't grant a permission to the user directly instead, you grant them a role.  

- **Primitive Roles** (also known as Basic roles, avoid in production):
    - `roles/owner` → Full control
    - `roles/editor` → Read + Write
    - `roles/viewer` → Read-only
- **Predefined Roles**
    - Managed by Google, fine-grained (e.g., `roles/storage.objectViewer`, `roles/bigquery.admin`).
    - Best practice for most use cases.
- **Custom Roles**
    - Created by you with a chosen set of permissions.
    - Useful for least-privilege principle.

> Basic roles include thousands of permission across all Google Cloud Services. In production environments, do not grant basic roles unless there is no alternative, instead grant the most limited predefined roles or custom roles that meet your needs.

### Policy (How access is granted)

- IAM Policy = **bindings of identity + role + resource**
- Example:
    - `user:ajaykt@evilcorp.com` → `roles/storage.objectViewer` → `project:analytics-prod`
- Policies can be attached at **any level**: Organization, Folder, Project, or specific Resource.
- Policies are **hierarchical and inherited**:
    - Assign at Org → applies to all Folders/Projects/Resources
    - Assign at Folder → applies to its Projects/Resources
    - Assign at Project → applies to all resources in that project
    - Can override/inherit at lower levels
> Note: Policies are always global in definition, but scoped to where they're attached in the hierarchy. 
### Service Accounts

- **Special type of identity for apps/services**
- Used by:
    - VMs (Compute Engine default service account)
    - Cloud Functions, Cloud Run, GKE workloads
- Types:
    - **User-managed service accounts** (created by you)
    - **Default service accounts** (auto-created by GCP, should often be replaced with least privilege SA)
- Service Accounts are project-scoped resources, not global, but they act like principals globally once created, you can grant this service account IAM roles in other projects or even at the organization level. Example: a service account from Project-A can be given permissions in Project-B (crossproject access).


👉 Best practice: **Workload Identity Federation** for hybrid/multi-cloud (instead of long-lived keys).

### IAM Best Practices (Exam-Important)

- Use **principle of least privilege** → assign predefined/custom roles instead of primitive roles.
- Use **groups** instead of individual users for easier management.
- Avoid using **service account keys** (JSON files) → use Workload Identity Federation.
- Apply **Org Policies** to restrict risky actions (e.g., restrict VM external IPs, enforce CMEK).
- Monitor IAM changes via **Cloud Audit Logs**.

```
{
  "bindings": [
    {
      "role": "roles/storage.objectViewer",
      "members": [
        "user:alice@company.com",
        "group:dev-team@company.com",
        "serviceAccount:app-sa@project-id.iam.gserviceaccount.com"
      ]
    }
  ]
}
```

### IAM / Policy inheritance (Org → Folder → Project → Resource)

```mermaid
flowchart TD
  %% Structure
  A[Organization: company.com]
  A --> F1[Folder: Finance]
  A --> F2[Folder: Engineering]

  F1 --> P1[Project: finance-prod]
  F1 --> P2[Project: finance-dev]

  F2 --> P3[Project: eng-prod]
  F2 --> P4[Project: eng-dev]

  P1 --> R1[Resource: BigQuery dataset]
  P2 --> R2[Resource: Cloud SQL]
  P3 --> R3[Resource: GKE cluster]
  P4 --> R4[Resource: VM instance]

  %% Policy inheritance (dashed arrows with labels)
  A -.->|Org policies / Org IAM| F1
  A -.->|Org policies / Org IAM| F2

  F1 -.->|Folder IAM / Policies| P1
  F1 -.->|Folder IAM / Policies| P2
  F2 -.->|Folder IAM / Policies| P3
  F2 -.->|Folder IAM / Policies| P4

  P1 -.->|Project IAM| R1
  P2 -.->|Project IAM| R2
  P3 -.->|Project IAM| R3
  P4 -.->|Project IAM| R4

  %% Example binding notes (simple nodes with line breaks)
  N1["Org binding:<br>role=orgViewer<br>members=security-team@company.com"]
  N2["Folder binding:<br>role=storage.viewer<br>members=group:finance@company.com"]
  N3["Project binding:<br>role=compute.admin<br>members=user:ops@company.com"]
  N4["Resource binding:<br>role=bigquery.dataEditor<br>members=serviceAccount:etl-sa@project.iam.gserviceaccount.com"]

  A --- N1
  F1 --- N2
  P3 --- N3
  R1 --- N4

  classDef note fill:#f9f,stroke:#333,stroke-width:1px;
  class N1,N2,N3,N4 note

```

### GCP Identities with Scope 

| Principal                    | Scope  |
| ---------------------------- |---|
| Users                        | Global |
| Groups                       | Global |
| Service Accounts             | Project scoped resorces, but once created, but, once created, you can grant this service account IAM roles in other projects or even at the organization|
| Cloud Identity               | Global |
| AllUsers/Authenticated Users | Global |
> Note: Principals are always global.

### Organization Policies 

Organization Policies are part of Google Cloud Resource Manager and are used to enforce governance rules across in organization, folders, or projects

* An Org Policy defines constraints that control what resources can be created and how they behave.
* They help enforce security, compliance, and governance across your Google Cloud hierarchy.
* They apply at different levels:
	* Organization (root) → affects everything inside.
	* Folder → affects all projects/folders inside it.
	* Project → affects only that project.
* Policies inherit down the hierarchy.
* ORG policies are managed centrally by Org Administrators. 
* Example: 
	* `constraints/iam.managed.disableServiceAccountKeyCreation` disable the Service Account key creation. 
	* `constraints/compute.disableSerialPortAccess` disable serial port access. 
## Lab Notes

### Creating User and Groups


* Creating Users: Create users in Google Admin workspace
* Add user to the Groups. 
* This steps can be automatable with google admin python sdk api
* Creating Groups: Create Groups in google workspace with python sdk api
* Attaching a group to a project or folder or org. Goto gcp console, and select the particular project, folder or org as per group scope and assign a role/permission you want. 
* The group creation in Google admin panel can be automated with python sdk api. 
* Some Scenarios: 
	* There is a `gcp-devops-group@evilcorp.com` group, which has to be added at every project, to do that select the organization and goto, IAM > groups and add the group and assign the roles (at organization level). Then all the project will inherit the `gcp-devops-group@evilcorp.com`  group with same role. 
* Groups and Users Creation 
	 * When you create user in the Admin console, it won't reflect in the GCP console, you have to first assign user into a group, then it will be visible. 
	 * Same with the group, first create the group in admin console and then add the group principle in GCP console at Org/Folder/Project level. Also remember the groups are visible at the level where you have added it or below level. 
* Service Accounts: 
	* Create Service accounts in a project and then you can grant them permission to project or org level. 
	* Also to generate the SA keys, disable the `constraints/iam.managed.disableServiceAccountKeyCreation` org policy to allow the service account key creation.   

### gcloud cli notes

* Authorize with your user login 

```
gcloud auth login 
```

it will redirect to a browser 

* Authorize without browser for serverless login 

```
gcloud auth login --no-launch-browser
```

This will print a url, which you have to open in a browser and provide your credentials and then it will generate a uid, copy it and put it in the prompt. 

* Authorize with Service Account

```
gcloud auth activate-service-account landingzone-automation@landingzone-473412.iam.gserviceaccount.com --key-file=/Users/ajaykt/landingzone-473412-4b24e5c26289.json
```

* list all the authorize accounts 

```
gcloud auth list 
```

It outputs like 

```
                          Credentialed Accounts
ACTIVE  ACCOUNT
        ajaytekam@cloudii.shop
        akshayt@cloudii.shop
        dvkantb@cloudii.shop
*       landingzone-automation@landingzone-473412.iam.gserviceaccount.com
```

Shows that the `landingzone-automation` service account is selected. 

* Change the account 
```
gcloud config set account `ACCOUNT_NAME`
```

example 

```
gcloud config set account akshayt@cloudii.shop
```

* Setup the working project for service account 

```
gcloud config set project PROJECT_ID
```

* Revoke the authorization for an account 

when you logged-in to a single account 

```
gcloud auth revoke 
```

when you logged-in to multiple accounts 

```
gcloud auth revoke dvkantb@cloudii.shop
```

