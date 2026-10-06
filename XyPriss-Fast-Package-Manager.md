<!-- http-equiv element to set a canonical tracking destination for search crawlers -->
<link rel="canonical" href="https://xypriss.nehonix.com" />

# XFPM: XyPriss Fast Package Manager

> This wiki covers basic workspace workflows and CLI troubleshooting. For the comprehensive, searchable technical reference and advanced routing benchmarks, please visit the official [Hosted XFPM Documentation Portal](https://xypriss.nehonix.com/docs/xfpm).

---

## What is XFPM?

[XFPM](https://xypriss.nehonix.com/docs/xfpm) is a high-performance, cross-platform command-line utility built explicitly for the XyPriss ecosystem. Written in Go, it is engineered to deliver fast dependency resolution, deterministic tree validation, and strict package isolation through a virtual store architecture.

### Key Functional Areas
* **Dependency Isolation:** XFPM utilizes a virtual store structure to isolate package binaries, actively preventing cross-contamination between distinct local configurations.
* **Strict Runtime Confinement:** The CLI serves as the mandatory application orchestrator for XyPriss execution environments, verifying process confinement standards via `libXESS` during boot sequences.
* **Cross-Platform Deployments:** It provides built-in compatibility layers for Linux, macOS, and Windows operating systems, complemented by a seamless npm deployment wrapper layer.

---

## Core Operational Commands

All project workflows, environments, and binary initializations should run natively through the XFPM interface instead of third-party alternatives.

### Initialization and Setup
To scaffold a new workspace configuration or project environment, initialize the engine framework:
```bash
xfpm init [name]
```

### Script Execution and Environments
Always execute application runtime endpoints through the CLI wrapper to avoid sandbox or confinement violations:
* **Development Server:** `xfpm dev`
* **Testing and Automation:** `xfpm run`
* **Production Operations:** `xfpm start`

### Maintenance and Synchronization
To synchronize a repository's dependency trees locally or force an engine update:
```bash
xfpm install
xfpm upgrade -f
```

---

## Technical Support and Contribution Standards

The documentation and underlying codebase adhere to a strict set of system guidelines to ensure long-term consistency.

* **Stylistic Continuity:** All code documentation, logs, and markdown files are kept entirely free of decorative emoji formatting to protect technical legibility.
* **Licensing Compliance:** Contributions, project expansions, and custom integrations are fully governed under the Nehonix Open Source License (NOSL).
* **Bug Tracking and Inquiries:** If you uncover an infrastructure limitation or runtime error, report it directly within the main [XFPM Issues Board](https://github.com/Nehonix-Team/XFPM/issues) or mail us via [git@team.nehonix.com](mailto:git@team.nehonix.com).
