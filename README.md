# PlantLoreForge

**Industrial plant-knowledge workspace that captures and retrieves machine settings, process know-how, troubleshooting history, and operator expertise with source provenance and operational context.**

PlantLoreForge explores a workspace for preserving and retrieving knowledge used in industrial plant operations. The concept covers machine settings, process know-how, troubleshooting history, and operator expertise, with attention to where knowledge came from and the operational context in which it applies.

This repository is at the product-discovery and documentation stage. It does **not** establish an implemented knowledge platform, plant integration, production data pipeline, or operational control capability.

## Product direction

The bounded concept includes four knowledge categories:

- **Machine settings:** knowledge about machine settings, with the source and operating context needed to interpret them.
- **Process know-how:** process knowledge and the conditions under which it is applicable.
- **Troubleshooting history:** prior troubleshooting knowledge and the context in which it was recorded.
- **Operator expertise:** knowledge captured from operator experience, with appropriate source attribution and context.

The repository description also establishes two cross-cutting requirements: **source provenance** and **operational context**. Exact metadata, workflows, roles, and validation rules remain open.

## Provenance and context

Knowledge should not be detached from its source or presented as universally applicable. A future design must distinguish verified source material, attributed experience, assumptions, stale information, and unresolved conflicts. The required source model, approval process, freshness policy, and access controls have not been defined.

## Operational authority boundary

The concept is a knowledge workspace, not a control system. It does not claim to write machine settings, change process parameters, operate equipment, or authorize production changes. Any operational change remains subject to existing site procedures and authorized personnel.

## Current status

The work in this repository is documentation and product discovery. No CMMS, MES, SCADA, ERP, historian, sensor, PLC, or other plant-system integration is established. No AI search, recommendation engine, predictive-maintenance function, or automated control is claimed.

See [product overview](docs/product-overview.md), [capability scope](docs/capability-scope.md), [knowledge provenance and context](docs/knowledge-provenance-and-context.md), and the [execution specification](docs/EXECUTION-SPECIFICATION.md).

## Product documentation

- [Product overview](docs/product-overview.md)
- [Capability scope and boundaries](docs/capability-scope.md)
- [Knowledge provenance and operational context](docs/knowledge-provenance-and-context.md)
- [Hypothesized workflows](docs/user-journeys.md)
- [Product discovery questions](docs/product-discovery-questions.md)
- [Execution specification](docs/EXECUTION-SPECIFICATION.md)
- [Documentation index](docs/product-documentation-index.md)
- [Product positioning](docs/project-positioning.md)

## Repository engineering baseline

The inherited engineering baseline and agent-work governance remain available while product requirements are discovered.

- The canonical public Agent Skills catalog is at [.agents/skills/README.md](.agents/skills/README.md).
- Repository-specific agent guidance is in [AGENTS.md](AGENTS.md).
- The inherited Pending Work recovery contract is documented in [docs/architecture/pending-work-recovery.md](docs/architecture/pending-work-recovery.md); it describes repository engineering workflow, not a plant-knowledge capability.
- The Gateway operation-routing contract is documented in [docs/gateway-operation-routing.md](docs/gateway-operation-routing.md). The central Gateway uses an Issue Inbox; the authenticated GitHub integration can create and read Issues for request transport, so the absence of a dedicated Gateway tool is not a tooling blocker.
- The original template README and positioning are preserved at [docs/bootstrap-template-reference.md](docs/bootstrap-template-reference.md) and [docs/bootstrap-template-positioning.md](docs/bootstrap-template-positioning.md).

## Public-data discipline

Use synthetic examples only. Do not publish proprietary machine settings, process parameters, site or asset identifiers, confidential operating procedures, production incidents, personnel details, or restricted troubleshooting records. Define ownership, classification, access, retention, review, and deprecation rules before real operational knowledge is introduced.

## License

This repository is licensed under the MIT License. See [LICENSE](LICENSE).
