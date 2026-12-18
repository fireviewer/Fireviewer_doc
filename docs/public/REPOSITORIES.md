# Repository and publication guide

## Authoritative locations

- `fireviewer/Fireviewer_doc` is the canonical public project description.
- The FireViewer Hugging Face organisation is authoritative for hosted model, dataset and measured-map artifacts and their immutable revisions.
- Each component repository is authoritative for its own source; shared contracts belong in `fireviewer-contracts`.
- The backend is authoritative for durable incident identity, review decisions, revisions and publication state.

A repository, image or model being present does not prove that a complete real-data path is enabled, accepted or scientifically qualified. Use [ORGANISATION.md](ORGANISATION.md) for canonical commit routing and [STATUS.md](STATUS.md) for dated acceptance boundaries.

## Current repository inventory

The FireViewer organisation lists eleven repositories as of 18 December 2026. Four are public and seven have restricted access. The versions below are declared by the source packages. See [status and acceptance](STATUS.md) for deployment evidence.

| Repository | Responsibility | Access / source version |
| --- | --- | --- |
| [`.github`](https://github.com/fireviewer/.github) | Organisation profile and contribution policies | Public |
| [`Fireviewer_doc`](https://github.com/fireviewer/Fireviewer_doc) | Project documentation, governance and research results | Public |
| [`fireviewer-contracts`](https://github.com/fireviewer/fireviewer-contracts) | Shared schemas, fixtures and Python/TypeScript contracts | Public · 0.1.3 |
| [`fireviewer-fire-state`](https://github.com/fireviewer/fireviewer-fire-state) | State calculation, fusion, calibration and evaluation | Public · 0.1.3 |
| `fireviewer-data` | Local evidence collection, qualification and incident exports | Restricted · 0.2.73 |
| `fireviewer-deterministic-perimeter` | Local perimeter reconstruction, checkpoints and SIM packages | Restricted · 0.1.0 |
| `fireviewer-simulation` | Import validation and replay via an external Map Builder / SIM instance | Restricted · 0.1.0 |
| `fireviewer-backend` | Incident records, accounts, permissions, review, audit and publication | Restricted · 0.1.6 |
| `fireviewer-frontend` | Web consultation, contribution, administration and review; historical atlas | Restricted · 1.0.4 |
| `fireviewer-association-site` | Institutional website | Restricted |
| `fireviewer-education-game` | Educational game for fictional crises, separate from scientific replay | Restricted · design and development |

The [first public source release](OPEN_SOURCE.md) records the September 2026 scope. The [repository notes](repositories/README.md) identify current and historical references.

## Responsibility boundary

The UWD Map Builder produces versioned geographic packages. It does not own FireViewer incidents, evidence, users, model decisions or publication state.

FireViewer attaches requests to existing incidents, controls access and dispatch, pins the builder package or image revision, validates returned artifacts and retains review decisions and publication authority.

Terrain packages can be published automatically after technical acceptance. Sensitive AI/LLM results retain human validation. These distinct publication paths must not be collapsed into either “everything is automatic” or “every terrain package requires an AI review”.

For local package-based replay, FireViewer Simulation uses the separately managed Map Builder / SIM engine and the map package referenced by the Perimeter export, not the web atlas. The educational game imports exported Map Builder maps and uses its own rules. The historical atlas is a separate consultation surface, outside the current development priorities.

## Historical repositories — not active components

The following repositories were removed from GitHub on 9 September 2026. One verified compact archive is retained per repository, including Git history and available issue/PR/release metadata. See [current organisation](ORGANISATION.md).

| Retired repository | Replacement or destination | Retention |
| --- | --- | --- |
| `fireviewer/fireviewer-spatial` | UWD producer, FV contracts and readers of accepted packages | Verified offline archive. |
| `fireviewer/fireviewer-sdg` | Useful helpers in model-lab; former Blender/Omniverse chains removed from the active scope | Verified offline archive. |
| `fireviewer/models` | Canonical registry in `fireviewer-model-lab` | Verified offline archive. |

Archives serve provenance, compatibility and recovery. They must not receive new product logic. Their documented restoration checks are not a claim that they were restored again during this documentation review.

The [historical notes](repositories/README.md#fiches-de-septembre-2026) retain the earlier worker, orchestration, vision and infrastructure references. Their absence from the December GitHub inventory leaves local archives and consumer dependencies to be assessed separately.

## Hosted artifacts

The [Hugging Face guide](HUGGINGFACE.md) points to the public catalogue and records the relevant evaluation populations and revisions. Restricted artifacts retain their own access and source terms.


Real measured-map packages, model weights and datasets remain outside Git in designated artifact repositories. Their paths and revisions can be compatibility-sensitive and must not be reorganised without a migration.

Historical names can remain in immutable artifact identifiers when renaming would break provenance. They do not create a second active project. Current availability and runtime promotion require their own evidence, not an assumption based on an old listing.

## Documentation standard

Each maintained component should state its responsibility and non-goals, its inputs/outputs and versioned contracts, what is implemented versus accepted, its security/provenance/licensing boundaries, its validation commands and its compatibility-sensitive identifiers.

Status claims must identify their assessment date and scope. Repository ownership records technical stewardship; signed rights assignments are a separate matter. Preserve historical receipts instead of changing their dates to imply a new acceptance.

Operational runbooks, provider configuration, credentials, private evidence, local paths, raw validation logs and internal recovery tracking do not belong in the public documentation. See the [publication policy](../REPOSITORY_DOCUMENTATION_POLICY.md).

## Governance and ownership

The association FIRE-VIEWER provides administrative and financial stewardship for association-controlled resources. Technical development is currently maintainer-led.

Repository allocation does not replace an asset inventory, licence or signed assignment. Pre-association assets and UWD components remain subject to their explicit arrangements. This documentation update changes no licence or legal attribution.

Shared policies:

- [Contributing](https://github.com/fireviewer/.github/blob/main/CONTRIBUTING.md).
- [Code of Conduct](https://github.com/fireviewer/.github/blob/main/CODE_OF_CONDUCT.md).
- [Security](https://github.com/fireviewer/.github/blob/main/SECURITY.md).
- [Support](https://github.com/fireviewer/.github/blob/main/SUPPORT.md).

## Update rule

When code changes a public contract or component boundary, update this guide and the relevant architecture document in the same release window. A restructure or documentation cleanup must not be presented as proof that an unfinished functional path is complete.
