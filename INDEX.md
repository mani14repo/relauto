# Documentation Index

An index of every document in `docs/`. For installing and running OIP, start with the [README](../README.md).

## Getting started and usage

| Document | Description |
| --- | --- |
| [OPERATOR_GUIDE.md](OPERATOR_GUIDE.md) | For operators who produce OIP reports: exporting incidents from ServiceNow, running OIP, and handling output. |
| [DATA_INGESTION.md](DATA_INGESTION.md) | Every upload on the Data ingestion page: its formats, required columns, where each export comes from, and the messages you may see. |
| [CMDB_MAPPING_TICKET.md](CMDB_MAPPING_TICKET.md) | How to export the CMDB mapping ticket, what each sheet holds, the gap types, and how to fill it in for the CMDB team. |
| [QUESTIONS_FOR_CMDB_TEAM.md](QUESTIONS_FOR_CMDB_TEAM.md) | The open CMDB questions that decide what the mapping ticket reports: endpoint CIs, service links, unconfirmed columns, and blank-everywhere fields. |
| [KNOWN_DEFECTS_AND_TECH_DEBT.md](KNOWN_DEFECTS_AND_TECH_DEBT.md) | Known defects and technical debt in OIP, each with its source, priority and fix. |
| [REVIEWER_GUIDE.md](REVIEWER_GUIDE.md) | For support, SRE, PSE and incident governance reviewers who read OIP reports and decide what to follow up on. |
| [APPLICATION_HEALTH_CHECKS.md](APPLICATION_HEALTH_CHECKS.md) | How to check the deployed service is healthy (the web process, the database, the ServiceNow live load and the scheduled jobs), with what a healthy result looks like and the checklists for after a deployment and each day. |
| [PRODUCTION_FAILURES_RUNBOOK.md](PRODUCTION_FAILURES_RUNBOOK.md) | Common failures of the deployed service (CAP, scheduled jobs, the UI, uploads, reliability assessment) with the checks and fixes. | For support, SRE, PSE and incident governance reviewers who read OIP reports and decide what to follow up on. |
| [COMMAND_REFERENCE.md](COMMAND_REFERENCE.md) | Every command for running OIP, organized by AI provider, mode and options. |

## Architecture and deployment

