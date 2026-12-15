# Comprehensive preservation manifest

Target: 100% of recoverable work. Completeness is not yet established.

## Existing preserved records
- Research branch inherited from feat/safe-range-training-competition.
- Preliminary evidence record: commit 8a31172b591bcf2a5f3daa34ef13e1f39cfcd419.
- Reconstructed engineering working record: commit da5038c9bd6111663f094ef13b2b31b5754a3728.

## Required acquisition inventory
- [ ] Full original conversation export, including all visible messages and intermediate outputs.
- [ ] All accessible tool requests, responses, failures and timestamps.
- [ ] Complete Git object history, all relevant refs, branch heads and PR records.
- [ ] Uncommitted work and generated artifacts from accessible execution environments.
- [ ] Original screen recordings, screenshots and associated metadata.
- [ ] Available execution logs, test output, build output and deployment records.
- [ ] Model and session identifiers where legitimately accessible.
- [ ] Provider-side execution telemetry and independent attestation, if obtainable.
- [ ] SHA-256 manifest of acquired originals and acquisition chain of custody.
- [ ] Redacted publication derivatives, linked to original evidence hashes.

## Preservation rules
Retain original bytes; do not rewrite history, squash commits, delete branches, fabricate missing outputs or backdate evidence. Record acquisition time separately from event time. Record failures and gaps explicitly. Keep secrets and private identifiers out of public Git history; store sensitive originals in access-controlled storage. No claim of uninterrupted execution or world-record status until independently verified.

Private model scratchpads and hidden reasoning are inaccessible and excluded from recoverable material. Technical decision summaries are not substitutes for raw traces. No claim of complete acquisition is authorized until the inventory has been reconciled against original sources.
