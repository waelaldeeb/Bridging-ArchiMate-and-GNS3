# Bridging ArchiMate and GNS3
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25089584.svg)](https://doi.org/10.5281/zenodo.25089584)
## Overview

This repository contains the implementation and supporting experimental artifacts for a graph-based, model-driven transformation framework that converts ArchiMate enterprise architecture models into GNS3 network emulation topologies.

The framework extracts eligible network infrastructure elements and physical connectivity relationships from ArchiMate XML, organizes them into an intermediate graph representation, and generates corresponding GNS3 nodes and links.

The implementation also supports source-to-target structural traceability and validation of selected model inputs.

## Repository Contents

- `src/` — Python transformation implementation.
- `models/` — ArchiMate XML models used in the experiments.
- `gns3/` — Generated GNS3 project definitions.
- `validation/` — Independent structural verification and negative-input tests.
- `results/` — Machine-readable verification and test results.

### Historical Implementation Artifacts

The repository retains selected artifacts from earlier stages of the framework development for historical reference:

- `gns3/` — Earlier GNS3 project definitions generated in September and October 2026.
- `src/A2G_52_validated.py` — Earlier transformation implementation with source-model validation.
- `src/A2G_52_Traceability.py` — Earlier implementation of structural traceability.

These historical artifacts are not used in the experimental evaluation reported in the current manuscript.

The reported experiments use the V3 transformation pipeline (`src/A2G_V3.py`), the corresponding JSS V3 ArchiMate models, and the associated experimental and verification records.

The official V3 negative-input regression tests are documented through the NEG01–NEG03 XML models and their corresponding execution logs in the `validation/` directory.

## Experimental Evaluation

The experimental evaluation comprises three complementary activities.

The first is a seven-node reference case study used to illustrate architecture-informed cybersecurity experimentation following separate device startup and configuration.

The second is a manual-versus-automated topology-construction comparison using a 54-node network containing 53 physical links. Five independently constructed manual GNS3 projects were compared with five automated generation runs. The mean construction time decreased from 817.00 s to 350.96 s, corresponding to a 57.04% reduction.

The third is a multi-size automated topology-generation experiment involving five ArchiMate XML models containing 10, 25, 54, 100, and 150 network nodes, with 9, 24, 53, 99, and 149 physical connectivity relationships, respectively. Five generation runs were performed for each configuration, producing 25 independent GNS3 projects. The five automated 54-node measurements were reused in the manual-versus-automated comparison.

Each execution generated timing and source-to-target traceability records. An independent verification procedure compared each generated GNS3 project with its originating ArchiMate model, examining node identities, physical-link correspondence, and interface allocation. All 25 projects passed structural verification.

The measured mean topology-generation times were 75.15 s, 166.86 s, 350.96 s, 651.64 s, and 998.26 s for the five network sizes, respectively.

The evaluation concerns automated topology generation and structural correspondence. It does not establish automatic device configuration, security-policy enforcement, or general scalability across arbitrary network architectures.

Additional negative-input regression tests using the V3 transformation pipeline examine invalid connectivity endpoints, insufficient switch-port capacity, and unavailable GNS3 templates.
### Additional experimental records

The `results/` directory retains two additional 150-node timing records (`20261125_114331` and `20261125_234832`) for transparency. Both record completed topology generation, but independent structural-verification reports and archived GNS3 project definitions are unavailable for these executions. Therefore, the manuscript reports the five 150-node runs for which both forms of verification evidence are available. The mean time across all seven timing records is 991.30 s, compared with 998.26 s for the five independently verified runs. The absence of verification artifacts does not demonstrate that the additional topologies were incorrect.

The preliminary run `JSS_V3_54_Test_20261122_223036` uses `models/A2G-52 nodes.xml` and is excluded from the final five-run 54-node V3 evaluation. Its timing and traceability records are retained as preliminary experimental artifacts.

## Requirements

- Python 3
- GNS3 2.2.x
- ArchiMate XML export
- Python packages: `requests`, `gns3fy`, and `pydantic<2`
- Appropriate GNS3 device templates and VM images for full topology generation

## Experimental Environment

The V3 topology-generation experiments were conducted using the following hardware and software environment.

### Hardware and Operating System

| Component | Specification |
|---|---|
| Operating system | Microsoft Windows 11 Home, version 10.0.26200 |
| Processor | Intel Core i7-10750H @ 2.60 GHz |
| CPU | 6 physical cores, 12 logical processors |
| Installed memory | 23.78 GiB (approximately 24 GB) |

### Software Environment

| Software | Version |
|---|---|
| GNS3 GUI | 2.2.61 |
| GNS3 local server | 2.2.61 |
| Python | 3.13.5 |
| requests | 2.32.4 |
| gns3fy | 0.8.0 |
| pydantic | 1.10.24 |

The GNS3 REST API was accessed through `http://localhost:3080`. The experimental measurements were performed with network devices stopped, measuring topology construction rather than virtual-machine execution or network traffic.

### Network Device Templates

The evaluated configurations used the following GNS3 components:

- One NAT node.
- One pfSense 2.7.2 firewall (QEMU).
- One Cisco c3725 router (Dynamips).
- Three built-in Ethernet switches.
- Three Windows 10 client nodes (QEMU).
- A varying number of TinyCore Linux client nodes (QEMU).

| Network Nodes | Windows 10 Clients | TinyCore Linux Clients | Total Physical Links |
|---|---|---|---|
| 10 | 3 | 1 | 9 |
| 25 | 3 | 16 | 24 |
| 54 | 3 | 45 | 53 |
| 100 | 3 | 91 | 99 |
| 150 | 3 | 141 | 149 |

The 100- and 150-node models used increased switch-port capacities to accommodate the larger number of client connections.

### Experimental Conditions

Each topology was generated five times using the same transformation pipeline. Individual runs created separate timestamped GNS3 projects and exported timing and structural traceability records.

The reported generation time includes XML processing, template verification, GNS3 project creation, node instantiation, physical-link creation, and report export.

Device startup, operating-system installation, IP addressing, routing configuration, firewall-policy enforcement, and cybersecurity scenario execution were excluded from the timing measurements.

The virtual-machine images are not included in this repository. Reproducing the experiment requires compatible GNS3 device templates and locally available images. Template identifiers can vary between GNS3 installations, so their compatibility and mapping must be checked before execution.

The measurements characterize the tested software and hardware environment and should not be interpreted as general performance guarantees across other systems.
## Reproducibility

The transformation implementation, input models, generated project definitions, validation scripts, and experimental results are organized into separate directories.

Topology generation requires a running GNS3 environment with compatible templates and images. Structural verification and offline negative-input tests can be executed separately.

The reported fidelity concerns network nodes and physical links. Automatic configuration of IP addresses, routing policies, and firewall rules is outside the implementation scope.

### Independent Reproduction Check

The publicly available V3 transformation script, 54-node ArchiMate XML model, independent verification script, and archived GNS3 project definition were downloaded from this GitHub repository and evaluated in a newly created Python virtual environment.

The environment was installed using the pinned dependencies in `requirements.txt`. Dependency verification using `pip check` reported no broken requirements.

The downloaded transformation script successfully completed offline validation of the 54-node source model, identifying 54 GNS3-relevant nodes and 53 physical connectivity relationships.

The independent verifier was subsequently executed against the downloaded ArchiMate XML and the corresponding `.gns3` project definition extracted from `JSS_V3_GNS3_Projects.zip`.

The verification returned `PASS`, confirming 54 generated nodes and 53 physical links, with no missing or unexpected structural components or duplicate interface allocations.

These checks demonstrate reproducibility of offline source-model validation and structural verification using the published artifacts. They do not constitute an independent live GNS3 deployment or validation of device-level security behavior.

## Research Scope

The principal contribution is architecture-driven network-topology transformation with verifiable source-to-target structural correspondence. Cybersecurity scenarios illustrate the use of the resulting emulation environment but do not imply automatic security-policy enforcement or validation.

## Running the Experiments

### 1. Install Python dependencies

From the repository's main directory, run:

```bash
pip install -r requirements.txt
```

### 2. Generate a GNS3 topology

Start the GNS3 server and ensure that the required device templates are available. The experiments were conducted using the GNS3 REST API at `http://localhost:3080`.

The V3 transformation implementation is provided in `src/A2G_V3.py`. The five experimental input models are located in `models/`.

To validate a source model without creating a GNS3 project:

```bash
python src/A2G_V3.py --xml "models/JSS_V3_54_nodes.xml" --validate-only
```

To generate the corresponding GNS3 topology:

```bash
python src/A2G_V3.py --xml "models/JSS_V3_54_nodes.xml" --project-base "JSS_V3_54"
```

For the other network sizes, replace the XML filename and project-base argument with the appropriate configuration: 10, 25, 100, or 150 nodes.

Each execution creates a uniquely named GNS3 project and exports timing and source-to-target traceability reports.

Run the generation command five times independently for each network size to reproduce the experimental measurement procedure. Keep the GNS3 server running and the virtual machines stopped during topology generation.

The automated procedure creates network nodes and physical links; it does not install operating systems, boot virtual machines, or automatically configure IP addresses, routing protocols, or firewall policies.

### 3. Verify structural correspondence

An independent Python verification script compares the original ArchiMate XML model with a generated GNS3 project definition.

The verifier checks:

- Expected and generated node identities.
- Physical-link endpoint correspondence.
- Missing or unexpected nodes and links.
- Duplicate interface allocations and device-port capacity.

The 25 generated GNS3 project definitions are provided in `JSS_V3_GNS3_Projects.zip`, located in the repository root. Extract this archive into the repository root before running structural verification. The extracted `gns3_projects/` directory contains the timestamped GNS3 project definitions corresponding to the published timing and traceability reports.

Select the project associated with the desired experiment and provide its `.gns3` file path to the independent verification script.
The verification script is located at `validation/independent_topology_verifier.py`.

For example, to verify a generated 54-node project, run:

```bash
python validation/independent_topology_verifier.py "models/JSS_V3_54_nodes.xml" "gns3_projects/PROJECT_NAME/PROJECT_NAME.gns3" --out "results/verification_PROJECT_NAME.json"
```

Replace `PROJECT_NAME` with the actual timestamped project name created during topology generation.

A successful verification produces a JSON report containing `PASS` and the verified node and physical-link counts.

The same procedure can be applied to all five network configurations. The experimental dataset contains verification reports for all 25 generation runs.

These checks assess structural correspondence between the source model and generated topology. They do not verify IP addressing, routing configuration, firewall-policy enforcement, or cybersecurity behavior.

### 4. Negative-input regression tests

Three negative-input regression tests were conducted using
the current V3 transformation implementation
(`src/A2G_V3.py`).

| Test | Invalid condition | Expected error | Exit code |
|---|---|---|---|
| NEG01 | Invalid relationship endpoint | INVALID_ENDPOINT | 6 |
| NEG02 | Insufficient switch-port capacity | INSUFFICIENT_PORTS | 6 |
| NEG03 | Unavailable GNS3 template | Template-resolution error | 4 |

All three tests produced the expected rejection outcomes
before GNS3 project creation.

The corresponding XML test models and execution logs
are provided in the `validation/` directory.

Earlier regression tests using `src/A2G_52_validated.py`
are retained as historical implementation evidence and
are distinct from the current V3 regression tests.

These tests evaluate input validation and failure handling
for selected invalid conditions. They do not establish
correctness for all possible malformed source models.

### 5. Review the experimental results

The `results/` directory contains machine-readable evidence supporting the experimental evaluation, including the following types of reports:

- **Timing reports (`*_timing.json`):** Record execution times for individual stages of the automated topology-generation process and the overall generation time.
- **Traceability reports (`*_traceability.json`):** Record source-to-target identifiers linking eligible ArchiMate elements and physical relationships to their generated GNS3 nodes and links.
- **Verification reports (`verification_*.json`):** Record the results of independent structural verification for each generated project.
- **Negative-input test reports:** Document validation behavior when source models contain invalid relationships, insufficient switch-port capacity, or unavailable GNS3 templates.

The V3 experimental dataset consists of 25 automated generation runs across five network sizes, with five runs per configuration. The evaluation generated 25 timing reports, 25 traceability reports, and 25 independent verification reports.

All 25 generated GNS3 projects passed structural verification. The experimental results are summarized in the corresponding manuscript using mean execution times and sample standard deviations.

Structural verification does not establish the correctness of runtime device configurations, routing behavior, firewall-policy enforcement, or cybersecurity-control effectiveness.

Earlier experimental reports are retained separately for historical reference.

## Reproduction Limitations

Reproduction of automated GNS3 topology generation requires a compatible GNS3 environment, the necessary device templates, and any associated virtual-machine images. The experimental implementation was evaluated using a locally running GNS3 server and predefined transformation mappings.

The V3 transformation pipeline was executed successfully across five network configurations containing 10, 25, 54, 100, and 150 nodes, with five automated runs per configuration. All 25 generated projects passed independent structural verification. These results demonstrate successful topology generation and structural correspondence under the evaluated laboratory conditions.

The experiments measure topology-generation time and verify network-node identities, physical-link correspondence, and interface allocation. They do not evaluate automatic operating-system installation, device startup, IP addressing, routing configuration, firewall-policy enforcement, or runtime cybersecurity behavior across the five network sizes.

Reproduction results may depend on the local hardware, GNS3 server configuration, installed templates, and software versions. The evaluation is limited to a related family of network architectures and does not establish general performance across arbitrary topologies.

### Source-to-Target Traceability

The V3 transformation implementation (`src/A2G_V3.py`) generates source-to-target structural traceability records during GNS3 topology creation.

For every successfully generated network node, the traceability report records the corresponding ArchiMate element identifier and GNS3 node identifier. For every successfully created physical link, it records the original ArchiMate relationship identifier and the corresponding GNS3 link identifier, together with the associated endpoint information.

Each experimental run exports a JSON traceability report to the `results/` directory. The 25-run V3 evaluation therefore produced 25 traceability reports covering network configurations with 10, 25, 54, 100, and 150 nodes.

The reports support examination of structural correspondence between the source ArchiMate models and generated GNS3 projects. Independent structural verification was also performed on the 25 project definitions using a separate verification script.

**Scope limitation:** The traceability mechanism records node and physical-link mappings. It does not provide automatic traceability of security requirements to runtime behavior, device configuration, firewall-policy enforcement, or bidirectional synchronization between ArchiMate and GNS3.

#### Earlier Traceability Experiment

An earlier implementation, `src/A2G_52_Traceability.py`, introduced source-to-target identifier recording for the 54-node model.

The associated traceability report, `results/A2G_AutoGen_20261029_065105_traceability.json`, contains 54 node mappings and 53 physical-link mappings. It was generated on 29 October 2026 and belongs to a separate GNS3 project instance from the previously published structural-verification report.

These earlier artifacts are retained as historical implementation evidence and are separate from the V3 multi-size evaluation.

## Experimental Evaluation

The ArchiMate-to-GNS3 transformation framework was evaluated through controlled topology-construction experiments and independent structural verification.

### Automated Topology Generation

Five network configurations containing 10, 25, 54, 100, and 150 nodes were evaluated, with five automated runs per configuration (25 runs in total).

| Nodes | Physical Links | Mean Time (s) | Sample SD (s) | Verification |
|---|---|---|---|---|
| 10 | 9 | 75.15 | 0.51 | 5/5 PASS |
| 25 | 24 | 166.86 | 2.15 | 5/5 PASS |
| 54 | 53 | 350.96 | 1.48 | 5/5 PASS |
| 100 | 99 | 651.64 | 12.88 | 5/5 PASS |
| 150 | 149 | 998.26 | 20.15 | 5/5 PASS |

The verification checks examined node identities, physical-link correspondence, and interface allocation.

### Manual Versus Automated Topology Construction

The 54-node network configuration was used to compare manual construction with automated topology generation.

| Network Size | Manual Mean (s) | Automated Mean (s) | Time Reduction |
|---|---|---|---|
| 54 nodes | 817.00 | 350.96 | 57.04% |

The comparison used five runs per method.

The manual construction time was 817.00 ± 37.26 s, while the automated generation time was 350.96 ± 1.48 s (mean ± sample standard deviation).

The automated workflow achieved a speedup factor of approximately 2.33 under the evaluated conditions.

The 54-node manual experiment comprised five separately constructed GNS3 projects (0a–0e), each containing 54 nodes and 53 physical links. The saved topology definitions were checked for structural completeness.

The five automated measurements correspond to the 54-node configuration of the multi-size evaluation.

**Manual experiment files:** [results/manual_54_nodes/](results/manual_54_nodes/)

This directory contains the five manual GNS3 project definitions, recorded timings, experimental protocol, and structural verification results.


### Scope and Reproducibility

The transformation pipeline automates GNS3 project creation, network-node instantiation, and physical-link generation from eligible ArchiMate elements and relationships. Device startup, operating-system installation, IP addressing, routing configuration, firewall-policy deployment, and cybersecurity testing are outside the measured topology-generation process.

The manual and automated 54-node experiments used different pfSense GNS3 templates. This difference and its potential effect on comparability are documented in the manual experiment protocol.

The reported performance measurements characterize the evaluated laboratory environment and topology configurations; they should not be interpreted as general performance guarantees.

## Supplementary Cybersecurity Architecture Views

Additional ArchiMate views supporting the cybersecurity case study are available in the [supplementary cybersecurity architecture documentation](docs/cybersecurity_views/).

The supplementary material includes:

- Traceability View
- Distributed Security Zones
- Cybersecurity Pattern Library

These views complement Section 5.4 of the revised JSS manuscript and provide additional architectural context for cybersecurity scenario preparation and interpretation. They are not part of the automated structural transformation or quantitative performance evaluation.
