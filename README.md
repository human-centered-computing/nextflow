[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# NextFlow

[Workflow and acceptance checks](docs/WORKFLOW.md)

> This public documentation repository is based on the Framework specification. Implementation, release and operational readiness require separate review. The original Framework material and history are preserved.
>
> [Source specification](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextFlow/README.md) · [Planning and analysis](https://github.com/human-centered-computing/nextroadmap/tree/main/NextFlow)

> **README language standard:** English is canonical and the fallback. The eight README translations can be selected above. [HCC policy](https://github.com/human-centered-computing/.github/blob/main/POLICIES.md#10-multilingual-and-universal-design)

## Repository and module dependencies

- **Independent product repository:** [NextFlow](https://github.com/human-centered-computing/nextflow)
- [Framework repository catalog](https://github.com/human-centered-computing/nextlife-framework/blob/main/README.md)

**Related modules and repositories (design references; not proof of runtime integration):**

- [NextApproval](https://github.com/human-centered-computing/nextapproval) · [Framework specification](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextApproval/README.md)
- [NextTask](https://github.com/human-centered-computing/nexttask) · [Framework specification](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextTask/README.md)
- [NextIntegration](https://github.com/human-centered-computing/nextintegration) · [Framework specification](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextIntegration/README.md)

## Purpose

NextFlow is the NextLife application workspace for configurable business processes, orchestration, and workflow execution.

## Design and acceptance criteria (proposed)

Specify workflow triggers, state transitions, error recovery, human decision points and audit events. Keep workflow definitions separate from task and approval authority.

## Architecture

Application-specific configuration, interfaces, and integrations belong here. Shared open-source Core components should remain independently versioned and be referenced through the central [Core catalog](https://github.com/human-centered-computing/nextlife-framework/blob/main/Core/README.md), rather than copied into this module.

## Existing work

The personal NextLife repository contains an [existing NextFlow app workspace](https://github.com/muratdelen/NextLife/tree/main/apps/NextFlow). It is a reference for later assessment and migration; **its source code and configuration have not been copied here**. Review dependencies, licenses, privacy, and secrets before any migration.

**Status:** Documentation scaffold only; this repository does not yet contain the migrated application implementation.
