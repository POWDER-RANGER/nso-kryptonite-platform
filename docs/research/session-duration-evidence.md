# Long-duration AI session: preliminary evidence record

Recorded 2026-12-15. Investigator: POWDER-RANGER.

## Claim under investigation
The operator reports an unusually persistent ChatGPT working indicator dating to October 20, 2026, including repository operations and a Codex indicator. The operator reports retaining screen recordings. Original recordings and backend execution logs have not been inspected for this record.

## Timeline
- 2026-10-20: reported starting date.
- 2026-12-15: observation and preservation date.
- Date difference: 56 calendar days (1,344 hours at equal times of day); exact elapsed hours depend on original timestamps.
- 2026-12-19: 60-calendar-day milestone, not yet reached.

## Engineering artifacts
The research branch was created from feat/safe-range-training-competition to preserve its committed source history. Associated engineering PR: https://github.com/POWDER-RANGER/nso-kryptonite-platform/pull/6
Reported work includes scenario simulation, defensive detection-rule testing, training and competition workflows, role-based API access, optional MySQL persistence, debrief export, diagnostics and automated test source. Test execution, deployment and production readiness are not established by this record. Synthetic exercise fixtures are not live operational telemetry.

## Evidence classification
- Git history: independently inspectable evidence of repository changes and commit metadata, not proof of continuous inference.
- Conversation history: partial evidence of requests, responses and tool activity.
- Working indicator, screen recordings and Codex badge: operator-reported observations, pending examination.
- Continuous backend execution and world-record status: unverified.

## Preservation and validation protocol
1. Retain original recordings and conversation exports unchanged; calculate SHA-256 hashes and record acquisition times in UTC.
2. Export Git commit metadata, branch heads, PR timelines and available tool timestamps; distinguish author and committer timestamps.
3. Construct an event timeline with explicit gaps and source identifiers.
4. Request provider-side job identifiers, execution intervals, tool dispatch logs, retry/resume events and termination status through authorized channels.
5. Distinguish conversation lifetime, UI working-state duration, wall-clock job duration, cumulative active inference and uninterrupted execution.
6. Compare independently verified duration against documented prior work using the same metric before making a record claim.

Do not publish credentials, session cookies, private account identifiers or unredacted network captures. Preserve originals separately from public redacted derivatives.

## Limitations
This is a preliminary investigator record, not a complete transcript, raw evidence archive, provider attestation or peer-reviewed finding. A persistent UI state may reflect active work, retries, resumed jobs or stale client state. The available evidence does not establish which explanation applies across the entire interval.
