<div align="center">
  <img src="assets/logo.svg" alt="Unbin logo" width="96" height="96" />
  <h1>Unbin</h1>
  <p><strong>Identify. Restore. Recover.</strong></p>
  <p>A privacy-first, local-first toolkit for binary file identification, validation, and media recovery.</p>
  <img alt="Status: Pre-alpha" src="https://img.shields.io/badge/status-pre--alpha-orange" />
  <img alt="Architecture: Local-first" src="https://img.shields.io/badge/architecture-local--first-6366f1" />
  <img alt="Planned stack: Python and TypeScript" src="https://img.shields.io/badge/planned%20stack-Python%20%7C%20TypeScript-blue" />
  <img alt="Privacy: Local processing" src="https://img.shields.io/badge/privacy-local%20processing-green" />
  <p><a href="#overview">Overview</a> · <a href="#planned-features">Features</a> · <a href="#architecture">Architecture</a> · <a href="#roadmap">Roadmap</a> · <a href="#contributing">Contributing</a></p>
</div>

> **Project status — Pre-alpha:** Unbin is currently in the design and initial development stage. The capabilities below describe the intended implementation, not a functioning recovery application. No recovery performance or production security claims are made.

## Overview

Unbin is a planned local web application and extensible recovery engine for identifying and restoring files whose original extensions, metadata, or internal structures have been lost or damaged.

Recovery utilities sometimes return files with generic extensions such as `.bin`. These files may contain intact images, videos, audio, embedded media, encrypted application data, corrupted fragments, or unrelated metadata. Renaming them is not always sufficient.

Unbin aims to analyze the actual bytes, determine plausible formats, validate structural integrity, and produce downloadable recovered media whenever the available data permits it.

The project begins with a personal batch-recovery use case and is designed to evolve into a more scalable platform without requiring a complete rewrite of the recovery engine.

## Core principles

- **Content over extensions:** Identify files using signatures, container structures, and validation evidence rather than filenames or supplied MIME types.
- **Preserve originals:** Never modify source files. Record SHA-256 checksums and write recovered outputs separately.
- **Deterministic first:** Prefer established binary analysis techniques over AI-based guesses.
- **Privacy by design:** Keep media and encryption keys on the user's computer. No external processing or telemetry is planned for the initial version.
- **Honest recovery:** Distinguish intact restoration, extraction, repair, partial recovery, and failure. Never fabricate missing bytes or promise recovery.
- **Extensibility:** Add independent format and encryption handlers through a common interface.
- **Secure by default:** Treat every input as untrusted, including files recovered from personal devices.

## Planned features

| Capability | Intended behavior |
| --- | --- |
| Batch input | Select or upload multiple local files through a browser interface |
| Format identification | Detect signatures, MIME types, and candidate extensions |
| Structural validation | Inspect file boundaries, containers, chunks, and decoding results |
| Lossless restoration | Copy intact bytes into a correctly named output without transcoding |
| Embedded media extraction | Locate and validate supported media within larger binary files |
| Corruption detection | Recognize malformed, incomplete, and truncated inputs |
| Format-specific repair | Attempt bounded repair or partial salvage on derived copies |
| Encryption detection | Identify supported encrypted containers and report when a key is required |
| Key-assisted decryption | Recover supported payloads locally using an authorized matching key |
| Duplicate detection | Compare content hashes without deleting originals |
| Media previews | Display validated, safely generated image, video, or audio previews |
| Downloads | Download individual recovered files or a batch ZIP archive |
| Recovery reports | Export technical JSON/CSV reports and privacy-conscious summaries |
| Resource management | Stream large inputs and limit concurrent processing |

All features are planned unless marked complete in the roadmap.

## Target file formats

| Category | Formats | Proposed analysis approach |
| --- | --- | --- |
| Images | JPEG/JPG, PNG, GIF, WebP, HEIC | Signature detection, container or marker checks, bounded decoding |
| Videos | MP4, MOV, AVI, MKV | Container and stream inspection, decoding checks, supported remuxing |
| Audio | MP3, WAV | Frame or container analysis and decoding checks |
| Encrypted containers | Selected CRYPT14 variants | Format verification and key-assisted decryption, subject to compatibility testing |
| Unknown data | BIN and other unidentified files | Bounded signature scanning and evidence-based classification |

Initial implementation will prioritize JPEG, PNG, WebP, MP4, MOV, and MP3. Additional formats will be introduced incrementally. Identification support does not imply full repair or decryption support.

## Recovery workflow

