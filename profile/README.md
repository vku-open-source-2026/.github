<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/synapseone-logo-dark.png">
    <img src="./assets/synapseone-logo-light.png" width="340" alt="Synapse Open DX-OS Ecosystem">
  </picture>
</p>

<h2 align="center">VKU Open Source 2026 — The Synapse DX-OS Ecosystem</h2>

<p align="center">
  Open-source 3-tier Digital Transformation Operating System (DX-OS) for cloud infrastructure, open data governance, smart-city operations, and disaster response.<br>
  Built at <strong>Vietnam–Korea University of Information and Communication Technology (VKU)</strong> for <strong>OLP Open Source Software 2026</strong>.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/license-Apache--2.0-blue" alt="Apache-2.0">
  <img src="https://img.shields.io/badge/open%20data-PDDL--1.0-brightgreen" alt="PDDL-1.0">
  <img src="https://img.shields.io/badge/ETSI-NGSI--LD%20v1.9-0EA5E9" alt="ETSI NGSI-LD v1.9">
  <img src="https://img.shields.io/badge/W3C-SOSA%20%2F%20SSN-14B8A6" alt="W3C SOSA / SSN">
  <img src="https://img.shields.io/badge/OASIS-CAP%201.2-F97316" alt="OASIS CAP 1.2">
  <a href="https://synapseone.space"><img src="https://img.shields.io/badge/Tier%201-synapseone.space-0A72C4" alt="SynapseOne"></a>
  <a href="https://synapsedx.sbs"><img src="https://img.shields.io/badge/Tier%202-synapsedx.sbs-075985" alt="SynapseDX"></a>
  <a href="https://synapsecity.sbs"><img src="https://img.shields.io/badge/Tier%203-synapsecity.sbs-1D4ED8" alt="SynapseCity"></a>
  <a href="https://sos.synapsecity.sbs"><img src="https://img.shields.io/badge/Tier%203-sos.synapsecity.sbs-EA580C" alt="SynapseCitySOS"></a>
</p>

---

## Three-Tier DX-OS Architecture

Every product in the Synapse family obeys a strict **top-down contract** (`Tier 3 → Tier 2 → Tier 1`) with zero database sharing or lateral service coupling. **SynapseOne (Tier 1)** acts as a unified dual-plane foundation—powering backend data/runtime primitives via `:8080` while publishing zero-inbound isolated Tier-2 and Tier-3 deployments over **Synapse Tunnel** (`WSS`):

<p align="center">
  <img src="./assets/architecture-light.png" width="100%" alt="Synapse DX-OS 3-Tier Isolated Architecture">
</p>

## Repositories

