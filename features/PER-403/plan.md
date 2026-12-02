# Plan — PER-403 (v1)

- made from: ticket
- source: LLM planner
- needs plan review: yes
- track hint: quick
- loop: feature_with_architecture
- delivery: delivery
- PR fixes run automatically: pr_fix_minor, pr_fix_moderate (other PR comments go to a person)

Adds a command-line URL argument to app.py. It introduces a new user-facing input (a CLI setting with an exit-code-2 error contract), so it goes through feature_with_architecture even though it is one repo and a small change.

## Steps

1. [ ] **analyst (requirements)** — Turns the ticket's requirements and acceptance criteria into Given/When/Then requirements.
   - focus: Cover the URL argument, the default CNN URL when no argument is given, and the exit-code-2 validation for non-http(s) or hostless URLs. Keep the JSON output keys, the Q&A session, model and prompts, and main.py out of scope.
2. [ ] **architect (hld)** — The program's invocation interface changes (a new argument, a stderr error and exit code 2), and the HLD fixes that contract.
   - focus: Define the argparse interface, where validation runs so it happens before extract_article or any model call, the exit-code contract, and how tests mock extract_article, summary and answering.
3. [ ] **scrum_master (breakdown)** — Splits the work into ordered, implementable stories: CLI and validation, tests and dev dependency, README.
   - focus: Keep the split small. Do not invent stories for out-of-scope areas.
4. [ ] **designer (lld)** — Gives the developer a file-level plan for app.py, the tests, pyproject and the README.
   - focus: Name the functions to change in app.py, the test file layout, and the pytest dev dependency setup for `uv run pytest`.
5. [ ] **test_architect (tests)** — The acceptance criteria have edge cases (not-a-url, ftp://, https://) and an offline, no-API-key requirement that should be pinned as tests.
   - focus: Map cases 1:1 to the acceptance criteria. Make sure no test needs network access or GOOGLE_API_KEY.
6. [ ] **merge_pack (pack)** _(auto)_ — Loop feature_with_architecture: Deterministic merged_plan.md from ordered specs and story summaries.
7. [ ] **critic (consistency_check)** — Several spec documents (requirements, HLD, breakdown, stories, tests) must agree.
   - focus: Check that the validation-before-download ordering and exit code 2 are consistent across all documents.
8. [ ] **architect_gate (review)** _(auto)_ — Human approval of specs and this plan before Dev.
9. [ ] **dev** _(auto)_ — Loop delivery.
10. [ ] **pre_pr_qa** _(auto)_ — Loop delivery.
11. [ ] **open_pr** _(auto)_ — Loop delivery.
12. [ ] **pr_review** _(auto)_ — Loop delivery.
13. [ ] **merge** _(auto)_ — Loop delivery.

## Skipped roles

- **tpm_gate** — The ticket states scope and acceptance criteria clearly, so no product sign-off is needed.
