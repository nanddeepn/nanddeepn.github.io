---
title: "Microsoft Copilot Managed Runtime: Build, Deploy, Secure, and Govern AI-Powered Apps"
date: "2026-12-04"
share: true
header:
  image: media/2026-12-04-copilot-managed-runtime/01.png
  teaser: media/2026-12-04-copilot-managed-runtime/01.png
categories:  
  - Agent
  - AI
  - Microsoft 365
tags:
  - "2026"
  - December 2026
  - "M365 2026-27"
last_modified_at: 2026-12-04T00:00:00-00:00
---
# Microsoft Copilot Managed Runtime: Build, Deploy, Secure, and Govern AI-Powered Apps

## Introduction

Microsoft 365 Copilot is evolving beyond a conversational AI assistant. With capabilities such as Copilot Cowork, Copilot Code, and Copilot Studio, organizations can now build AI-powered applications that interact with business data, automate processes, and help employees complete everyday tasks.

However, building an AI-powered application is only one part of the solution. Organizations also need a secure environment to run these applications, manage user access, connect enterprise data, monitor usage, and control costs.

This is where **Microsoft Copilot Managed Runtime** comes into the picture.

Announced as generally available at Microsoft Ignite 2026, Copilot Managed Runtime provides a Microsoft-managed environment for hosting and running AI-powered business applications.

In this article, we will explore what Copilot Managed Runtime is, how to create applications using different approaches, its licensing and pricing model, security and governance capabilities, and practical business use cases.

## 1. What Is Microsoft Copilot Managed Runtime?

**Microsoft Copilot Managed Runtime** is a managed application runtime that enables organizations to deploy, host, and govern applications created using Microsoft Copilot experiences and supported development tools.

Instead of developers having to separately configure application hosting, authentication, infrastructure, and operational components, the runtime provides a managed environment integrated with Microsoft's enterprise ecosystem.

The goal is to make it easier to move from an AI-generated application prototype to an application that employees can use.

### Key Capabilities

| Capability | Description |
|---|---|
| Managed hosting | Runs supported applications without requiring developers to provision traditional application hosting infrastructure. |
| AI-assisted development | Supports applications built through experiences such as Copilot Cowork and Copilot Code. |
| Enterprise integration | Enables applications to interact with supported Microsoft 365 services and business data. |
| Identity and access | Uses Microsoft enterprise identity and authorization mechanisms. |
| Governance | Provides centralized administrative controls for supported applications. |
| Usage and cost management | Supports tracking and management of runtime-related consumption. |
| Application lifecycle | Helps organizations manage deployment and ongoing application operations. |

### How Is It Different from a Traditional Application?

Consider an employee who wants an application to track project tasks.

In a traditional development approach, a developer might need to:

- Create a React application.
- Configure application hosting.
- Integrate Microsoft Graph or SharePoint APIs.
- Implement authentication and authorization.
- Establish a deployment pipeline.
- Configure monitoring and security.

With Copilot Managed Runtime, the employee or developer can use supported AI-assisted development experiences to describe the application and generate much of its functionality.

The resulting application can then run in a managed environment, subject to organizational policies and the capabilities supported by the chosen development path.

> **Important:** Copilot Managed Runtime is not itself an AI model or a replacement for SharePoint, Dataverse, or other business data platforms. It provides the execution and management environment for supported applications.

## 2. Ways to Create Applications for Copilot Managed Runtime

Microsoft supports multiple approaches to creating applications that run on Copilot Managed Runtime. The right approach depends on whether you are a business user, a low-code maker, or a professional developer.

### 2.1. Copilot Cowork

Business users can describe an application in natural language, refine the generated result, and use the supported publishing experience to make it available to colleagues.

This approach reduces the need for traditional application development skills.

**Best suited for:**

- Personal productivity applications.
- Team task trackers.
- Department dashboards.
- Lightweight business applications.

### 2.2. Copilot Code

Developers can use conversational coding capabilities to create and refine applications while retaining more control over implementation and application logic.

**Best suited for:**

- Custom business applications.
- Advanced user interfaces.
- Complex application logic.
- Applications requiring code-level flexibility.

### 2.3. Microsoft Copilot Studio

Makers can create supported applications, agents, and workflows through Copilot Studio.

The available publishing and runtime capabilities depend on the workload.

**Best suited for:**