```mermaid
flowchart TD
    A[Local binary input] --> B[Preserve source and calculate SHA-256]
    B --> C[Signature and structural analysis]
    C --> D{Classification}
    D -->|Media candidate| E[Validate structure and decoding]
    D -->|Encrypted candidate| F{Supported format and key available?}
    D -->|Unknown| G[Bounded embedded signature search]
    F -->|Yes| H[Attempt verified decryption]
    F -->|No| I[Report key required or unsupported]
    H -->|Success| C
    H -->|Failure| J[Report decryption failure]
    G -->|Candidate found| E
    G -->|No candidate| K[Report unknown]
    E -->|Intact| L[Byte-preserving restoration]
    E -->|Damaged| M[Attempt supported extraction or repair]
    M -->|Output produced| N[Validate derived output]
    M -->|No usable output| O[Report recovery failure]
    L --> N
    N -->|Pass| P[Publish recovered file and report]
    N -->|Fail| O
    P --> Q[Preview and download]
```

### Recovery outcomes

| Outcome | Meaning |
| --- | --- |
| `RESTORED` | Intact original bytes preserved and configured validation passed |
| `EXTRACTED` | Valid media extracted from a larger binary input |
| `REPAIRED` | A modified output passed configured validation checks |
| `PARTIAL` | Only a usable portion of the original content was salvaged |
| `IDENTIFIED_ONLY` | Format identified but no usable output produced |
| `KEY_REQUIRED` | A supported encrypted input requires its matching key |
| `AMBIGUOUS` | Multiple plausible format candidates remain |
| `UNKNOWN` | Insufficient evidence to identify a format |
| `UNSUPPORTED` | Format or recovery method is not implemented |
| `QUARANTINED` | Security policy prevents release |
| `PROCESSING_FAILED` | Processing failed because of an operational error or resource limit |

Identification confidence, integrity, security checks, and processing state will be tracked separately from recovery outcomes.

## Architecture

Unbin will start as a modular local application with an independent Python recovery engine. It will use bounded background workers rather than performing media processing inside HTTP request handlers.

```mermaid
flowchart TD
    UI[Next.js browser interface] --> API[FastAPI local backend]
    API --> DB[(SQLite job metadata)]
    API --> STORE[(Private local file storage)]
    API --> JOBS[Bounded local job runner]
    JOBS --> WORKER[Restricted processing worker]
    WORKER --> DETECT[Signature and container analysis]
    DETECT --> HANDLERS[Format and encryption handlers]
    HANDLERS --> VALIDATE[Output validation]
    STORE --> WORKER
    VALIDATE --> STORE
    JOBS --> DB
    STORE --> API
    API --> DOWNLOAD[Authorized-by-local-scope download routes]
```

The diagram represents intended logical components. Stronger operating-system isolation is required before processing unrestricted hostile inputs or exposing the service publicly.

### Technology stack

| Layer | Planned technology |
| --- | --- |
| Frontend | Next.js, TypeScript |
| UI | Tailwind CSS, shadcn/ui |
| Backend | Python, FastAPI, Pydantic |
| Local database | SQLite |
| Storage | Local filesystem outside version control |
| Identification | `filetype`, custom signature checks; optional libmagic |
| Image analysis | Pillow |
| Video and audio | FFmpeg, FFprobe |
| Integrity | SHA-256 via Python `hashlib` |
| Encryption | Established cryptographic libraries; evaluate `wa-crypt-tools` compatibility |
| Batch processing | Bounded local worker processes |
| Testing | Pytest, Playwright |
| Code quality | Ruff, TypeScript tooling |
| Version control | Git and GitHub |

Dependency versions and licenses will be reviewed and pinned during implementation. Listing a tool does not imply that it is integrated or endorsed.

## Security and privacy

Unknown binary files can contain malformed structures, malicious payloads, or content designed to exhaust system resources. Local operation reduces exposure but does not eliminate those risks.

Planned controls include:

- Bind the local service to loopback only; validate Host and Origin headers and protect state-changing browser requests.
- Use server-generated file identifiers and reject path traversal, symlink escapes, and unsafe filenames.
- Preserve originals and separate inputs, temporary files, previews, and outputs.
- Stream data in bounded chunks; enforce file, batch, decoded-pixel, memory, CPU, disk, and execution-time limits.
- Invoke native media tools without shell interpolation and restrict their filesystem and network access in an appropriate sandbox.
- Validate outputs before release; serve downloads as attachments and isolate generated previews from active application content.
- Protect encryption keys, avoid sensitive logs, and provide explicit cleanup of temporary data.
- Review dependencies, scan for vulnerabilities, and test malformed inputs and security boundaries.

**Do not expose the initial unauthenticated application to the internet or LAN.** Authentication, tenant isolation, malware scanning, hardened processing isolation, durable distributed queues, secure object storage, and formal security verification are future public-deployment prerequisites.

Never commit personal media, recovered files, encryption keys, private reports, databases, credentials, or local storage to Git. Use synthetic or appropriately licensed test fixtures.

## Repository structure

