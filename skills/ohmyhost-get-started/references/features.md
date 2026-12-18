# Platform feature index

Generated from the canonical feature registry for Claude remote plugins. Read the linked Skill for full workflows, or inspect exact schemas and arguments in `tools/list`.

## Identity & workspaces

| Feature                                           | Remote MCP tools                                            | Skill                                                                                                                    |
| ------------------------------------------------- | ----------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| **Accounts, logins, API keys and client consent** | `identity_get`, `connection_revoke`                         | [ohmyhost-get-started](../SKILL.md), [ohmyhost-troubleshoot-deployment](../../ohmyhost-troubleshoot-deployment/SKILL.md) |
| **Workspaces (organizations)**                    | `workspace_setup`                                           | [ohmyhost-get-started](../SKILL.md)                                                                                      |
| **Workspace connected MCP clients**               | `workspace_connections_list`, `workspace_connection_revoke` | [ohmyhost-get-started](../SKILL.md)                                                                                      |
| **Workspace and project audit events**            | `audit_events_list`                                         | [ohmyhost-get-started](../SKILL.md)                                                                                      |
| **Customer feedback and reply tracking**          | `feedback_submit`, `feedback_status`                        | [ohmyhost-get-started](../SKILL.md), [ohmyhost-troubleshoot-deployment](../../ohmyhost-troubleshoot-deployment/SKILL.md) |

## Projects & lifecycle

| Feature                                             | Remote MCP tools                             | Skill                                                                                  |
| --------------------------------------------------- | -------------------------------------------- | -------------------------------------------------------------------------------------- |
| **Project creation, discovery and Dev environment** | `project_list`, `project_create` (+3)        | [ohmyhost-get-started](../SKILL.md), [ohmyhost-deploy](../../ohmyhost-deploy/SKILL.md) |
| **Project handles (`*.check.omh.st`)**              | `project_handle_check`, `project_handle_set` | [ohmyhost-deploy](../../ohmyhost-deploy/SKILL.md)                                      |
| **Project context and shared notes**                | `project_context_get`, `project_notes_set`   | [ohmyhost-deploy](../../ohmyhost-deploy/SKILL.md)                                      |
| **Project data isolation and Dev resets**           | `project_data_plan`, `project_data_change`   | [ohmyhost-deploy](../../ohmyhost-deploy/SKILL.md)                                      |
| **Project deletion**                                | `delete_plan`, `delete_execute`              | [ohmyhost-deploy](../../ohmyhost-deploy/SKILL.md)                                      |
| **Powered by ohmyho.st flag**                       | `powered_by_flag_get`, `powered_by_flag_set` | [ohmyhost-deploy](../../ohmyhost-deploy/SKILL.md), [ohmyhost-get-started](../SKILL.md) |

## Source, previews & deploy

| Feature                                                          | Remote MCP tools                                                     | Skill                                                                                                                                                             |
| ---------------------------------------------------------------- | -------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Managed source repository and snapshot uploads**               | `source_initialize`, `source_get` (+10)                              | [ohmyhost-deploy](../../ohmyhost-deploy/SKILL.md), [ohmyhost-get-started](../SKILL.md)                                                                            |
| **GitHub connection, repository linking and auto-deploy**        | `github_connect`, `github_status` (+4)                               | [ohmyhost-deploy](../../ohmyhost-deploy/SKILL.md), [ohmyhost-get-started](../SKILL.md)                                                                            |
| **Live Previews and guest preview drafts**                       | `preview_get`, `preview_open` (+3)                                   | [ohmyhost-deploy](../../ohmyhost-deploy/SKILL.md), [ohmyhost-deploy/preview.md](../../ohmyhost-deploy/references/preview.md), [ohmyhost-get-started](../SKILL.md) |
| **Protected Dev access and share links**                         | `project_dev_share_link_get`, `project_dev_share_link_rotate` (+3)   | [ohmyhost-deploy](../../ohmyhost-deploy/SKILL.md), [ohmyhost-deploy/preview.md](../../ohmyhost-deploy/references/preview.md)                                      |
| **Optional Prod default URL and Live Preview access protection** | `project_prod_share_link_get`, `project_prod_share_link_rotate` (+8) | [ohmyhost-deploy](../../ohmyhost-deploy/SKILL.md), [ohmyhost-deploy/preview.md](../../ohmyhost-deploy/references/preview.md)                                      |
| **Build planning, deployments, promotion, rollback and logs**    | `deployment_plan`, `deployment_create` (+8)                          | [ohmyhost-deploy](../../ohmyhost-deploy/SKILL.md), [ohmyhost-troubleshoot-deployment](../../ohmyhost-troubleshoot-deployment/SKILL.md)                            |
| **Durable operations and reconciliation**                        | `operation_get`, `operation_reconcile`                               | [ohmyhost-deploy](../../ohmyhost-deploy/SKILL.md), [ohmyhost-troubleshoot-deployment](../../ohmyhost-troubleshoot-deployment/SKILL.md)                            |

## Databases & recovery

| Feature                                                       | Remote MCP tools                                     | Skill                                                                                                                                      |
| ------------------------------------------------------------- | ---------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| **Managed Postgres compute, migrations, tables and SQL**      | `database_migrate`, `database_compute_set` (+7)      | [ohmyhost-deploy/database-setup.md](../../ohmyhost-deploy/references/database-setup.md), [ohmyhost-deploy](../../ohmyhost-deploy/SKILL.md) |
| **Direct Postgres access credentials**                        | `database_access_list`, `database_access_revoke`     | [ohmyhost-deploy/database-setup.md](../../ohmyhost-deploy/references/database-setup.md)                                                    |
| **Database watches, webhooks and scheduled SQL jobs**         | `database_watch_create`, `database_watch_list` (+15) | [ohmyhost-deploy/database-setup.md](../../ohmyhost-deploy/references/database-setup.md)                                                    |
| **Password-encrypted SQL exports**                            | `project_export_get`                                 | [ohmyhost-get-started](../SKILL.md)                                                                                                        |
| **Scoped PostgreSQL Data Grants & Schema-Only Introspection** | `database_grant_list`, `database_grant_create` (+9)  | [ohmyhost-deploy/database-setup.md](../../ohmyhost-deploy/references/database-setup.md)                                                    |