- Conversational applications.
- Business process automation.
- Agent-driven solutions.
- Enterprise integrations.

### 2.4. SDK and CLI

Professional developers can build applications using Visual Studio Code, GitHub Copilot, or other supported development tools, then deploy them using the Copilot Managed Runtime SDK and CLI.

**Best suited for:**

- Custom line-of-business applications.
- Git-based development.
- Controlled enterprise deployments.
- Integration with existing development practices.

Microsoft also supports connecting eligible projects created with third-party development tools. However, not every application framework or project type is automatically compatible.

### Comparison of Creation Approaches

| Approach | Target Audience | Coding Required | Deployment |
|---|---|---|---|
| Copilot Cowork | Business users | Minimal | Supported managed publishing |
| Copilot Code | Developers and technical makers | AI-assisted coding | Supported managed publishing |
| Copilot Studio | Low-code makers | Low-code / optional code | Workload-dependent |
| SDK and CLI | Professional developers | Yes | CLI and Git-based workflows |
| Third-party tools | Development teams | Yes | SDK/CLI integration |

## 3. Creating an Application with Copilot Cowork

Let's consider a practical example.

**Scenario:** A project manager wants a simple application to track project tasks, owners, priorities, and completion status using a SharePoint list.

### Step 1: Prepare the SharePoint List

Create a SharePoint list named `ProjectTasks` with the following columns:

| Column | Type |
|---|---|
| Title | Single line of text |
| AssignedTo | Person |
| Priority | Choice: High, Medium, Low |
| Status | Choice: Not Started, In Progress, Completed |
| DueDate | Date |
| Comments | Multiple lines of text |

This list acts as the backend data source.

### Step 2: Describe the Application in Copilot Cowork

Use a prompt such as:

```text
Create a Project Task Tracker application using a SharePoint
list named ProjectTasks.

The application should:

1. Display all project tasks in a modern dashboard.
2. Allow users to create and update tasks.
3. Show task title, assigned user, priority, status, and due date.
4. Provide filters for status and priority.
5. Highlight overdue tasks.
6. Display summary cards showing total, completed, and pending tasks.
7. Use Microsoft Entra ID for authentication.
8. Respect the SharePoint permissions of the signed-in user.
9. Use a clean, responsive interface.

Prepare the application for publishing through Copilot Managed Runtime.
```

### Step 3: Review the Generated Application

Review the interface, validate the task creation and update operations, and test whether the application retrieves the expected SharePoint data.

Ensure that the SharePoint connector is available and that the application uses the intended user or shared connection.

### Step 4: Publish the Application

When the application is ready, use the publishing experience supported by Copilot Cowork to deploy it to Copilot Managed Runtime.

Publishing is a separate action from generating or previewing an application.

Depending on the available experience, you may need to select the destination environment and configure connections or sharing.

### Step 5: Share the Application

Share the published application with the intended users or Microsoft Entra groups.

Users must satisfy:

- Application-sharing rules.
- Environment access requirements.
- Backend data permissions.
- Applicable licensing requirements.

The result is a business application running in a Microsoft-managed environment, without the maker having to provision a separate Azure App Service for the application.

## 4. Creating an Application Using the SDK and CLI

For developers who prefer working with source code, Microsoft provides a dedicated SDK and command-line interface.

This approach is particularly useful when organizations want Git-based development, source control, automated deployments, and integration with existing engineering practices.

### Prerequisites

According to Microsoft's developer documentation, the CLI-based workflow requires:

- Node.js LTS version 24.11.0 or later.
- Git version 2.27.0 or later.
- Git Credential Manager.
- A development environment such as Visual Studio Code.
- Copilot Managed Runtime CLI.
- Appropriate runtime licensing when launching the application.

### Step 1: Install the CLI

```bash
npm install -g @microsoft/cmr-cli
```

Verify the installation:

```bash
ms --version
```

### Step 2: Create and Initialize the Application

Use the CLI's application creation workflow to scaffold a new project.

The SDK package for application integration is:

```bash
@microsoft/cmr-apps
```

The CLI provides commands for application creation, local development, building, and deployment.

Developers should follow the command syntax for their installed CLI version.

### Step 3: Connect Business Data

The SDK provides access to supported connectors, including:

- SharePoint.
- Microsoft Graph.
- Microsoft Dataverse.
- SQL.
- Other enterprise data sources.

