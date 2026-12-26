# Capability Scope and Boundaries

This document separates the public concept from implementation claims and unresolved decisions.

## Established concept

| Dimension | Evidence-backed scope |
|---|---|
| Product category | Industrial plant-knowledge workspace. |
| Knowledge types | Machine settings, process know-how, troubleshooting history, operator expertise. |
| Core actions | Capture and retrieve knowledge. |
| Cross-cutting requirements | Source provenance and operational context. |

## Not established

- Target user roles, plant types, asset classes, or customer segments.
- Source systems, connectors, ingestion methods, or synchronization behavior.
- A search engine, semantic retrieval, AI assistant, recommendation system, or ranking method.
- Machine-setting schemas, process models, troubleshooting taxonomies, or knowledge graph.
- Approval, review, verification, freshness, supersession, and deprecation workflows.
- Access-control, identity, data classification, retention, and audit architecture.
- CMMS, MES, SCADA, ERP, historian, PLC, sensor, or other plant-system integrations.
- Predictive maintenance, automated diagnosis, process optimization, or production control.

## Operational authority boundary

Knowledge presented by a workspace is not automatically an approved instruction. The concept does not authorize or execute equipment changes, machine-setting writes, process-parameter changes, or production actions. Any such action remains subject to the site's existing controlled procedures and authorized personnel.

## Evidence language

Use **planned** for proposed requirements, **implemented** only when repository code and tests demonstrate behavior, and **verified** only when defined acceptance evidence has passed. Do not infer operational suitability from passing software tests.
