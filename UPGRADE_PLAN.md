# Reliability and controlled upgrades

Status: design requirements, not implemented.

- Use a stable release signing key kept outside source control; Android must verify matching package and signing identity. Never distribute CI debug keys as production credentials.
- Check a trusted HTTPS release manifest; verify signature, version and APK SHA-256 before offering an update. Require user approval and Android installer confirmation. No silent arbitrary code execution.
- Run build, unit and device tests before publishing; keep known-good releases. Recovery requires compatible signed packages and Android-supported installation procedures; do not promise silent downgrade.
- Store private memory locally; provide export, deletion and backup. Never commit personal data to the public repository.
- Add a local language model with explicit download consent and device resource tests. Voice services may require connectivity.
- Separate proposed improvements from approved releases; no autonomous source modification or publishing without review.
- Test microphone, speech, memory persistence, offline behavior, update integrity, interruption recovery and battery use on target device.
