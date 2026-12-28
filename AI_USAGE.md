# Contributions and verification

The project owner defined the scope and acceptance criteria, selected design options and made merge decisions. Examples include the scope through order entry, the request for market-wide validation and the default reconnect policy.

Claude (Anthropic, via Claude Code) drafted architecture and wrote substantial portions of the implementation, tests, documentation and measurement tooling. The [original development record](docs/archive/development-record.md) preserves the detailed division of work, corrections and review checklists. References there describe the tree at each milestone.

Codex assisted with the English guide, documentation organization, benchmark argument checks and regression tests, script permissions and output directory safeguards, and transcribing the instruction counts from two CI jobs after a libc package change.

Automated tests and benchmark logs describe the behavior of specific builds. Open manual review items remain unverified.
