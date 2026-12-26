# Knowledge Provenance and Operational Context

## Purpose

The product description emphasizes source provenance and operational context. This document records what those concepts need to mean for discovery; it does not define an implemented metadata schema.

## Source provenance

A future knowledge record should make its origin understandable. Relevant source categories may include source documents, recorded settings, troubleshooting notes, and operator-contributed expertise, but the supported source types and verification process have not been selected.

Discovery must determine:

- how a source is identified and attributed;
- how direct source material is distinguished from summary, interpretation, or recollection;
- how source revisions and superseded material are represented;
- how conflicting sources are surfaced;
- which roles may verify, approve, amend, or retire a knowledge record.

## Operational context

Knowledge about a machine setting or process may depend on the equipment, asset configuration, product/process variant, operating mode, site, time period, or other conditions. Which contextual fields matter is domain-specific and remains open.

A future record should not present a setting or process note as universally applicable when its context is unknown or narrower than the reader's situation.

## Freshness and lifecycle

The freshness policy must distinguish current, historical, superseded, unverified, and disputed information. The update cadence, expiry rules, review triggers, and ownership model have not been established.

## Integrity and governance

Before real plant knowledge is stored, define confidentiality, ownership, access control, retention, deletion, auditability, backup, export, and incident handling. Public examples and tests must use synthetic data only.

## No operational authorization

A knowledge record is not an approved work instruction unless the relevant site governance explicitly establishes that status. The workspace concept does not authorize or execute equipment changes or production actions.