| Document | Description |
| --- | --- |
| [ARCHITECTURE.md](ARCHITECTURE.md) | How OIP is built: components, incident flow, AI provider use, error handling, scale and data. |
| [BRANCHING_STRATEGY.md](BRANCHING_STRATEGY.md) | Branch, tag and release practice for this repository, the current state, and the recommended steps. |
| [SERVICENOW_API.md](SERVICENOW_API.md) | How OIP calls the ServiceNow API: the client, the tables read, when the calls happen, and how the UI reaches the data. |
| [INTEGRATIONS.md](INTEGRATIONS.md) | Every system OIP takes data from or sends data to, with the connection, the credentials and the code that does it. |
| [CONFIG_FILES.md](CONFIG_FILES.md) | Every file in `config/`: its purpose, its shape, the code that reads it, its environment override and its owner. |
| [NON_FUNCTIONAL_REQUIREMENTS.md](NON_FUNCTIONAL_REQUIREMENTS.md) | Quality requirements (security, privacy, availability, recovery, performance, limits, scalability, observability, accessibility): what the code does today for each, the evidence and the gap. |
| [CMDB_CHECKLIST_COVERAGE.md](CMDB_CHECKLIST_COVERAGE.md) | The CMDB Field Checklist compared with what OIP reads and reports, the FSI application gaps, and how to probe the live instance. |
| [RELIABILITY_ASSESSMENT_AUTOMATION.md](RELIABILITY_ASSESSMENT_AUTOMATION.md) | How the reliability assessment runs: the pipeline and detectors, the AI checks and how an answer is verified, scoring and ratings, the completeness gate, sign-off, and operating it. |
| [RUNBOOK_AUTOMATION.md](RUNBOOK_AUTOMATION.md) | How runbooks are stored, generated from source material, reviewed against the Golden Pathway and industry bases, approved and tracked through design gaps. |
| [SECRETS_MANAGEMENT.md](SECRETS_MANAGEMENT.md) | Every secret OIP uses, where each is stored, how it reaches the process, what the code, image and logs must never contain, and how to rotate or respond to a leak. |
| [ACCESS_CONTROL.md](ACCESS_CONTROL.md) | How OIP identifies users and records writes, what is missing before production (no sign-in, no roles), the interim controls, and who reviews access. |
| [PERMISSIONS_MATRIX.md](PERMISSIONS_MATRIX.md) | The proposed permissions for each role across every capability, the access of each service identity, and the platform operations. |
| [CERTIFICATE_MANAGEMENT.md](CERTIFICATE_MANAGEMENT.md) | Where OIP makes TLS connections, which trust store each uses, the rule to keep verification on, certificate error messages, expiry checks and renewal. |
| [DEPLOYMENT_ARCHITECTURE.md](DEPLOYMENT_ARCHITECTURE.md) | Operator-workstation and scheduled-job deployment modes. |
| [CAP_DEPLOYMENT_ARCHITECTURE.md](CAP_DEPLOYMENT_ARCHITECTURE.md) | How OIP v2 is built, published and run as a container on CAP. |
| [CICD_JFROG_CAP.md](CICD_JFROG_CAP.md) | CI/CD procedure: GitHub Actions to JFrog Artifactory to CAP. |
| [CAP_PROD_RELEASE.md](CAP_PROD_RELEASE.md) | Promoting the image that passed nonprod to CAP production, with the `capctl` commands and the troubleshooting table. |
| [CAP_PROD_RELEASE_CAPUI.md](CAP_PROD_RELEASE_CAPUI.md) | The same promotion, step by step in the CAP UI, with the ServiceNow change steps and the rollback process. |
| [CAP_RESTART_BACKUP_RECOVERY.md](CAP_RESTART_BACKUP_RECOVERY.md) | Restarting OIP on CAP, what data must be backed up, and the restore procedures (`capctl` and `kubectl`). |
| [CAP_RESTART_BACKUP_RECOVERY_CAPUI.md](CAP_RESTART_BACKUP_RECOVERY_CAPUI.md) | The same restart, backup and recovery steps in the CAP UI, with the change-approval steps. |
| [Observability4OIP.md](Observability4OIP.md) | Using the CAP Grafana dashboard for OIP: how to reach it from the CAP service page. |
| [GATEWAY_COMPATIBILITY.md](GATEWAY_COMPATIBILITY.md) | Claude API compatibility when routing through the CVS LMS Gateway (AWS Bedrock). |

## Testing and acceptance

| Document | Description |
| --- | --- |
| [TEST_SUITE.md](TEST_SUITE.md) | Automated tests: how to run them, coverage by file, and model-accuracy checks on synthetic data. |
| [ACCEPTANCE_TESTS.md](ACCEPTANCE_TESTS.md) | Proposed acceptance test plan for using OIP on live ServiceNow incidents. |
| [SNYK_SCAN_FINDINGS.md](SNYK_SCAN_FINDINGS.md) | Every Snyk finding: its status, the reason for each fix or false positive, and the open issues. The companion spreadsheet is `SNYK_SCAN_FINDINGS.xlsx`. | Proposed acceptance test plan for using OIP on live ServiceNow incidents. |

## Product, governance and backlog

| Document | Description |
| --- | --- |
| [USER_STORY_BACKLOG.md](USER_STORY_BACKLOG.md) | User stories by epic with testable acceptance criteria and status. |
| [GOVERNANCE_OPERATING_MODEL.md](GOVERNANCE_OPERATING_MODEL.md) | How FSI REO teams use the application to govern ServiceNow record quality, and how it maps to policies and runbooks. |

## Dashboards and UI

