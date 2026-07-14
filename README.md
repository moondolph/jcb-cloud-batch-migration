<div align="center">

# JCB Cloud-Native Batch Platform Migration

**Modernizing a legacy JP1 batch pipeline into a container-native workload on Google Cloud.**

![Status](https://img.shields.io/badge/Status-In%20Progress-2563eb?style=flat-square)
![Confidentiality](https://img.shields.io/badge/Codebase-Private%20%2F%20Client%20Work-64748b?style=flat-square)
![GCP](https://img.shields.io/badge/GCP-Cloud%20Run%20Jobs-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![CI/CD](https://img.shields.io/badge/CI%2FCD-GitLab-FC6D26?style=flat-square&logo=gitlab&logoColor=white)

</div>

<br />

## About this repository

This repository is a **case study**, not the production codebase. It documents the design and build of a
batch modernization workload I'm delivering as part of JCB's **Digital Enablement Platform (JDEP)**
initiative — an ongoing engagement (2026.04–present) to migrate an on-premises financial batch system to
Google Cloud.

The actual source code, configuration, and infrastructure definitions belong to the client and are
confidential. What's shared here is the **architecture, the design decisions behind it, and the problems
it solves** — written the same way I'd walk a teammate through it.

## Background

The existing batch platform runs on **JP1/AJS3**, a mainframe-era job scheduler still common in Japanese
financial institutions. Jobs are dispatched from a JP1 Manager to an Agent host, which executes shell
scripts directly on a VM. This works, but it ties every batch job to a specific host's filesystem and
runtime, makes horizontal scaling and rollback painful, and leaves image/version history implicit in
whatever happens to be installed on the box.

The goal of this piece of JDEP was to keep JP1 as the **scheduling and dispatch layer** — changing that is
a separate, larger initiative — while moving actual job **execution** onto a containerized, stateless
runtime that can be versioned, rolled back, and observed like any other cloud-native service.

## Architecture

![Architecture diagram](./docs/architecture.svg)

**Flow**

1. **JP1/AJS3 Manager** dispatches a jobnet on schedule to the **JP1/AJS3 Agent**.
2. The Agent runs a thin **wrapper shell script** — its only job is to call `gcloud run jobs execute --wait`
   and translate the Cloud Run Jobs exit status back into a code JP1 understands.
3. **Cloud Run Jobs** pulls the job's container image from **Artifact Registry** and runs it to completion.
4. Execution output is written to **Cloud Logging** as structured logs, keyed by job/run ID so a failure can
   be traced back to the exact JP1 jobnet that triggered it.
5. Images are built and pushed to Artifact Registry by a **GitLab CI/CD** pipeline on every commit to the
   job's source repository — so a batch job's "version" is a container tag, not whatever's on disk.

## My role

- Investigated and documented the existing JP1/AJS3 batch execution structure (job dependencies, scheduling
  rules, failure/retry behavior) as the baseline for migration.
- Designed the Cloud Run Jobs-based execution architecture shown above, including the JP1 ↔ Cloud Run
  handoff via the wrapper shell and exit-code contract.
- Built the container batch architecture: Artifact Registry image lifecycle, GitLab CI/CD build/push
  pipeline, and the Cloud Run Jobs execution environment.
- Set up the operational framework: structured logging, execution result tracing, and error-handling flow
  so failures surface back to JP1 (and the ops team) the same way a native JP1 job failure would.

## Key design decisions

| Decision | Reasoning |
| --- | --- |
| Keep JP1 as scheduler, move only execution to Cloud Run Jobs | Full scheduler replacement was out of scope; minimizing change surface reduced migration risk for a production financial system. |
| Wrapper shell instead of a JP1-native GCP integration | JP1/AJS3 has no first-class Cloud Run Jobs support; a thin shell wrapper kept the JP1 side unchanged while giving Cloud Run Jobs a clean synchronous exit-code contract to report back to. |
| Cloud Run Jobs over GKE/Compute Engine | Batch jobs are short-lived and bursty — Cloud Run Jobs' scale-to-zero, per-execution billing, and lack of cluster management fit the workload better than always-on compute. |
| Image build/push via existing GitLab CI/CD | The team's CI/CD was already on GitLab; reusing it kept the pipeline consistent with the rest of the org instead of introducing a second CI system. |

## Tech stack

**Cloud & Infra**
`Google Cloud Platform` · `Cloud Run Jobs` · `Artifact Registry` · `Cloud Logging` · `GCS` · `JP1/AJS3` ·
`Shell Script` · `Docker` · `GitLab CI/CD` · `Terraform`

**Collaboration & Process**
`Confluence` · `JIRA` · `Agile` · `Scrum`

## Status

This is a live engagement — the write-up above reflects the design as currently implemented and will be
updated as the migration progresses. Screenshots, logs, and code are intentionally omitted to respect
client confidentiality.

## Contact

- **Email**: [jysim1212@gmail.com](mailto:jysim1212@gmail.com)
- **Portfolio**: [Cloud Engineer Portfolio](https://github.com/moondolph/portfolio-s3)
- **LinkedIn**: [juyong-sim-profile](https://www.linkedin.com/in/juyong-sim-profile/)