Microsoft documents access to more than 1,500 connectors through the platform.

For example, a custom application could retrieve SharePoint list items, display project information, and update task records through governed connector calls.

### Step 4: Use Git for Source Control

The runtime supports three repository approaches:

| Repository Mode | Description |
|---|---|
| Platform-managed Git | Microsoft provisions a managed Git repository. |
| Bring your own GitHub | Use a supported GitHub Enterprise Cloud organization repository. |
| No repository binding | Deploy externally built artifacts, subject to administrative approval. |

For supported Git-backed applications, developers can use standard Git commands:

```bash
git add .
git commit -m "Initial task tracker application"
git push
```

The platform-managed Git option is useful for teams that want source control without maintaining their own repository infrastructure.

### Step 5: Build, Test, and Deploy

A typical development lifecycle follows this sequence:

1. Develop the application using VS Code, GitHub Copilot, or another supported IDE.
2. Commit the source code to a supported Git repository.
3. Build and validate the application.
4. Review code, connectors, permissions, and application behavior.
5. Publish the approved application version to Copilot Managed Runtime.
6. Run, monitor, and govern the application.

The deployment process keeps development, preview, and publishing separate, helping teams avoid unintentionally exposing unfinished changes to end users.

## 5. Licensing and Pricing

Licensing is one of the most important considerations when adopting Copilot Managed Runtime.

The key point is that **creating an application and running an application are billed separately**.

The cost depends on the tool used to build the application, how users access it, and the operations the application performs.

### 5.1. Licensing Requirements

| Activity | Licensing Requirement |
|---|---|
| Build with Copilot Cowork | Microsoft Copilot license and applicable Copilot Credits for Cowork usage. |
| Build with Copilot Code | Microsoft Copilot license and applicable Copilot Credits for Code usage. |
| Build with Copilot Studio | Copilot Studio billing and applicable Copilot Credits. |
| Create, build, and deploy with CLI | No separate license required for these development operations. |
| Run a published application | Power Apps Premium or Managed Application Copilot Credits. |

An important distinction is that **end users do not necessarily need a Microsoft 365 Copilot license to run an application**.

For supported Copilot Managed Runtime apps, users can be covered by Power Apps Premium or the applicable consumption-based Copilot Credits.

However, a maker who uses Cowork or Copilot Code to build the application has separate licensing and credit requirements.

### 5.2. Copilot Credits Pricing

Microsoft's published Managed Runtime billing guidance uses the following reference rates:

| Billing Component | Rate |
|---|---:|
| Cost per Copilot Credit | $0.01 |
| Consumption per billable API call | 0.1 Copilot Credits |
| Effective cost per billable API call | $0.001 |
| Cost per 100 billable API calls | $0.10 |
| Cost per 1,000 billable API calls | $1.00 |
| Cost per 10,000 billable API calls | $10.00 |
| Cost per 100,000 billable API calls | $100.00 |

These are USD reference rates. Actual billing may depend on purchasing arrangements, regional pricing, taxes, and the selected billing model.

### 5.3. How Credit Consumption Works

Copilot Managed Runtime charges for application operations, including API requests associated with launching an application and accessing supported business services.

For example, an application might perform the following operations when a user opens a dashboard:

- Load application assets.
- Retrieve SharePoint task records.
- Retrieve project information.
- Load user-related information.
- Retrieve task statistics.

The number of billable requests depends on the application's implementation. A single visible action may generate multiple API requests.

Consider an application that makes 20 billable API calls.

```text
Copilot Credits = 20 × 0.1
                = 2 Copilot Credits

Cost = 2 × $0.01
     = $0.02
```

The estimated cost of these operations is $0.02.

> **Important:** Specialized services, including Work IQ APIs, can have separate consumption charges. Copilot Studio, AI model calls, and other connected services may also introduce costs that are not covered by the Managed Runtime API-call estimate.

### 5.4. Monthly Cost Calculation

Organizations can use the following formula to estimate monthly runtime consumption.

```text
Monthly Billable API Calls =
    Number of Users
    × Application Launches per User per Day
    × Billable API Calls per Launch
    × Working Days per Month

Monthly Copilot Credits =
    Monthly Billable API Calls × 0.1

Estimated Monthly Cost =
    Monthly Copilot Credits × $0.01
```

Consider the following example:

| Parameter | Value |
|---|---:|
| Number of users | 100 |
| Application launches per user per day | 2 |
| Data API calls per launch | 10 |
| Assumed billable launch API calls | 1 |
| Working days per month | 22 |

The monthly consumption can be calculated as follows:

```text
Monthly API Calls = 100 × 2 × 11 × 22
                  = 48,400

Monthly Copilot Credits = 48,400 × 0.1
                        = 4,840

Estimated Monthly Cost = 4,840 × $0.01
                       = $48.40
```

The estimated monthly runtime cost is **$48.40**.

This calculation assumes that every included API call is billable and excludes other service charges.

### 5.5. Example Monthly Pricing Scenarios

Assume 22 working days per month and one billable API call per application launch.

| Scenario | Users | Usage per User per Day | Monthly Credits | Approx. Monthly Cost |
|---|---:|---|---:|---:|
| Personal productivity app | 1 | 3 launches, 5 data calls each | 39.6 | $0.40 |
| Team task tracker | 25 | 2 launches, 10 data calls each | 1,210 | $12.10 |
| Department request app | 300 | 1 launch, 8 data calls | 5,940 | $59.40 |

These examples demonstrate that basic internal business applications may have relatively low runtime consumption.

However, frequent polling, excessive API requests, complex integrations, or specialized AI services can significantly increase costs.

### 5.6. Power Apps Premium vs. Copilot Credits

Organizations have two primary options for covering Managed Runtime application execution.

#### Option A: Power Apps Premium

Users with an eligible Power Apps Premium license can run supported Managed Runtime applications without consuming Copilot Credits for the covered application operations.

This can be useful when employees already have Power Apps Premium licenses.

#### Option B: Copilot Credits

Organizations can use consumption-based billing for users who do not have Power Apps Premium.

This is useful when applications have occasional or relatively low usage.

| Consideration | Power Apps Premium | Copilot Credits |
|---|---|---|
| Billing model | User-based licensing | Consumption-based |
| Cost predictability | Fixed subscription cost | Depends on usage |
| Suitable for | Users with existing eligible licenses | Occasional or lightweight application users |
| Runtime consumption | Covered operations included | Credits consumed per billable operation |
| Additional AI services | May incur separate charges | May incur separate charges |

The appropriate choice depends on the organization's existing licenses, number of users, and expected application consumption.

Power Apps Premium does not automatically cover unrelated AI services or other separately billed operations.

### 5.7. How Administrators Configure Billing

Administrators can manage usage-based billing through:

**Microsoft 365 admin center > Copilot > Cost management**

A typical configuration involves:

1. Configuring the supported billing method.
2. Creating a spending policy that includes Copilot Managed Runtime.
3. Assigning the policy to all users or selected groups.
4. Setting monthly credit limits.
5. Configuring consumption alerts.
6. Reviewing usage and adjusting policies.

Microsoft recommends a baseline policy of 100 Copilot Credits ($1) per user per month for broad application access, with higher limits for users who need more consumption.

Spending policies are not prepaid credit allocations. They define consumption limits, and billing reflects actual usage.

If a user lacks sufficient credits, a limited grace experience may be available before access is blocked.

Microsoft documents a limit of 20 operations or five minutes, whichever occurs first, for the applicable scenario.

## 6. Security and Governance

Security and governance are among the most important benefits of Copilot Managed Runtime, particularly for organizations that allow employees to build applications using AI.

Without centralized governance, organizations may face challenges such as:

- Uncontrolled application sharing.
- Excessive data access.
- Exposed credentials.
- Unauthorized external integrations.
- Limited visibility into applications created by employees.
- Uncontrolled consumption costs.

Copilot Managed Runtime addresses these challenges through built-in security mechanisms and administrative controls.

### 6.1. Microsoft Entra ID Authentication

Applications hosted on Copilot Managed Runtime integrate with Microsoft Entra ID.

This means:

- Users sign in using their organizational accounts.
- Developers do not need to build a separate authentication system.
- Application access can be controlled through sharing permissions and environment access restrictions.
- Organizations can apply applicable Microsoft Entra Conditional Access policies.

By default, an application remains private to its owners until it is explicitly shared.

For example, an HR application can be shared only with authorized HR employees rather than the entire organization.

### 6.2. Secure Access to SharePoint and Business Data

Applications can access enterprise data through supported connectors and APIs.

For example, a Managed Runtime application may retrieve information from a SharePoint list.