Proposed layout as implementation progresses:

```text
unbin/
├── assets/
│   └── logo.svg
├── frontend/
│   ├── app/
│   ├── components/
│   ├── hooks/
│   └── lib/
├── backend/
│   ├── app/
│   ├── recovery_engine/
│   │   ├── detection/
│   │   ├── handlers/
│   │   ├── encryption/
│   │   ├── validation/
│   │   └── reporting/
│   ├── workers/
│   └── tests/
├── docs/
│   ├── ARCHITECTURE.md
│   ├── DECISIONS.md
│   ├── PROJECT_CONTEXT.md
│   ├── PROGRESS.md
│   ├── RECOVERY_LIMITATIONS.md
│   ├── ROADMAP.md
│   ├── SECURITY.md
│   └── TESTING.md
├── .gitignore
├── README.md
└── AGENTS.md
```

Only files actually committed to the repository should be considered available. Runtime storage is intentionally excluded from version control.

## Getting started

The application is not yet available to install or run. Setup and usage instructions will be added as the first working release is developed.

### Planned development prerequisites

- Windows 11 initially; cross-platform compatibility to be evaluated.
- A supported Python release (initial target: Python 3.12 or 3.13).
- A supported Node.js LTS release compatible with the selected Next.js version.
- Git, FFmpeg, and FFprobe.
- Sufficient free disk space for originals, derived outputs, temporary data, and exports.

The initial resource profile targets a typical personal computer with 8 GB RAM, streaming reads, and one active processing worker. These are design targets, not measured performance guarantees.

### Intended usage

1. Start Unbin locally when the application becomes available.
2. Select one or more unidentified files.
3. Run binary analysis and inspect identification evidence.
4. Restore validated media or attempt supported repair/decryption where applicable.
5. Download individual outputs, a batch archive, or the recovery report.

## Roadmap

- [x] Define the recovery problem and local-first scope.
- [x] Establish initial architecture, privacy principles, and technology choices.
- [x] Prepare initial project documentation and visual identity.
- [ ] Initialize the development environment and dependency management.
- [ ] Implement streaming analysis, hashing, signatures, and classification.
- [ ] Build format-specific validation and byte-preserving restoration.
- [ ] Evaluate encrypted containers and implement supported key-assisted recovery.
- [ ] Implement bounded file carving and selected repair methods.
- [ ] Build FastAPI endpoints, local job management, and SQLite persistence.
- [ ] Develop the Next.js interface, previews, and download workflows.
- [ ] Add automated tests, malformed-file testing, and resource-limit verification.
- [ ] Validate local batch recovery and publish an initial release.
- [ ] Evaluate production architecture, security requirements, and scalability.

### Future direction

Potential public deployment may introduce authentication, tenant isolation, PostgreSQL, private object storage, durable queues, independently scalable worker pools, observability, and infrastructure as code. These features are deliberately deferred until the local recovery engine demonstrates useful results.

## Recovery limitations

Unbin is not a raw disk recovery or phone undelete tool. It operates on files already available to the user.

- A matching signature is evidence of a possible format, not proof of file integrity.
- Encrypted data may require the correct key and a compatible decryption implementation.
- Missing, overwritten, or irretrievably fragmented bytes cannot be reliably recreated.
- Recovered thumbnails and cached assets may not represent the original full-resolution media.
- Successful decoding does not prove that a file contains every byte of its original content.
- Some damaged files may be only partially recoverable or not recoverable at all.

Unbin will report uncertainty and failures instead of presenting guessed or fabricated content as recovered media.

## Testing strategy

The planned test suite will cover known-good media, incorrect extensions, truncated inputs, corrupted containers, random data, embedded signatures, ambiguous formats, oversized decoded images, invalid keys, interrupted jobs, and safe download behavior.

Key acceptance criteria include byte-for-byte preservation of intact inputs, accurate classification on a labeled test corpus, bounded resource consumption, explicit failure reporting, and no modification of original files.

## Contributing

Unbin is at an early design stage. Contributions, if enabled by the maintainer, should focus on reproducible improvements to identification, validation, recovery, security, documentation, and testing.

Open an issue or propose a design before introducing major architectural changes. Include synthetic or properly licensed test fixtures, expected behavior, and regression tests with recovery-related changes. Never attach private media, secrets, or encryption keys to public issues or pull requests.

## Security reporting

Do not publish exploit details, private files, or credentials in public issues. Use GitHub's private vulnerability reporting feature if enabled, or request a private reporting channel from the maintainer without including sensitive details in the public request.

## License

Unbin is licensed under the [Apache License 2.0](LICENSE).

---

<div align="center">
  <strong>Unbin</strong><br />
  Identify. Restore. Recover.<br />
  <sub>Built around privacy, integrity, and evidence-based recovery.</sub>
</div>
