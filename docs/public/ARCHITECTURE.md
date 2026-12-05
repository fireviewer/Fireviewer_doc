# FireViewer public architecture

## Design objective

FireViewer turns heterogeneous wildfire observations into reviewable evidence
and versioned geographic representations. It is incident-centred: a photo,
article, satellite item or model output never becomes a published fact by
itself.

The architecture keeps the following classes distinct:

```text
source fact
observation
derived machine result
geographic hypothesis
FireViewer calculation
human decision
published representation
```

FireViewer does not predict future wildfire propagation.

## Autonomous research chain

```mermaid
flowchart LR
    DATA["Data · collect and qualify evidence"] -->|"Versioned incident export"| PERIM["Deterministic Perimeter · reconstruct and checkpoint"]
    ENV["Environmental layers and weather"] --> PERIM
    PERIM -->|"Verified SIM package"| REPLAY["Simulation · import and replay"]
    UWD["External Map Builder / SIM · map and solver"] --> REPLAY
```

Each step has a local entry point and exchanges versioned files. The chain can run without the FireViewer web API or a shared database. The Simulation command checks and replays a compatible package through an existing Map Builder / SIM instance. The simulator and generic cartography belong to that external component.

## Web application and shared libraries

The backend owns incident identity, durable evidence, permissions, human review, revisions and publication. The frontend consumes published artifacts and APIs for atlas, contribution and review. A connection between research results and the web publication process needs its own integration evidence.

| Component | Responsibility |
| --- | --- |
| `fireviewer-data` | Retrieval, normalisation, evidence qualification and versioned incident export. |
| `fireviewer-deterministic-perimeter` | Reconstructs from a Data export, environmental layers and weather. Produces dated checkpoints and a SIM package. |
| `fireviewer-simulation` | Validates import, controls replay and checks the resulting timeline and artifacts. |
| `fireviewer-contracts` | Versioned schemas and shared data contracts. |
| `fireviewer-fire-state` | State calculation, fusion, calibration and evaluation. |
| `fireviewer-backend` | Incident records, permissions, audit and publication. |
| `fireviewer-frontend` | Contribution, review and public 2D/3D exploration. |
| `unicornwhodev/map-builder` | External geographic package producer and SIM engine. |

## Evidence acquisition

The acquisition layer records source identity, retrieval time, publication or
availability time when known, rights, hashes and processing outcomes. Raw public
pages and media are not retained merely because they can be downloaded.

Historical reconstruction distinguishes:

- observation or acquisition time;
- provider publication or availability time;
- FireViewer retrieval time;
- the state cutoff being reconstructed.

A product found today is not silently treated as evidence that existed at an
earlier cutoff.

## Vision and geolocation

Vision models produce image-space observations. They do not create geographic
truth. Geolocation is a separate stage that can combine camera position and
accuracy, orientation, field of view, relief, roads, buildings, vegetation,
map references, orthophotography, Panoramax and previous reviewed states.

The current model catalogue focuses on standalone detectors and image-context classification. The v2.5 multi-model cascade is a historical experiment. A result must retain its uncertainty and the inputs used. Missing essential
camera or terrain information can lead to a larger candidate region, low
confidence or abstention.

## Supervision and human validation

Evidence qualification records support, contradictions, missing evidence and an acceptance, rejection or abstention. The original source and any proposed geometry remain traceable.

Sensitive machine-assisted results remain subject to human review. Publication
is a backend decision, not a model tool call.

## Part.4 fire-state calculation

Fire State produces dated `affected`, `active`, `observable` and uncertainty
representations from admissible evidence and a documented initialization. A
thermal footprint, camera intersection or model output contributes bounded
support; none becomes an exact perimeter automatically.

Checkpoints and revisions preserve parent identity, inputs, profile version and
lineage. Corrections append a new revision rather than rewriting the previous
state.

## Measured maps

Measured-map production is separate from incident reconstruction. The UWD Map
Builder receives an immutable geographic request and produces a versioned
package with terrain, viewer derivatives, manifests, provenance and validation
receipts.

FireViewer attaches an accepted package to an incident and retains access
control and publication authority. Wildfire evidence does not become a Map
Builder input, and a map package does not assert wildfire activity.

## Storage and trust boundaries

- External content is untrusted until bounded, attributed and hashed.
- Private evidence remains access-controlled.
- Model outputs are derived results, never source evidence.
- Simulation and synthetic data remain separate from real-event evidence.
- Git repositories contain source and reviewed fixtures, not credentials,
  private evidence, weights or produced map packages.
- Secrets and provider configuration remain outside source control.

## What this architecture does not claim

It does not claim real-time alerting, official incident status, emergency
command capability, autonomous publication, certified geographic accuracy or
future fire-spread prediction. Source code existing is not proof that a complete
real-data path is operational or scientifically qualified.