## Domains & mail

| Feature                                                      | Remote MCP tools                                                              | Skill                                                                                                                                  |
| ------------------------------------------------------------ | ----------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| **Custom domains and Cloudflare DNS consent**                | `domain_cloudflare_authorize`, `domain_cloudflare_status` (+5)                | [ohmyhost-deploy](../../ohmyhost-deploy/SKILL.md)                                                                                      |
| **Transactional email, shared senders and inbound webhooks** | `workspace_mail_domains_list`, `workspace_mail_domain_create` (+17)           | [ohmyhost-deploy](../../ohmyhost-deploy/SKILL.md), [ohmyhost-troubleshoot-deployment](../../ohmyhost-troubleshoot-deployment/SKILL.md) |
| **Application domain identity proofs**                       | `application_domain_identity_get`, `application_domain_identity_declare` (+5) | [ohmyhost-deploy](../../ohmyhost-deploy/SKILL.md)                                                                                      |

## Auth, secrets & integrations

| Feature                                                                                          | Remote MCP tools                                                   | Skill                                                                                  |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------ | -------------------------------------------------------------------------------------- |
| **Environment secrets and protected secret forms**                                               | `secrets_list`, `secret_input_request` (+2)                        | [ohmyhost-deploy](../../ohmyhost-deploy/SKILL.md), [ohmyhost-get-started](../SKILL.md) |
| **Omh Native Auth (end-user auth, OAuth providers & users)**                                     | `native_auth_config_get`, `native_auth_config_set` (+11)           | [ohmyhost-deploy](../../ohmyhost-deploy/SKILL.md)                                      |
| **Make SaaS connections and brokered actions**                                                   | `integration_connection_begin`, `integration_connection_list` (+7) | [ohmyhost-get-started](../SKILL.md)                                                    |
| **Team Company Login via BYO Cloudflare Access, Groups, Bundles, Onboarding & Workspace Portal** | `company_access_provider_get`, `company_access_provider_set` (+19) | [ohmyhost-deploy](../../ohmyhost-deploy/SKILL.md)                                      |

## Compute, storage & AI

| Feature                                               | Remote MCP tools                                                  | Skill                                                                                                                                                                                                             |
| ----------------------------------------------------- | ----------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Project container jobs (EU)**                       | `container_job_version_publish`, `container_job_version_get` (+6) | [ohmyhost-build-portable-app/container-jobs.md](../../ohmyhost-build-portable-app/references/container-jobs.md)                                                                                                   |
| **Managed AI gateway (OpenAI-compatible & realtime)** | Hosted runtime bindings                                           | [ohmyhost-deploy](../../ohmyhost-deploy/SKILL.md)                                                                                                                                                                 |
| **Managed R2 object storage gateway**                 | Hosted runtime bindings                                           | [ohmyhost-deploy](../../ohmyhost-deploy/SKILL.md)                                                                                                                                                                 |
| **Managed Browser PDF rendering**                     | Hosted runtime bindings                                           | [ohmyhost-build-portable-app/browser-pdf.md](../../ohmyhost-build-portable-app/references/browser-pdf.md)                                                                                                         |
| **Browser location access**                           | Hosted runtime bindings                                           | [ohmyhost-build-portable-app](../../ohmyhost-build-portable-app/SKILL.md), [ohmyhost-deploy](../../ohmyhost-deploy/SKILL.md), [ohmyhost-troubleshoot-deployment](../../ohmyhost-troubleshoot-deployment/SKILL.md) |
| **Scheduled Worker crons**                            | Hosted runtime bindings                                           | [ohmyhost-deploy](../../ohmyhost-deploy/SKILL.md)                                                                                                                                                                 |

## Billing & usage

| Feature                                             | Remote MCP tools                                       | Skill                               |
| --------------------------------------------------- | ------------------------------------------------------ | ----------------------------------- |
| **Billing, credits, referrals and project budgets** | `billing_checkout_create`, `billing_checkout_get` (+9) | [ohmyhost-get-started](../SKILL.md) |

## Developer & agent surfaces

| Feature                                     | Remote MCP tools                                                                                    | Skill                               |
| ------------------------------------------- | --------------------------------------------------------------------------------------------------- | ----------------------------------- |
| **Master Tool Contract API reference tool** | `api_reference`                                                                                     | [ohmyhost-get-started](../SKILL.md) |
| **Interactive MCP App views (SEP-1865)**    | interactive MCP App views (`app-card`, `my-apps`, `publish-status`, `data-table`, `action-handoff`) | [ohmyhost-get-started](../SKILL.md) |

## Logs & diagnostics

| Feature                                                                 | Remote MCP tools                                     | Skill                                                                               |
| ----------------------------------------------------------------------- | ---------------------------------------------------- | ----------------------------------------------------------------------------------- |
| **Customer outbound telemetry stream, sinks, and availability monitor** | `telemetry_events_list`, `telemetry_sinks_list` (+4) | [ohmyhost-troubleshoot-deployment](../../ohmyhost-troubleshoot-deployment/SKILL.md) |
