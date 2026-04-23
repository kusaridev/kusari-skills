# Kusari Security Skills

AI-native security scanning and remediation skills for Claude Code, powered by [Kusari Inspector](https://kusari.dev).

## Skills

| Skill | Description |
|-------|-------------|
| `/kusari-change-evaluate` | Run a security scan against a git revision. Presents health score, code mitigations, and dependency mitigations. |
| `/kusari-change-fix` | Walk through scan findings interactively. Apply code fixes with approval and get enriched dependency remediation guidance. |

## Installation

Install from the Claude Code plugin marketplace:

```bash
claude plugin install kusari
```

### Prerequisites

- **[Kusari CLI](https://github.com/kusaridev/kusari-cli)** v1.0.0+ installed and authenticated (`kusari auth login`)
- **Git** repository
- **jq** for JSON parsing (`brew install jq` on macOS) -- only needed for CLI fallback

## How It Works

### Scanning (`/kusari-change-evaluate`)

The scan skill tries the `kusari-inspector` MCP server first. If unavailable, it falls back to the CLI pipeline which flows through three bash scripts:

1. **`common.sh`** -- Shared utilities: prerequisite checks, default branch detection, error formatting, and the `run_kusari_scan` wrapper that captures SARIF output
2. **`scan.sh`** -- Orchestrator that validates prerequisites, runs the scan, parses SARIF, and outputs structured JSON
3. **`parse-sarif.sh`** -- Extracts `ScanResult`, `CodeMitigation[]`, and `DependencyMitigation[]` from SARIF 2.1.0 output using jq

### Remediation (`/kusari-change-fix`)

The remediation skill uses scan results from the conversation context:

- For each **code mitigation**: shows context, severity, and suggested fix. Applies approved fixes via the Edit tool.
- For each **dependency mitigation**: enriches findings with remediation guidance from Kusari Inspector (when available). Notes that manual resolution is required.

## Verifying a release

Each release of this plugin is signed by the release workflow using [Sigstore](https://www.sigstore.dev/) keyless signing backed by the GitHub Actions OIDC identity. The certificate embedded in the signature bundle names the exact workflow and tag that produced it, and the signature is recorded in the Sigstore transparency log (Rekor) — so a valid verification proves both authenticity and that the signature can't be silently withdrawn. No publisher-only credential is required to verify.

Replace `vX.Y.Z` with the release you want to verify:

```bash
gh release download vX.Y.Z --repo kusaridev/kusari-skills

git fetch --tags https://github.com/kusaridev/kusari-skills.git
cosign verify-blob \
  --bundle vX.Y.Z.sig \
  --certificate-identity "https://github.com/kusaridev/kusari-skills/.github/workflows/release.yml@refs/tags/vX.Y.Z" \
  --certificate-oidc-issuer "https://token.actions.githubusercontent.com" \
  <(git cat-file -p vX.Y.Z)
```

A successful verification confirms:

- The signature was produced by `.github/workflows/release.yml` on this repository, invoked by the tag `vX.Y.Z`.
- The tag content matches what was signed at release time.
- The signature has a Rekor inclusion proof dated at release time.

## Scan Output

Scan results are presented directly in the conversation with:

- Health score (0-5) and status (Clean/Flagged/Error)
- Summary and recommendation
- Code mitigations with file path, line number, severity, and flagged code
- Dependency mitigations with severity and description
- Link to the Kusari Console (when available)