By default, end users create their own connections, and the application accesses SharePoint using their permissions.

Consider the following scenario:

| User | SharePoint Permissions | Expected Application Access |
|---|---|---|
| User A | Read | View permitted records. |
| User B | Contribute | View and update permitted records. |
| User C | No access | Cannot access protected SharePoint records through their own connection. |

This behavior is important because application sharing should not automatically grant access to the underlying business data.

However, applications can also use supported shared connections. In that case, the application may operate using the shared connection's permissions, rather than each end user's individual permissions.

Administrators and developers must carefully review shared connections to avoid unintentionally exposing data.

### 6.3. Advanced Connector Policies

Advanced Connector Policies (ACP) provide granular control over which connectors and connector actions applications can use.

For example, an organization may allow applications to access SharePoint but restrict potentially dangerous operations.

| Connector | Example Governance Policy |
|---|---|
| SharePoint | Allow approved list operations. |
| OneDrive for Business | Allow approved file operations. |
| Microsoft Teams | Allow approved collaboration operations. |
| Dataverse | Allow permitted table operations. |
| Custom connectors | Block unless explicitly approved. |
| External services | Restrict according to organizational policy. |

The default Microsoft-curated policy allows selected enterprise connectors while blocking certain higher-risk operations, including specified arbitrary HTTP and script execution actions.

These controls help prevent applications from using an approved connector to perform operations that the organization has not authorized.

### 6.4. Content Security Policy and Application Isolation

Copilot Managed Runtime uses a sandboxed application execution model.

Application code runs within an isolated iframe, and Content Security Policy (CSP) controls browser activities such as:

- Loading scripts from external websites.
- Making direct requests to external endpoints.
- Executing unsafe scripting patterns.
- Embedding the application in other websites.

Connector requests pass through the managed host, where authentication and connector policies are enforced.

This separation reduces the risk of unauthorized access to credentials and business services.

However, these protections do not eliminate the need for code reviews, dependency scanning, and security testing.

### 6.5. Application Sharing and Environment Controls

Administrators can configure application-sharing restrictions at the environment-group level.

They can also associate Microsoft Entra security groups with environments to restrict who can access applications deployed there.

For example, an organization could create a dedicated environment for finance applications and restrict it to members of a Finance security group.

Users would still need the appropriate individual application permissions.

This provides two layers of access control:

- Environment membership.
- Application sharing.

### 6.6. Source Control and Deployment Security

For applications using platform-managed Git repositories, Copilot Managed Runtime provides additional protections.

These include:

- Secret scanning to identify credentials committed to source code.
- Build isolation with restricted network access.
- Traceability between deployed versions and Git commits.
- Explicit publishing steps.
- The ability to deploy an earlier successful commit.

These protections differ for applications using external GitHub repositories or externally built artifacts.

Organizations must apply their own repository and build-pipeline security controls where the managed protections do not apply.

### 6.7. Centralized Administration and Monitoring

Administrators can use the Microsoft 365 admin center and Power Platform admin center to govern supported applications.

| Administrative Area | Capabilities |
|---|---|
| Microsoft 365 admin center | Application inventory, sharing controls, app settings, monitoring, and cost management. |
| Power Platform admin center | Environment configuration, environment groups, and connector policies. |
| Microsoft Entra ID | Identity, authentication, security groups, and Conditional Access. |
| Microsoft Purview | Supported auditing and compliance oversight. |
| GitHub | Source control, reviews, and development governance for externally managed repositories. |

Supported applications can also provide usage analytics and operational health information, including alerting.

The exact controls and reporting capabilities depend on the workload and deployment configuration.

## 7. Real-World Use Cases

Copilot Managed Runtime is particularly useful for internal business applications that need to connect to enterprise data without requiring dedicated hosting infrastructure for every solution.

### Use Case 1: SharePoint Project Task Tracker

**Business Requirement**

A project management team wants a centralized dashboard to track project tasks across multiple SharePoint lists.

**Solution**

Create a Managed Runtime application that retrieves task information from SharePoint and provides a unified interface for managing tasks.

**Key Features**

- Create and update project tasks.
- Assign tasks to employees.
- Filter tasks by status and priority.
- Highlight overdue tasks.
- Display summary dashboards.

**Benefits**

Employees can use a dedicated task-management interface while SharePoint remains the system of record.