| Document | Description |
| --- | --- |
| [OPS_PORTAL_UI_SPEC.md](OPS_PORTAL_UI_SPEC.md) | UI design spec for the operations intelligence portal, with widgets tagged live or gap. |
| [EARLY_SDLC_DETECTION_SPEC.md](EARLY_SDLC_DETECTION_SPEC.md) | Draft functional specification for finding reliability issues earlier: one application list, design gaps from runbooks, owned next steps, a design-stage assessment and a readiness view, with UI flow mocks. |
| [EARLY_SDLC_DELIVERY_PLAN.md](EARLY_SDLC_DELIVERY_PLAN.md) | Phased delivery plan for that specification: the order, design decisions, files, tests and a demo per phase, with each phase's status. |
| [FSI_DASHBOARD_GAP_ANALYSIS.md](FSI_DASHBOARD_GAP_ANALYSIS.md) | FSI Operations Dashboard proposed widgets compared against current OIP API and UI support. |
| [DASHBOARD_REVIEW_DELTA.md](DASHBOARD_REVIEW_DELTA.md) | Changes requested across the Nov 5-6, 2026 dashboard review sessions and current status. |
| [LT_MONTHLY_REVIEW.md](LT_MONTHLY_REVIEW.md) | Implementation notes for the `/lt-monthly-review` landing page (Nov 9, 2026 REO LT deck). |
| [JOURNEY_IMPACT_DELTA.md](JOURNEY_IMPACT_DELTA.md) | Planned changes to the PUMA journey dashboard from the Nov 10, 2026 reliability review. |
| [PUMA_SLI_SLO_BASELINE.md](PUMA_SLI_SLO_BASELINE.md) | How each PUMA SLI is calculated, baseline values, and rationale for proposed SLO targets. |

## Prompts and change records

| Document | Description |
| --- | --- |
| [PROMPT.md](PROMPT.md) | Original build prompt for the OIP incident-closure review tool. |
| [COMPARISON_PROMPT.md](COMPARISON_PROMPT.md) | Prompt for an AI agent to compare the original CVS OIP codebase with the new one. |
| [README_DELTA.md](README_DELTA.md) | Every change between the original OIP README and the current README. |
| [Instructions for Requesting Anthropic Key for Production.md](Instructions%20for%20Requesting%20Anthropic%20Key%20for%20Production.md) | How to request an Anthropic key for the production OIP environment, through the generative AI governance intake. | Every change between the original OIP README and the current README. |

## HTML reports

| Document | Description |
| --- | --- |
| [OIP Readiness Assessment.html](OIP%20Readiness%20Assessment.html) | OIP readiness assessment. |
| [OIPReqs Gap Analysis.html](OIPReqs%20Gap%20Analysis.html) | OIP requirements gap analysis. |

## Architecture maps (PNG)

These images are not referenced by any Markdown document.

| Image | |
| --- | --- |
| [OIP Architecture & Solution Map.png](OIP%20Architecture%20%26%20Solution%20Map.png) | OIP architecture and solution map. |
| [OIP Architecture and Reliability Automation Map.png](OIP%20Architecture%20and%20Reliability%20Automation%20Map.png) | OIP architecture and reliability automation map. |
| [Operational Intelligence Reliability Architecture.png](Operational%20Intelligence%20Reliability%20Architecture.png) | Operational intelligence reliability architecture. |
| [PUMA Underwriting Platform Architecture Map.png](PUMA%20Underwriting%20Platform%20Architecture%20Map.png) | PUMA underwriting platform architecture map. |
| [CI_CD Automation Engineering Pipeline.png](CI_CD%20Automation%20Engineering%20Pipeline.png) | CI/CD automation engineering pipeline. |

## Diagrams (SVG)

Each diagram is listed with the documents that embed it.

