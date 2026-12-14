# CLAUDE.md

Guidance for Claude Code in this repository. The commands, layout, conventions and do-not-touch list are in [`AGENTS.md`](AGENTS.md); follow that file.

Claude-specific notes:

- This is cryptographic code. Prefer a failing test that demonstrates a problem over a speculative fix, and don't change the commitment or proof encoding without an approved Ideas discussion.
- The Schnorr proof shows knowledge of a key derived from `(value, salt)`, bound to the commitment. It does not prove the commitment opens to a valid value before reveal. Don't describe it otherwise in docs or comments.
- Never put real secrets in tests or examples, and never discuss unfixed vulnerabilities in issues, PRs or commit messages. Use private vulnerability reporting (`SECURITY.md`).