### Use Case 2: Employee Onboarding Portal

**Business Requirement**

HR teams need to track employee onboarding activities involving IT, HR, and administration.

**Solution**

Create an application that connects to SharePoint lists containing onboarding tasks, employee information, and approval statuses.

**Key Features**

- Display employee onboarding progress.
- Track assigned activities.
- Monitor pending approvals.
- Identify overdue onboarding tasks.
- Provide department-specific views.

**Benefits**

HR teams gain a single view of onboarding progress, while access can be restricted to authorized employees.

### Use Case 3: IT Service Request Application

**Business Requirement**

Employees need a simple way to submit IT requests without navigating multiple SharePoint lists or forms.

**Solution**

Create a Managed Runtime application that allows employees to submit requests, view their status, and provide additional information.

The backend could use SharePoint, Dataverse, or an approved service-management API.

**Key Features**

- Submit IT service requests.
- Track request status.
- View request history.
- Filter requests by category.
- Provide an administrative dashboard.

**Benefits**

The organization can provide a tailored request experience while using existing enterprise data systems.

### Use Case 4: Department Knowledge and Document Explorer

**Business Requirement**

Employees need an easier way to locate department documents stored in SharePoint.

**Solution**

Create an application that displays document libraries, allows filtering by metadata, and provides links to relevant documents.

Where supported, additional search or AI capabilities could be integrated through appropriate APIs.

**Key Features**

- Browse SharePoint document libraries.
- Search and filter documents.
- Display document metadata.
- Highlight recently modified documents.
- Provide quick access to relevant content.

**Benefits**

Employees get a simplified interface for discovering documents while the organization retains control over SharePoint permissions.

### Use Case 5: Sales Opportunity Dashboard

**Business Requirement**

Sales managers want a lightweight application to review opportunities, customer information, and follow-up activities.

**Solution**

Create a dashboard that connects to Dataverse or approved CRM APIs.

**Key Features**

- Display sales opportunities by stage.
- Highlight pending follow-ups.
- Display customer summaries.
- Track opportunity status.
- Provide sales performance insights.

**Benefits**

Sales teams gain a customized interface without developing and hosting a completely separate application platform.

## 8. Copilot Managed Runtime vs. Power Apps vs. Azure App Service

A common question is whether Copilot Managed Runtime replaces existing Microsoft application development platforms.

The answer is no. These technologies address overlapping but different requirements.

| Capability | Copilot Managed Runtime | Power Apps | Azure App Service |
|---|---|---|---|
| Primary purpose | Managed hosting for supported apps, agents, and workflows | Low-code business application development | Hosting custom web apps and APIs |
| Application creation | Cowork, Code, Studio, SDK/CLI | Power Apps designer and Power Fx | Developer-selected frameworks |
| Infrastructure management | Microsoft-managed | Microsoft-managed | Azure-managed hosting with customer configuration |
| Enterprise connectors | Supported governed connectors | Extensive connector ecosystem | Custom integrations and SDKs |
| Custom development | Supported through SDK/CLI | Supported within platform capabilities | Extensive flexibility |
| Governance | Microsoft 365 and Power Platform controls | Power Platform governance | Azure governance and security |
| Billing | Applicable Copilot Credits or eligible Power Apps Premium | Power Apps licensing and applicable consumption | Azure resource consumption |

### When Should You Use Each?

**Choose Copilot Managed Runtime when:**

- You want to build applications using AI-assisted development tools.
- You need supported internal business applications.
- You want integrated Microsoft enterprise governance.
- You want to avoid provisioning separate hosting infrastructure.

**Choose Power Apps when:**

- You need a mature low-code development platform.
- You want to use Power Fx.
- You require established application controls.
- You need deep Power Platform integration.

**Choose Azure App Service when:**

- You need broader control over application architecture.
- You require custom server-side frameworks.
- You need advanced hosting configuration.
- You require custom infrastructure integrations.

These technologies can also complement one another.

## 9. Limitations and Considerations

Before adopting Copilot Managed Runtime, organizations should consider several limitations.

