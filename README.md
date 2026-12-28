# k8s-rules-engine
Suncoast Systems enterprise rules engine installation

## Persistence and authoring boundary

This deployment is the rebuildable, rules-only KIE execution tier. Its Yugabyte
database, Workbench `.niogit` volume, and Maven cache are platform state, not an
authoritative home for customer or application data.

- Executable DRL/DMN and Java fact contracts are authored only in each rules
  application's Git repository and published as versioned KJARs.
- Business Central is an operational inspection surface. Do not author or save
  rules in Workbench; GitOps reconciliation resets imported repositories to
  their configured Git branches.
- User-configured rule data, versions, evaluation inputs, returned decisions,
  and business audit history belong to the owning application's durable
  database. Applications pass that data to KIE as facts and persist results.
- Rules-only KJARs use `audit-mode=NONE`, `persistence-mode=NONE`, and
  `runtime-strategy=PER_REQUEST`. They must not contain BPMN or CMMN assets.
- Direct KJAR database access is allowed only for an explicitly reviewed,
  non-latency-sensitive application-owned datasource. It is not the default
  configuration pattern.

The installed KIE image still includes BPM and case-management extensions for
the existing management/query surface. No durable process, task, timer, case,
or work-item state may be introduced into this deployment. When a concrete
workflow requires those capabilities, create a separately named KIE deployment
with its own durable external PostgreSQL database, server IDs, routes, backup,
and recovery tests. Do not convert this shared rules tier in place.

## License

Copyright (c) 2025 Dotcom Row

Original work in this repository is licensed under the
[GNU Affero General Public License, version 3 only](LICENSE) (`AGPL-3.0-only`).
Third-party materials and files with separate license notices retain their own terms.

Earlier versions distributed under the MIT License remain available under those terms.
