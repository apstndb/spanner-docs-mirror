---
name: documents/docs.cloud.google.com/spanner/docs/secure-agent-interactions-mcp
uri: https://docs.cloud.google.com/spanner/docs/secure-agent-interactions-mcp
title: Best practices for securing agent interactions with Model Context Protocol
description: Learn best practices for securing agent interactions with Model Context Protocol.
data_source: docs.cloud.google.com
---

> **Preview**
>
> This feature is subject to the "Pre-GA Offerings Terms" in the General Service Terms section of the [Service Specific Terms](https://docs.cloud.google.com/terms/service-terms#1) . Pre-GA features are available "as is" and might have limited support. For more information, see the [launch stage descriptions](https://cloud.google.com/products/#product-launch-stages) .

Model Context Protocol (MCP) standardizes how generative AI agents connect to Spanner. Due to the inherent risks of autonomous agents, mitigating vulnerabilities like prompt injection requires a shared responsibility model, combining platform controls with secure application design.  
To design and deploy AI applications that use Google Cloud Model Context Protocol (MCP) tools, follow the best practices in this guide.

## Before you begin

When you use MCP tools, your application's security posture depends on the agent's interaction model. To learn how your use of agents impacts the security risks associated with integrating agents with an MCP server, see [AI security and safety](https://docs.cloud.google.com/mcp/ai-security-safety) .

## Security responsibilities

As a customer, you are responsible for the secure configuration and operation of your agent platform.

### Follow the principle of least privilege

Run your agent with a minimally-scoped service account. This is the first and most critical layer of defense.

- **Dedicated identity:** Create a separate, dedicated service account for each unique agent or application using MCP tools. Do not reuse existing SAs, especially those with broad permissions.
- **Minimal scopes:** Grant the service account only the necessary Identity and Access Management (IAM) roles—for example, `alloydb.viewer` , not `alloydb.admin` . If the agent only needs read access to a specific dataset, use custom IAM roles to restrict access to the absolute minimum needed for its function.
- **Separation of duties:** If an agent needs both read access to data and write access to a log or temporary storage, use two separate service accounts—one account for high-risk data access (minimally scoped) and one for low-risk operational tasks.

### Use database-native granular controls

For the strongest defense, combine IAM roles with the granular access controls offered by the database itself. This ensures that even if an attacker compromises the agent's IAM token, the scope of damage is limited by the database engine's internal permissions—for example, preventing a `DROP TABLE` command.

| **Product**                      | **Granular Control Mechanism**                                    | **Focus**                                                                                                  |
|----------------------------------|-------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------|
| **Cloud SQL and AlloyDB**        | Database-level roles like CREATE ROLE in PostgreSQL and MySQL.    | Manage permissions in a specific database instance and schemas.                                            |
| **BigQuery**                     | Column-Level Access Control (using policy tags)                   | Restrict agent access to sensitive columns—for example, PII— even in an authorized table.                  |
| **Spanner**                      | Fine-Grained Access Control (Database roles with `GRANT/REVOKE` ) | Enforce precise read/write/update permissions on tables and columns.                                       |
| **Firestore**                    | IAM roles and IAM conditions                                      | Configure per-database access permissions using IAM roles and IAM conditions.                              |
| **Bigtable**                     | IAM roles                                                         | Bigtable offers granular control through IAM roles at the project, instance, and table levels.             |
| **Oracle Database@Google Cloud** | IAM roles                                                         | Oracle Database@Google Cloud offers granular control through IAM roles at the project and resource levels. |

## Secure agent design

Agent-Only models require robust application-level defenses against prompt injection attacks, which attempt to override the system prompt. For more information, see [AI safety and security](https://docs.cloud.google.com/mcp/ai-security-safety) .

### Treat data and user inputs as untrusted

Treat input from end users, or data fetched by the agent from external sources—like a web search result or a third-party document—as untrusted.

### Implement action-selection patterns

Avoid open-ended *plan and execute* *architectures* , in which the system decouples high-level task specification from mechanical execution. Instead, use design patterns that limit the model's freedom.

- **Action-selector pattern:** the model's only job is to translate a user request into one of a small, pre-defined set of safe functions. The action logic is hard-coded and can't be modified by the LLM. This helps to make the agent immune to injection attacks targeting control flow.
- **Dual-LLM pattern:** use a primary LLM (the action LLM) that performs the core task, and a secondary, highly-secure LLM (the guardrail LLM) that pre-screens the user prompt for malicious intent and post-screens the action LLM's output for unauthorized actions or data leakage.

### Prevent unauthorized tool chaining

Agents must only call tools that are necessary for the task. Make sure that your orchestration code prevents the following:

- **Dynamic tools:** the agent must not be able to dynamically register new tools or change the permissions of existing tools.
- **Allowlist enforcement:** declare an allowlist of functions or database tables that the agent can access in its initial system prompt and backend code. For a Gemini CLI example, see [Restricting Tool Access](https://google-gemini.github.io/gemini-cli/docs/cli/enterprise.html#restricting-tool-access) .

### Limit data access in multi-tenant databases

A general tool like `execute_sql` lets the caller execute database queries that can read any data that IAM and database permissions allow access to. When you create an agent that accesses data in a multi-tenant application without a trusted human in the loop, you might need to limit data access further.

To make sure that the agent can only read subsets of the data that it has access to, we recommend that you create custom tools using a framework like [MCP Toolbox for Databases](https://github.com/googleapis/mcp-toolbox) . For more information, see [Prebuilt vs. Custom Tools](https://mcp-toolbox.dev/dev/documentation/getting-started/#prebuilt-vs-custom-configs) .

For example, imagine that your database stores orders for all end users in the `Orders` table. You're developing a chat agent that interacts with users and can look up their orders. The chat agent has permission to read the entire `Orders` table, but one end user must not be able to request information about another user's orders.

In an unsafe scenario, you equip the agent with only an `execute_sql` tool, creating a risk for a data leak. A malicious user can trick the agent into reading and returning other users' orders. Instructing the agent to enforce the access rules is typically not sufficient to protect the data.

In a safe scenario, you give the agent a more specific custom tool—like `lookup_active_order` —where the identity of the user in the query filter is set outside of the agent's control.

## Security and safety configurations

Spanner provides Model Armor to enforce safety boundaries at the platform level. You must enable and configure these settings.

### Enable Model Armor

Use the Google Cloud CLI to configure Model Armor floor settings for Google Cloud MCP servers. These settings help protect your MCP tools against known attack vectors like malicious URIs and dangerous content.

To enable Model Armor floor-setting enforcement for Google Cloud MCP servers, use the [`gcloud model-armor floorsettings update` command](https://docs.cloud.google.com/sdk/gcloud/reference/model-armor/floorsettings/update) :

```bash
gcloud model-armor floorsettings update \
--full-uri='projects/PROJECT_ID/locations/global/floorSetting' \
--enable-floor-setting-enforcement=TRUE \
--add-integrated-services=GOOGLE_MCP_SERVER \
--google-mcp-server-enforcement-type=INSPECT_AND_BLOCK \
--enable-google-mcp-server-cloud-logging \
--malicious-uri-filter-settings-enforcement=ENABLED \
--add-rai-settings-filters='[{"confidenceLevel": "MEDIUM_AND_ABOVE", "filterType": "DANGEROUS"}]'
```

Replace `PROJECT_ID` with the ID of your Google Cloud project.

For more information and examples, see [Configure Model Armor protection for MCP on Google Cloud](https://docs.cloud.google.com/model-armor/model-armor-mcp-google-cloud-integration#:~:text=To%20protect%20your%20MCP%20tool,See%20the%20following%20example%20command:) .

### Detect and de-identify sensitive data

Model Armor integrates with Sensitive Data Protection to detect and redact or mask personally identifiable information (PII) and other sensitive data before it's returned to the user, even if the model is compromised. Configure both a Sensitive Data Protection [`InspectTemplate`](https://docs.cloud.google.com/sensitive-data-protection/docs/creating-templates-inspect) and a [`DeidentifyTemplate`](https://docs.cloud.google.com/sensitive-data-protection/docs/creating-templates-deid) .

To apply an `InspectTemplate` and a `DeidentifyTemplate` to your Model Armor floor settings, use the `gcloud model-armor floorsettings update` command:

```bash
gcloud model-armor floorsettings update \
    --full-uri='projects/PROJECT_ID/locations/global/floorSetting' \
    --advanced-config-inspect-template='projects/PROJECT_ID/locations/LOCATION/inspectTemplates/INSPECT_TEMPLATE_ID' \
    --advanced-config-deidentify-template='projects/PROJECT_ID/locations/LOCATION/deidentifyTemplates/DEIDENTIFY_TEMPLATE_ID'
```

Replace the following:

- `PROJECT_ID` : the ID of your Google Cloud project.
- `LOCATION` : the Google Cloud location of your templates. Use `global` for floor settings, because regional templates only apply when a request is sanitized in that region.
- `INSPECT_TEMPLATE_ID` : the ID of your Sensitive Data Protection `InspectTemplate` .
- `DEIDENTIFY_TEMPLATE_ID` : the ID of your Sensitive Data Protection `DeidentifyTemplate` .

## Auditing and observability

Visibility into agent actions is crucial for post-incident analysis and detection of compromised agents.

### Implement a data recovery strategy

While layered controls like IAM and database-native roles are designed to prevent destructive actions, you must have a recovery plan in case those defenses fail. A compromised or naive agent with write permissions (an "Agent-Only" risk) might be tricked into executing a destructive command like `DROP TABLE` or corrupting data.

Your primary defense against this scenario is a robust recovery strategy.

Nearly all Data Cloud products provide features for data recovery, either through traditional backups, point-in-time recovery (PITR), or data snapshots. You are responsible for enabling and configuring these features.

| **Product**                  | **Backup and recovery mechanisms**                                                                                                                                                                     |
|------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Cloud SQL                    | Supports both on-demand and automated backups, allowing you to restore an instance to a previous state. It also supports Point-in-Time Recovery (PITR).                                                |
| AlloyDB                      | Provides continuous backup and recovery by default. This enables PITR with microsecond granularity, allowing you to restore a cluster to any time in your retention window.                            |
| BigQuery                     | Data recovery is achieved using "Time Travel," which lets you access and restore data from any point in the last 7 days. For longer-term retention, you can create Table Snapshots.                    |
| Spanner                      | Supports both on-demand backups and PITR.                                                                                                                                                              |
| Firestore                    | Supports automated backups that let you restore a database to a previous state. It also offers PITR to protect against accidental deletions or writes. Both of these features are disabled by default. |
| Bigtable                     | Supports on-demand and automated backups. These backups are fully managed and can be restored to a new table.                                                                                          |
| Oracle Database@Google Cloud | Supports automated backups and PITR.                                                                                                                                                                   |

### Enable Cloud Audit Logs

Make sure that [Data Access audit logs](https://docs.cloud.google.com/logging/docs/audit#data-access) are enabled for MCP as well as all relevant Google Cloud services like BigQuery, Cloud SQL, AlloyDB, Firestore, Spanner, and Oracle Database@Google Cloud. By default, only [Admin Activity audit logs](https://docs.cloud.google.com/logging/docs/audit#admin-activity) are enabled. Data Access audit logs record every read and write operation performed by the agent. For more information, see [Data access audit logs for MCP](https://docs.cloud.google.com/mcp/audit-logging#data-access-audit-logs-for-mcp) .

### Audit sensitive actions

[Configure alerts in Cloud Logging](https://docs.cloud.google.com/logging/docs/alerting/log-based-alerts) to detect anomalous or high-risk actions. The Logs Explorer query identifies service accounts performing *data write* operations in Firestore, for example, which is a common target for exfiltration or destructive attacks:

```
resource.type="firestore_database"
# Filter for data write operations
AND protoPayload.methodName="google.firestore.v1.Firestore.Commit"
# Ensure the caller is an agent service account (modify regex as needed)
AND protoPayload.authenticationInfo.principalEmail=~".*@.*.gserviceaccount.com"
# Exclude expected system calls to reduce noise
AND NOT protoPayload.authenticationInfo.principalEmail=~"system-managed-service-account"
```

### Use agent-specific logging

In addition to Cloud Audit Logs, make sure that your application code logs the following data for every agent decision:

- **Tool execution:** the MCP tool that was called.
- **Raw command:** the exact command—for example, a `SQL` query or document path—generated by the LLM.
- **Final action:** whether the action is executed (Agent-Only model) or approved (Human-in-the-Middle). For more information, see [Understand agent use](https://docs.cloud.google.com/mcp/ai-security-safety#understand-agent-use) .
- **User and session ID:** the identifier for the end user who initiated the request.