| Consideration | Explanation |
|---|---|
| Supported workloads | Not every application framework, agent, or workflow is automatically supported. |
| Runtime licensing | Users need an eligible Power Apps Premium license or sufficient Copilot Credits. |
| Separate build costs | Cowork, Copilot Code, and Copilot Studio may introduce additional charges. |
| Connector restrictions | Organizational policies may block connectors or specific actions. |
| Shared connections | Applications using shared credentials require careful permission design. |
| External integrations | Browser CSP and connector governance may restrict direct external API access. |
| Repository support | Bring-your-own GitHub integration requires supported GitHub Enterprise Cloud repositories. |
| Service workers | Custom service workers that take control of the application are not currently supported. |
| Environment requirements | Deployed apps require appropriate Managed Environment configuration. |
| Operational readiness | Testing, monitoring, security reviews, and lifecycle management remain necessary. |

It is also important to understand that Managed Runtime does not automatically provide every feature required by a complex enterprise application.

Organizations may still need separate backend services, databases, workflows, or AI services depending on the solution architecture.

## 10. Best Practices for Enterprise Adoption

Organizations planning to introduce Copilot Managed Runtime should adopt a governance-first approach.

### Start with a Controlled Pilot

Select a small group of business users and developers to validate application creation, publishing, and runtime behavior.

### Define Application Ownership

Every application should have an identified business owner and technical owner responsible for maintenance and access reviews.

### Use Approved Data Sources

Prefer supported enterprise connectors and apply appropriate connector policies.

### Implement Least-Privilege Access

Review application sharing, environment membership, SharePoint permissions, and shared connections.

### Establish Spending Policies

Begin with reasonable per-user credit limits and monitor actual consumption.

### Use Source Control

For custom applications, maintain source code in a supported Git repository and establish a review process.

### Separate Development and Production

Where supported by the deployment approach, use dedicated environments and controlled promotion processes.

### Monitor Application Usage

Review adoption, failures, health metrics, and credit consumption regularly.

### Validate AI-Generated Code

Generated applications should undergo security, functional, accessibility, and performance testing before production deployment.

### Document the Application Lifecycle

Define processes for deployment, updates, incident management, ownership changes, and retirement.

## Summary

Microsoft Copilot Managed Runtime represents an important step toward making AI-assisted application development practical for enterprise environments.

It provides a managed hosting and execution foundation for supported applications, agents, and workflows created through Microsoft Copilot experiences and developer tools.

The most important takeaways are:

- **Multiple development options:** Applications can be created using Copilot Cowork, Copilot Code, Copilot Studio, or supported SDK/CLI workflows.
- **Simplified hosting:** Microsoft manages the underlying runtime infrastructure for supported workloads.
- **Flexible licensing:** End users can run supported applications using Power Apps Premium or consumption-based Copilot Credits.
- **Consumption-based pricing:** The published reference rate is 0.1 Copilot Credits per billable API call, equivalent to approximately $0.001 per call.
- **Enterprise security:** Microsoft Entra ID, connector policies, CSP, application isolation, and sharing controls help protect business applications.
- **Centralized governance:** IT administrators can manage supported applications, access, usage, and costs through Microsoft 365 and Power Platform administration experiences.

For organizations already using Microsoft 365, SharePoint, Teams, and Power Platform, Copilot Managed Runtime creates new opportunities to develop business applications quickly while maintaining enterprise governance.

The key to successful adoption is balancing the speed of AI-assisted development with appropriate security, cost management, and operational controls.

> **Disclaimer:** Licensing, pricing, supported capabilities, and administrative experiences are subject to change. Refer to the latest Microsoft documentation before making licensing or implementation decisions.

## References

- [Microsoft Copilot Managed Runtime - Official Product Overview](https://www.microsoft.com/en-us/copilot/products/copilot-managed-runtime?WT.mc_id=M365-MVP-5003693)
- [Microsoft Copilot Managed Runtime SDK Overview](https://learn.microsoft.com/en-us/microsoft-365/copilot-managed-runtime/developer/apps/?WT.mc_id=M365-MVP-5003693)
- [Manage Licensing and Copilot Credits for Managed Runtime Apps](https://learn.microsoft.com/en-us/microsoft-365/admin/manage/apps/licensing-credits)
- [Security and Governance in Copilot Managed Runtime](https://learn.microsoft.com/en-us/microsoft-365/copilot-managed-runtime/managed-runtime-security-governance?WT.mc_id=M365-MVP-5003693)
- [Manage Security and Compliance for Copilot Managed Runtime](https://learn.microsoft.com/en-us/microsoft-365/admin/manage/apps/security-compliance?WT.mc_id=M365-MVP-5003693)

