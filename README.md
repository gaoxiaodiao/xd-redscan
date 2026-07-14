# XD RedScan

[English](README.md) | [简体中文](README.zh-CN.md)

<div align="center">

## See what an attacker sees — before they act.

**A local-first, red-team-inspired security scanner for macOS.**

Your Mac may look secure while still exposing dangerous trust relationships, persistence paths, credential-access opportunities, and privilege-escalation routes.

**XD RedScan turns hidden attack surface into evidence you can see, understand, and reduce.**

</div>

<p align="center">
  <img alt="Platform" src="https://img.shields.io/badge/platform-macOS-111111">
  <img alt="Approach" src="https://img.shields.io/badge/approach-red--team--inspired-b42318">
  <img alt="Default mode" src="https://img.shields.io/badge/default-read--only-175cd3">
  <img alt="Status" src="https://img.shields.io/badge/status-early%20development-f79009">
</p>

> [!IMPORTANT]
> XD RedScan is in early development. The first tagged release is not available yet. Version 0.1 will focus on a small set of high-signal, explainable, read-only checks rather than a large collection of shallow scripts.

## Why XD RedScan?

macOS includes strong security protections. Real-world risk, however, often lives in the relationships between applications, identities, permissions, files, services, and user decisions.

Attackers do not ask whether a Mac *looks* secure. They ask:

- Which trusted application can reach a sensitive secret?
- Which privileged process loads a file that another user can modify?
- Which `sudo` rule turns convenience into privilege escalation?
- Which LaunchAgent or LaunchDaemon can survive login or reboot?
- Which signed binary, helper, script, or path can be abused as part of a chain?
- Which security signal is missing, degraded, or impossible to verify?

XD RedScan asks the same questions for defensive purposes.

It does not stop at “this looks suspicious.” A useful finding should show what was observed, why the condition matters, when it is exploitable, and what the user can do next.

## The promise

**No credential dumping. No silent system changes. No cloud upload. No “everything is critical.”**

XD RedScan is designed to:

- inspect the local Mac from an attacker-informed perspective;
- remain read-only by default;
- collect the minimum evidence needed to explain a risk;
- distinguish observations from assumptions;
- expose visibility gaps instead of pretending they do not exist;
- produce findings that humans can review and tools can consume.

## What XD RedScan will inspect

| Area | Example questions | Goal |
| --- | --- | --- |
| Credential-access paths | Which applications are trusted to request access to security-sensitive Keychain items? | Reveal unexpected trust relationships without reading the secret itself. |
| Privilege escalation | Do `sudoers` rules, writable scripts, wildcards, environment variables, or indirect execution paths create an escalation route? | Evaluate practical exploitability, not just match keywords. |
| Persistence | Can LaunchAgents, LaunchDaemons, login items, background items, or shell startup files be modified or redirected? | Identify persistence paths that cross a trust boundary. |
| Trust and identity | Is an executable signed, notarized, expected, and owned by the identity it claims to represent? | Make code identity and trust assumptions visible. |
| Permissions and ownership | Can a lower-privileged user modify a file consumed by a higher-privileged process? | Detect dangerous write and ownership relationships. |
| Security visibility | Was a check blocked by permissions, unsupported behavior, or missing data? | Report the gap instead of reporting a false pass. |

The catalog will grow only when a check has a clear threat model, observable evidence, conservative interpretation, privacy review, and repeatable tests.

## Planned v0.1 scope

The first public release is intentionally small:

1. **Chrome Safe Storage trust audit**  
   Inspect the authorization relationship around Chrome Safe Storage and flag unexpected application identities without reading or exporting browser credentials.

2. **Dangerous `sudo` configuration audit**  
   Evaluate `NOPASSWD`, writable execution targets, unsafe wildcards, controllable environments, and indirect command paths in context.

3. **Launchd persistence audit**  
   Inspect LaunchAgents and LaunchDaemons for unsafe ownership, writable targets, missing executables, suspicious locations, and privilege-boundary violations.

4. **Stable finding and JSON report contracts**  
   Give every check a stable identifier, severity, confidence, status, evidence, explanation, and remediation guidance.

5. **Environment and visibility diagnostics**  
   Make missing permissions and unsupported observations explicit through a `doctor` workflow.

## What a finding looks like

The following is an illustrative example, not output from a released build:

```text
HIGH  keychain.chrome_safe_storage_acl
Unexpected application identity can request access to Chrome Safe Storage

Observed
  Path:        /Applications/UnknownTool.app/Contents/MacOS/UnknownTool
  Signed:      yes
  Team ID:     EXAMPLE123
  Expected:    no

Why it matters
  This authorization may create a credential-access path if the user approves
  the request or the current Keychain access policy permits access.

What to do next
  1. Verify whether the application is intentionally trusted.
  2. Review the Keychain item's access control settings.
  3. Remove the authorization or the application if it is not trusted.

Confidence: high
Status:     failed
```

A machine-readable finding is expected to include a stable contract similar to:

```json
{
  "schema_version": "1.0",
  "finding_id": "XD-RS-001",
  "check_id": "keychain.chrome_safe_storage_acl",
  "title": "Unexpected application identity can request access to Chrome Safe Storage",
  "severity": "high",
  "confidence": "high",
  "status": "failed",
  "summary": "An application outside the expected Chrome process family is authorized.",
  "evidence": [
    {
      "type": "authorized_application",
      "path": "/Applications/UnknownTool.app/Contents/MacOS/UnknownTool",
      "signed": true,
      "team_id": "EXAMPLE123",
      "expected_identity": false
    }
  ],
  "risk": "The authorization may create a credential-access path under specific user and Keychain policy conditions.",
  "remediation": [
    "Verify whether the application is intentionally trusted.",
    "Review and revoke unexpected Keychain authorization.",
    "Remove the application if it is not trusted."
  ]
}
```

## How findings are interpreted

Every finding should answer four questions:

1. **What was observed?**  
   The local fact or relationship that the check could verify.

2. **Why does it matter?**  
   The security impact and the conditions required for abuse.

3. **How certain is the conclusion?**  
   Confidence is separate from severity. A severe scenario with weak evidence must not be presented as a confirmed high-risk condition.

4. **What should happen next?**  
   A practical review or remediation path that does not require blind trust in the scanner.

Expected statuses:

| Status | Meaning |
| --- | --- |
| `passed` | The check completed and did not observe the defined risky condition. |
| `failed` | The check observed evidence that satisfies the finding conditions. |
| `warning` | The check observed a condition that needs review but is not sufficient for a failure. |
| `not_applicable` | The check does not apply to this system or configuration. |
| `permission_required` | The scanner could not obtain the visibility required to reach a conclusion. |
| `error` | The check could not complete reliably. |

> **A finding is not a verdict. A rule hit is not proof of compromise. Missing visibility is not proof of safety.**

## Design principles

### Think like an attacker. Act like a defender.

XD RedScan uses red-team thinking to reveal defensive gaps. It is not an exploitation framework.

### Local-first

Core scans and reports stay on the user's Mac. Network access must not be required for core local analysis.

### Read-only by default

Observation comes before modification. The scanner must not silently change Keychain settings, `sudoers`, launchd configuration, permissions, or application state.

### Evidence before conclusions

Findings must be grounded in observable evidence. Assumptions, heuristics, and unavailable signals must be labeled clearly.

### Metadata, not content

Checks should prefer identities, paths, ownership, permissions, signatures, configuration metadata, and trust relationships over document contents, credentials, messages, browser data, or other private content.

### Explainable by construction

A check is incomplete if the user cannot understand why it fired, what evidence supports it, and what action is safe to take.

### Conservative severity

A scary possibility is not automatically a high-severity finding. Severity must reflect impact, prerequisites, reachability, and confidence.

### Repeatable and testable

Core logic should be deterministic and testable against fixtures. The same evidence should produce the same interpretation.

## Safety and privacy boundary

XD RedScan will not use a “proof” that creates more risk than the condition being tested.

By default, the project must not:

- read, export, print, or store passwords, tokens, cookies, encryption secrets, private keys, or document contents;
- decrypt browser data to prove that a credential-access path exists;
- execute destructive payloads or establish persistence;
- bypass user consent prompts or weaken platform protections;
- silently modify system configuration or remove software;
- upload scan data, identifiers, or reports to a remote service;
- hide uncertainty, missing permissions, unsupported behavior, or collection gaps;
- claim that a passing scan means the Mac is fully secure.

Any future active validation must be explicitly requested, narrowly scoped, non-destructive, auditable, and designed so that the validation itself does not expose sensitive data.

## Getting started

XD RedScan is currently pre-release and does not yet provide an installable scanner.

Follow development through:

- [Issues](https://github.com/gaoxiaodiao/xd-redscan/issues)
- [Releases](https://github.com/gaoxiaodiao/xd-redscan/releases)

The target v0.1 command surface is:

```bash
# Run all available checks
xd-redscan scan

# Run one check
xd-redscan check keychain.chrome_safe_storage_acl

# List available checks
xd-redscan list

# Produce a machine-readable report
xd-redscan scan --format json

# Write the report to a file
xd-redscan scan --output ./xd-redscan-report.json

# Show permission, capability, and visibility gaps
xd-redscan doctor
```

The command names and JSON contract may change before the first tagged release. After v0.1, incompatible contract changes should require a documented schema version change.

## Initial check catalog

| Finding ID | Check ID | Area | Status |
| --- | --- | --- | --- |
| `XD-RS-001` | `keychain.chrome_safe_storage_acl` | Credential-access path | Planned for v0.1 |
| `XD-RS-002` | `privilege.sudo_rules` | Privilege escalation | Planned for v0.1 |
| `XD-RS-003` | `persistence.launchd` | Persistence | Planned for v0.1 |

A check ID should describe the mechanism being inspected. A finding ID should remain stable after public release so reports, discussions, tests, and integrations can refer to the same condition over time.

## Contributing

XD RedScan welcomes defensive macOS security research, check implementations, fixtures, documentation, false-positive reports, and remediation improvements.

A new check should include:

- a clear threat model and trust boundary;
- the exact evidence source used by the check;
- prerequisites and exploitability conditions;
- privacy and data-minimization analysis;
- false-positive and false-negative considerations;
- deterministic human-readable and JSON output;
- fixture-based unit tests and relevant macOS integration tests;
- safe remediation guidance;
- a stable check identifier and documented result contract.

**A check will not be accepted merely because it prints alarming output.**

Until contribution templates are added, please open an issue describing the proposed check, evidence source, expected risk, privacy impact, and testing strategy before submitting a large pull request.

## Responsible use

Use XD RedScan only on systems you own or are explicitly authorized to assess.

The project is intended for defensive auditing, education, research, and risk reduction. It is not intended to facilitate credential theft, unauthorized persistence, security-control bypass, or access to another person's data.

Do not publish unredacted scan reports that contain personal paths, usernames, application identities, organization identifiers, or other sensitive metadata.

## Security reports

Please do not post secrets, credentials, exploit details affecting users, or unredacted scan output in a public issue.

A dedicated `SECURITY.md` and private vulnerability-reporting path will be added before the first tagged release. Until then, publish only a minimal, redacted description sufficient to establish contact with the maintainer.

## FAQ

### Is XD RedScan an attack framework?

No. It applies attacker-informed reasoning to defensive local auditing. The default behavior is read-only, explainable, and evidence-based.

### Does a passing scan prove that my Mac is secure?

No. A scan covers only the checks, evidence sources, permissions, and platform behaviors available at that time. Passing means the defined condition was not observed; it is not a guarantee of complete security.

### Will XD RedScan read my passwords or browser data?

No. The project is designed to identify risky trust relationships and access paths without collecting the protected content itself.

### Will it automatically fix findings?

Not in v0.1. Early releases will explain the evidence and provide review or remediation guidance. Any future automated response must be explicit, previewable, auditable, and reversible where possible.

### Does it require administrator privileges?

Not every check should. Some checks may require elevated visibility. When required access is unavailable, the result should be `permission_required` rather than a false pass.

### Does it upload reports?

No. Core scanning is local-first. Export or sharing must be an explicit user action.

## Roadmap

### v0.1 — First visible attack paths

- CLI and stable report envelope
- Chrome Safe Storage trust audit
- dangerous `sudo` configuration audit
- launchd persistence audit
- human-readable and JSON output
- permission and visibility diagnostics
- fixture-based tests and macOS CI

### v0.2 — Broader local trust review

Potential areas, subject to evidence and safety review:

- TCC and sensitive permission relationships
- login items and background items
- shell startup and `PATH` hijacking conditions
- application identity, code-signing, and notarization checks
- privileged helpers and writable dependency paths
- baseline comparison and report diffing

### Later

- a documented check-authoring contract
- reusable fixture and replay tooling
- signed releases and package-manager distribution
- consent-based, redacted report export
- community-maintained check packs with explicit trust and versioning

The roadmap is directional, not a promise. Checks ship when their evidence model, privacy boundary, and tests are strong enough.

## Support the project

If the idea resonates with you:

- star the repository;
- share it with macOS users, developers, and defenders;
- open a well-scoped issue;
- contribute a check, fixture, test, or explanation;
- challenge weak assumptions and help reduce false positives.

**Security improves when hidden trust becomes visible.**

## License

XD RedScan is released under the [Apache License 2.0](LICENSE).
