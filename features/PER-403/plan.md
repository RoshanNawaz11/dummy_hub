# Plan — PER-403 (v2)

- made from: ticket
- source: LLM planner
- needs plan review: yes
- track hint: quick
- loop: feature_with_architecture
- delivery: delivery
- PR fixes run automatically: pr_fix_minor, pr_fix_moderate (other PR comments go to a person)

Add a documented command-line URL argument with validation and exit-code behaviour to app.py, plus tests, a dev dependency and README. This is a new invocation interface, so it needs the architecture loop.

## Steps

1. [ ] **analyst (requirements)** — Turn the ticket's requirements and acceptance criteria into Given/When/Then requirements.
   - focus: Cover the supplied-URL, default-URL, invalid-URL (exit code 2 before any download or model call) and --help behaviours. State that the JSON output keys and the Q&A session stay unchanged.
2. [ ] **architect (hld)** — The program gains a new documented invocation interface (argument, stderr error, exit code 2) that the HLD should pin down.
   - focus: Specify the argparse interface, where URL validation happens relative to extract_article, and the exit-code and stderr contract. Keep main.py, the model, the prompts and the Q&A loop out of scope.
3. [ ] **scrum_master (breakdown)** — The loop requires a breakdown; the work splits into the CLI change, the test setup and the README.
   - focus: Keep the stories small and ordered: CLI parsing and validation first, then the pytest setup and tests, then the README.
4. [ ] **designer (lld)** — The developer needs a file plan covering app.py, the new tests, the dev dependency and the README.
   - focus: Name the files to touch and the interface of the validation helper. Make the tests run offline by mocking extract_article, summary and answering.
5. [ ] **test_architect (tests)** — The acceptance criteria have edge cases worth pinning as tests: not-a-url, ftp://example.com/a and https:// must each exit 2 without calling extract_article.
   - focus: Map test cases 1:1 to the first three criteria. Assert that uv run pytest needs no network access and no GOOGLE_API_KEY.
6. [ ] **merge_pack (pack)** _(auto)_ — Loop feature_with_architecture: Deterministic merged_plan.md from ordered specs and story summaries.
7. [ ] **critic (consistency_check)** — The loop requires a cross-check so that requirements, HLD, stories and tests agree on the exit-code and default-URL behaviour.
8. [ ] **architect_gate (review)** _(auto)_ — Human approval of specs and this plan before Dev.
9. [ ] **dev** _(auto)_ — Loop delivery.
10. [ ] **pre_pr_qa** _(auto)_ — Loop delivery.
11. [ ] **open_pr** _(auto)_ — Loop delivery.
12. [ ] **pr_review** _(auto)_ — Loop delivery.
13. [ ] **merge** _(auto)_ — Loop delivery.

## Skipped roles

- **tpm_gate** — The ticket states the scope and acceptance criteria clearly, so no product sign-off is needed.