| Repository | Tier | Role | Live Deployment | Artifacts |
| :--- | :---: | :--- | :--- | :--- |
| [**SynapseOne**](https://github.com/vku-open-source-2026/SynapseOne) | **Tier 1** | Open PaaS: API gateway, IAM, document/KV/queue/stream/OLAP/S3 data cluster, NGSI-LD & workflows | [synapseone.space](https://synapseone.space)<br>[cloud.synapseone.space](https://cloud.synapseone.space) | `@synapseone/sdk` (npm)<br>`@synapseone/cli` (npm)<br>`synapseone-sdk` (PyPI)<br>Go & Rust SDKs · GHCR |
| [**SynapseDX**](https://github.com/vku-open-source-2026/SynapseDX) | **Tier 2** | Reusable **H-D-P-I** capability contract, open-data catalog, HITL approvals & unified workspace | [synapsedx.sbs](https://synapsedx.sbs)<br>[synapsedx.sbs/workspace](https://synapsedx.sbs/workspace) | `@synapsedx/capabilities`<br>`synapsedx` (Rust)<br>GHCR images |
| [**SynapseCity**](https://github.com/vku-open-source-2026/SynapseCity) | **Tier 3** | Urban infrastructure GIS registry, citizen incident reporting, IoT sensors & community GIS portal | [synapsecity.sbs](https://synapsecity.sbs)<br>[synapsecity.sbs/map](https://synapsecity.sbs/map) | GHCR images<br>Android APK + 4×3 Widget<br>PDDL-1.0 Open Data |
| [**SynapseCitySOS**](https://github.com/vku-open-source-2026/SynapseCitySOS) | **Tier 3** | Emergency operations: VNDMS hazard feeds, SSE stream, AI EOP drafts, dispatch, SITREP & AAR | [sos.synapsecity.sbs](https://sos.synapsecity.sbs)<br>[sos.synapsecity.sbs/map](https://sos.synapsecity.sbs/map) | GHCR images<br>Android APK + 4×3 Widget |

## Open Data & Interoperability Standards

All Tier-3 public open-data reads and linked-data projections across **SynapseCity**, **SynapseCitySOS**, and Tier-1 **SynapseLDS** converge on open international standards rather than ad-hoc REST payloads:

| Standard | Steward | Where Used | Concrete Implementation & Live Artifacts |
| :--- | :--- | :--- | :--- |
| **NGSI-LD v1.9** | **ETSI** | All Tier-3 open-data APIs (`City` & `SOS`) + Tier-1 `SynapseLDS` | Linked-data `@context`, `Property`, `GeoProperty`, and `Relationship` graphs for `CityAsset`, `CityIncident`, `HazardAlert`, `EmergencyEvent`, and `EmergencyShelter` (`options=keyValues`, spatial `georel` queries). |
| **SOSA / SSN** | **W3C** | Urban IoT sensor & telemetry feeds (`SynapseCity`) | Semantic `sosa:Sensor` and `sosa:Observation` entities linking `sosa:madeBySensor`, `sosa:hasFeatureOfInterest`, `sosa:observedProperty`, `sosa:hasSimpleResult` (QUDT `unitCode`), and `sosa:resultTime` via [`sosa-context.jsonld`](https://synapsecity.sbs/v1/public/ngsi-ld/v1/sosa-context.jsonld). |
| **CAP 1.2 (JSON)** | **OASIS** | Multi-source hazard alerting (`SynapseCitySOS`) | Structured CAP 1.2 JSON alert profile embedded in NGSI-LD `HazardAlert.capAlert` (`JsonProperty`) with schema validation ([`cap-alert.schema.json`](https://sos.synapsecity.sbs/v1/public/ngsi-ld/v1/cap-alert.schema.json)) and wire spec ([`CAP_NGSI_LD.md`](https://github.com/vku-open-source-2026/SynapseCitySOS/blob/main/docs/CAP_NGSI_LD.md)). |
| **GeoJSON** ([RFC 7946](https://www.rfc-editor.org/rfc/rfc7946.html)) | **IETF** | Geographic features and geometries (`SynapseCity` and `SynapseCitySOS`) | City publishes asset locations as GeoJSON `Point` geometries. SOS builds `Point` geometries from VNDMS hazard records and accepts `Polygon` and `MultiPolygon` geometries for hazard area queries. |
| **PDDL-1.0** | **ODC** | Self-published public open datasets | Clear separation: 100% **Apache-2.0** source code; self-published Tier-3 open datasets dedicated under **PDDL-1.0** (third-party NCHMF/VNDMS bulletins retain original source terms). |

### Standards, schemas, and constraints

A **data standard** defines shared rules for exchanging data. A **project schema** defines the fields and types for a specific record. A **constraint** is a rule enforced during validation or execution. CAP defines how systems exchange emergency alerts. The [SOS CAP JSON schema](https://github.com/vku-open-source-2026/SynapseCitySOS/blob/main/apps/sos-service/src/domain/cap-alert.schema.json) defines fields and types for SOS alert records, including `scope`. The SOS hazard API enforces the schema's requirement that supplied alerts use `Public` scope. **PDDL-1.0** is the data license for self-published open datasets.

See the repository-specific documentation for [SynapseOne](https://github.com/vku-open-source-2026/SynapseOne/blob/main/README.md#data-standards-and-schema-constraints), [SynapseDX](https://github.com/vku-open-source-2026/SynapseDX/blob/main/README.md#data-standards-and-schema-constraints), [SynapseCity](https://github.com/vku-open-source-2026/SynapseCity/blob/main/README.md#data-standards-and-schema-constraints), and [SynapseCitySOS](https://github.com/vku-open-source-2026/SynapseCitySOS/blob/main/README.md#data-standards-and-schema-constraints).

## Live Platform Showcase

| Tier 1 · SynapseOne (`synapseone.space`) | Tier 2 · SynapseDX (`synapsedx.sbs`) |
| :---: | :---: |
| [![SynapseOne](./assets/synapseone-light.png)](https://synapseone.space) | [![SynapseDX](./assets/synapsedx-light.png)](https://synapsedx.sbs) |
| **Tier 3 · SynapseCity (`synapsecity.sbs/map`)** | **Tier 3 · SynapseCitySOS (`sos.synapsecity.sbs/map`)** |
| [![SynapseCity](./assets/synapsecity-map-light.png)](https://synapsecity.sbs/map) | [![SynapseCitySOS](./assets/synapsecitysos-map-light.png)](https://sos.synapsecity.sbs/map) |

## Live End-to-End Demos

Real screen-capture workflows recorded `2026-12-02` against the live production deployments (click any GIF to open the full `1280×720` MP4):

| Tier 1 · SynapseOne (CLI & Python SDK) | Tier 2 · SynapseDX (H-P-D-I, OCR, DAG & Studio) |
| :---: | :---: |
| [![SynapseOne CLI & Python SDK demo](https://raw.githubusercontent.com/vku-open-source-2026/SynapseOne/main/docs/demos/synapseone.gif)](https://github.com/vku-open-source-2026/SynapseOne/blob/main/docs/demos/synapseone.mp4) | [![SynapseDX H-P-D-I & LCDP Studio demo](https://raw.githubusercontent.com/vku-open-source-2026/SynapseDX/main/docs/demos/synapsedx.gif)](https://github.com/vku-open-source-2026/SynapseDX/blob/main/docs/demos/synapsedx.mp4) |
| **Tier 3 · SynapseCity (Citizen ↔ Command Center)** | **Tier 3 · SynapseCitySOS (Hazards ↔ EOP & KTTV AI)** |
| [![SynapseCity closed-loop demo](https://raw.githubusercontent.com/vku-open-source-2026/SynapseCity/main/docs/demos/synapsecity.gif)](https://github.com/vku-open-source-2026/SynapseCity/blob/main/docs/demos/synapsecity.mp4) | [![SynapseCitySOS emergency command demo](https://raw.githubusercontent.com/vku-open-source-2026/SynapseCitySOS/main/docs/demos/synapsecitysos.gif)](https://github.com/vku-open-source-2026/SynapseCitySOS/blob/main/docs/demos/synapsecitysos.mp4) |

## Quickstart (Try in 60 Seconds)

Explore all three tiers directly against the live public deployments—no clone or API key required:

```bash
# Tier 1 — Inspect the PaaS CLI (Node.js 18+)
npx -y @synapseone/cli@latest --base https://api.synapseone.space --help

# Tier 2 — List published open-data datasets from SynapseDX
curl -s "https://synapsedx.sbs/v1/capabilities/datasets"

# Tier 3 (City) — Query urban assets & W3C SOSA IoT observations via ETSI NGSI-LD (PDDL-1.0)
curl -sH "Accept: application/ld+json" "https://synapsecity.sbs/v1/public/ngsi-ld/v1/entities?type=CityAsset&limit=2&options=keyValues"
curl -sH "Accept: application/ld+json" "https://synapsecity.sbs/v1/public/ngsi-ld/v1/entities?type=sosa:Observation&limit=1"

# Tier 3 (SOS) — Query active HazardAlert entities with embedded OASIS CAP 1.2 JSON profiles via NGSI-LD
curl -sH "Accept: application/ld+json" "https://sos.synapsecity.sbs/v1/public/ngsi-ld/v1/entities?type=HazardAlert&limit=1"
```

## SDK Usage & Self-Hosting

### Install Published SDKs

```bash
# Tier-1 PaaS SDKs (TypeScript & Python)
npm install @synapseone/sdk
pip install synapseone-sdk

# Tier-2 Capability Client (for domain apps & integrations)
npm install @synapsedx/capabilities
```

### Self-Host Any Tier with Docker Compose

Every repository ships reproducible `docker-compose.yml` stacks backed by public `Apache-2.0` images on `ghcr.io/vku-open-source-2026/*`:

```bash
git clone https://github.com/vku-open-source-2026/<RepoName>.git
cd <RepoName>
cp .env.example .env
docker compose pull && docker compose up -d --no-build
```

- **Tier 2 (`SynapseDX`)** connects to **Tier 1 (`SynapseOne`)**: configure `SYNAPSEONE_API_KEY` in `.env` (created in the SynapseOne Admin Console → **Keys**) and set `SYNAPSEONE_BASE_URL` (defaults to `https://api.synapseone.space`, or override with your self-hosted SynapseOne gateway URL).
- **Tier 3 (`SynapseCity` & `SynapseCitySOS`)** connects to **Tier 2 (`SynapseDX`)**: configure `SYNAPSEDX_API_KEY` in `.env` and set `SYNAPSEDX_BASE_URL` (defaults to `https://synapsedx.sbs`, or override with your self-hosted SynapseDX gateway URL). To enable internal operational pages in the SynapseDX Workspace, import the repository's `plugins/*.plugin.json` bundles via `npm run plugins:import` or the Workspace Studio UI (`/admin/workspaces`), then publish and install them for your organization.

See each repository's README for tier-specific environment variables, plugin import guides, source builds, and Android APK downloads.

## Open Source & Licensing

- **Source Code:** 100% [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0) across all four repositories, with SPDX headers, `NOTICE`, and `THIRD-PARTY.md` inventories.
- **Open Data:** Self-published open datasets in `SynapseCity` and `SynapseCitySOS` are released under **PDDL-1.0** (Open Data Commons Public Domain Dedication and License), served over **ETSI NGSI-LD v1.9** with **W3C SOSA/SSN** and **OASIS CAP 1.2** profiles. Third-party bulletins (such as NCHMF and VNDMS) remain subject to their source terms.
- **Issues & Contributions:** Open an issue or pull request in the target repository following its `CONTRIBUTING.md`.