| Diagram | Used in |
| --- | --- |
| [cog_architecture.svg](cog_architecture.svg) | ARCHITECTURE, README_DELTA, README |
| [cog_architecture_original.svg](cog_architecture_original.svg) | Not referenced (original OIP architecture) |
| [cog_architecture_with_new_elements.svg](cog_architecture_with_new_elements.svg) | Not referenced (architecture with new elements) |
| [cog_overall_sequence.svg](cog_overall_sequence.svg) | ARCHITECTURE, USER_STORY_BACKLOG, README |
| [cog_main_sequence.svg](cog_main_sequence.svg) | ARCHITECTURE |
| [cog_main_wiring.svg](cog_main_wiring.svg) | ARCHITECTURE |
| [cog_main_options.svg](cog_main_options.svg) | COMMAND_REFERENCE, README |
| [cog_all_tool_options.svg](cog_all_tool_options.svg) | COMMAND_REFERENCE |
| [cog_environment_variables.svg](cog_environment_variables.svg) | COMMAND_REFERENCE, README |
| [cog_environment_variables_when_read.svg](cog_environment_variables_when_read.svg) | ARCHITECTURE, COMMAND_REFERENCE, README |
| [cog_loader_steps.svg](cog_loader_steps.svg) | ARCHITECTURE |
| [cog_required_field_checks.svg](cog_required_field_checks.svg) | ARCHITECTURE |
| [cog_review_pipeline_run.svg](cog_review_pipeline_run.svg) | ARCHITECTURE |
| [cog_review_incident_steps.svg](cog_review_incident_steps.svg) | ARCHITECTURE |
| [cog_notes_assessment_request.svg](cog_notes_assessment_request.svg) | ARCHITECTURE |
| [cog_notes_assessment_scoring.svg](cog_notes_assessment_scoring.svg) | ARCHITECTURE |
| [cog_tag_definitions_anatomy.svg](cog_tag_definitions_anatomy.svg) | ARCHITECTURE, USER_STORY_BACKLOG, README |
| [cog_tag_definitions_uses.svg](cog_tag_definitions_uses.svg) | ARCHITECTURE, README |
| [cog_tag_review_request.svg](cog_tag_review_request.svg) | ARCHITECTURE |
| [cog_tag_review_outcomes.svg](cog_tag_review_outcomes.svg) | ARCHITECTURE |
| [cog_tag_model_sklearn.svg](cog_tag_model_sklearn.svg) | ARCHITECTURE |
| [cog_tag_model_llm_comparison.svg](cog_tag_model_llm_comparison.svg) | ARCHITECTURE |
| [cog_llm_provider_layer.svg](cog_llm_provider_layer.svg) | ARCHITECTURE |
| [cog_llm_request_lifecycle.svg](cog_llm_request_lifecycle.svg) | ARCHITECTURE |
| [cog_rate_limit_logic.svg](cog_rate_limit_logic.svg) | ARCHITECTURE, README |
| [cog_rate_limit_timeline.svg](cog_rate_limit_timeline.svg) | ARCHITECTURE, README |
| [cog_report_writer_steps.svg](cog_report_writer_steps.svg) | ARCHITECTURE |
| [cog_report_workbook_layout.svg](cog_report_workbook_layout.svg) | ARCHITECTURE |
| [cog_flagged_incidents_columns.svg](cog_flagged_incidents_columns.svg) | ARCHITECTURE, REVIEWER_GUIDE |
| [cog_flagged_incidents_reading.svg](cog_flagged_incidents_reading.svg) | ARCHITECTURE, REVIEWER_GUIDE |
| [cog_run_details_sources.svg](cog_run_details_sources.svg) | ARCHITECTURE |
| [cog_run_details_uses.svg](cog_run_details_uses.svg) | ARCHITECTURE, OPERATOR_GUIDE |
| [cog_answer_key_columns.svg](cog_answer_key_columns.svg) | ARCHITECTURE |
| [cog_answer_key_uses.svg](cog_answer_key_uses.svg) | ARCHITECTURE, TEST_SUITE |
| [cog_score_report_flow.svg](cog_score_report_flow.svg) | ARCHITECTURE |
| [cog_score_report_per_incident.svg](cog_score_report_per_incident.svg) | ARCHITECTURE |
| [cog_synthetic_generator_flow.svg](cog_synthetic_generator_flow.svg) | ARCHITECTURE |
| [cog_synthetic_generator_content.svg](cog_synthetic_generator_content.svg) | ARCHITECTURE |
| [cog_workstation_deployment.svg](cog_workstation_deployment.svg) | DEPLOYMENT_ARCHITECTURE |
| [cog_workstation_run_procedure.svg](cog_workstation_run_procedure.svg) | DEPLOYMENT_ARCHITECTURE |
| [cog_scheduled_deployment.svg](cog_scheduled_deployment.svg) | DEPLOYMENT_ARCHITECTURE |
| [cog_scheduled_run_lifecycle.svg](cog_scheduled_run_lifecycle.svg) | DEPLOYMENT_ARCHITECTURE |
| [cog_cap_deployment.svg](cog_cap_deployment.svg) | CAP_DEPLOYMENT_ARCHITECTURE, CICD_JFROG_CAP |
