# ZCC Log Explorer Community Guide

ZCC Log Explorer helps engineers turn Zscaler Client Connector support bundles and individual logs into a structured, local-first investigation. It is an independent SecureDynamics community project and is not affiliated with, endorsed by, or supported by Zscaler.

## Why use it

- Start with a conclusion-first guided summary instead of manually searching every file.
- Separate ZIA, ZPA, and shared network evidence so investigations stay focused.
- Identify missing evidence before drawing conclusions.
- Explore tunnel, packet, PAC, error-code, and raw-log evidence in one local interface.
- Keep uploaded diagnostics on the workstation for a temporary browser session.

## Quick start

### macOS or Linux

```bash
git clone https://github.com/SecureDynamicsInc/ZCC_Analysis.git
cd ZCC_Analysis
./start.sh
```

### Windows PowerShell

```powershell
git clone https://github.com/SecureDynamicsInc/ZCC_Analysis.git
cd ZCC_Analysis
.\run_ui.ps1
```

Open the local HTTP address printed by the launcher, normally [http://127.0.0.1:8501](http://127.0.0.1:8501) or the next available port. Do not use HTTPS.

## A useful first investigation

1. Start in **Novice** mode and select the relevant service area.
2. Upload a support ZIP or an individual supported log locally.
3. Begin with the guided summary and evidence checklist.
4. Switch to **Pro** mode only when deeper inspection is useful.
5. Correlate packet evidence with Wireshark when a capture is available.
6. Refresh, reset, or start a new upload when finished to destroy the temporary workspace.

## Protect customer data

Never post real support bundles, logs, packet captures, PAC files, screenshots, customer configuration, identifiers, or other production-derived evidence in the Wiki, Discussions, or Issues.

Redaction is not sufficient for public examples. Create examples from scratch using domains such as `example.com` and documentation IP ranges defined by RFC 5737.

## Community participation

- Use [Issues](https://github.com/SecureDynamicsInc/ZCC_Analysis/issues) for reproducible bugs, documentation corrections, missing codes, and enhancement requests.
- Use [Discussions](https://github.com/SecureDynamicsInc/ZCC_Analysis/discussions) for general usage questions, safe workflow ideas, and community knowledge.
- Use [private vulnerability reporting](https://github.com/SecureDynamicsInc/ZCC_Analysis/security/advisories/new) for security concerns.
- External pull requests are not accepted. Maintainers independently implement and review accepted work.

## More documentation

- [README](https://github.com/SecureDynamicsInc/ZCC_Analysis#readme)
- [Data handling](https://github.com/SecureDynamicsInc/ZCC_Analysis/blob/main/docs/DATA_HANDLING.md)
- [Support](https://github.com/SecureDynamicsInc/ZCC_Analysis/blob/main/SUPPORT.md)
- [Security policy](https://github.com/SecureDynamicsInc/ZCC_Analysis/security/policy)
- [Contributing](https://github.com/SecureDynamicsInc/ZCC_Analysis/blob/main/CONTRIBUTING.md)
