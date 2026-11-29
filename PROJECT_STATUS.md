# CodeMind — Engineering Handoff

Review date: 2026-11-29

## Repository and current state

- Repository: https://github.com/nkrishnakarthik2007-hash/nkk-codemind
- Default branch: `main`; last observed main commit: `96f5038c1b31a336d04c5fcca57a7c88e4fcfaec`.
- No published release or live app deployment was found.
- Six repositories are visible under the connected account; no additional user-owned repository beyond the six tracked projects was identified.

## Active development

- Draft PR #6: https://github.com/nkrishnakarthik2007-hash/nkk-codemind/pull/6
- Branch: `feature/cpu-first-codemind-lab`
- Adds the CPU-first CodeMind Lab package on the reviewed GAMA upstream dependency.
- Includes Ollama discovery, sequential profiling, memory reserve checks, local/OpenAI-compatible backends, bounded sequential composition, a 6 GB target profile, and tests.
- Latest PR workflow run [46117944117](https://github.com/nkrishnakarthik2007-hash/nkk-codemind/actions/runs/46117944117) passed. Ubuntu and Windows Python 3.10, 3.11 and 3.12 all passed; lint and package tests passed.
- The last main-branch workflow failed on Windows because pathlib produced `src\\login.py` instead of the normalized `src/login.py`. PR #6 includes the `.as_posix()` correction and the full Windows matrix passes on the PR head. Main remains unchanged until merge.

## What works and what does not

- The existing CLI stores/searches knowledge, queries local Ollama or an explicitly selected hosted provider, inspects a workspace read-only, and creates a local support bundle.
- PR #6 adds the separate model lab and profiling CLI.
- It does not yet edit project files, execute development commands, provide a desktop Model Center, or expose a unified local OpenAI-compatible server.
- No real model benchmark has been run on the user's laptop. CI uses mocked provider responses. The 6 GB profile is a target, not a guarantee.
- No user-facing GUI feedback form exists. The CLI has an explicit diagnostics bundle flow and an opt-in upload path that verifies a private GitHub destination; there is no automatic error upload.

## Security and performance

- Keep remote inference opt-in; prompts and selected workspace excerpts leave the device when a hosted provider is explicitly selected.
- Keep API keys out of config files and repository history.
- URL ingestion needs DNS-rebinding/redirect hardening before unattended fetching.
- GAMA code-execution benchmark suites remain disabled until a proper OS-level sandbox exists.
- Add process-level peak RSS measurement and saveable JSON profiles after collecting a first real laptop baseline.

## Exact next steps

1. Review PR #6; do not merge or publish automatically.
2. Run `discover` and `profile` on the user's Windows laptop with the small Ollama models and save the actual results.
3. Add JSON profile export and process RSS measurement, clearly separating system-wide free RAM from process memory.
4. Harden URL ingestion before unattended documentation downloads.
5. Implement permission-controlled patch editing, test execution, timeouts and rollback only after the CLI engine is measured.
6. Keep all autonomous file edits and command execution behind explicit user approval.

## Daily review — 2026-11-30

### Latest verification
- Latest observed main commit remains `96f5038c1b31a336d04c5fcca57a7c88e4fcfaec` (2026-11-26), which sets JSON content type for GitHub API calls.
- Draft PR #6 remains open. Its six Windows/Ubuntu Python 3.10, 3.11 and 3.12 jobs all passed in run [46117944117](https://github.com/nkrishnakarthik2007-hash/nkk-codemind/actions/runs/46117944117).
- The existing CLI's `diagnostics` command creates a local support ZIP. Upload is a separate explicit `--upload` action to a private GitHub repository. There is no interactive in-app feedback form; the current support-bundle flow is the appropriate CLI-level channel.
- No release or live application deployment was found. No real Ollama benchmark or target-laptop RAM measurement has been run.
- The 6 GB profile remains a target, not a measured guarantee. The model lab is separate from the existing CLI and does not yet provide autonomous editing or command execution.

### Exact next steps
1. Run `discover` and `profile` on the target Windows laptop and preserve real output.
2. Add JSON profile export and process peak-RSS measurement, clearly separating process memory from system-wide free RAM.
3. Harden URL ingestion against DNS rebinding and redirects before unattended fetching.
4. Keep GAMA code-execution suites disabled until OS-level sandboxing is available.
5. Implement patch-based editing only with explicit approval, diff preview, bounded commands, timeout and rollback.
