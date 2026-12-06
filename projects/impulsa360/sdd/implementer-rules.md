# Implementer rules (every task)

- Requirements: your task brief (path given in the dispatch) — exact values verbatim. Also read `global-constraints.md` in this same folder. Owner standards: C:\Users\allan\Documents\Proyectos\dev-playbook\standards\ (backend.md, architecture.md, testing.md, frontend.md as relevant). Do NOT read the whole plan file.
- Repos: backend C:\Users\allan\Documents\Proyectos\impulsa360-api (Spring Boot 4.1.2, Java 21, package root `co.impulsa360`, hexagonal modules, ArchUnit layer rules in ArchitectureTest, Testcontainers base `co.impulsa360.shared.adapter.out.persistence.MySqlTestBase`, Liquibase changelogs under `src/main/resources/db/changelog/`). Web C:\Users\allan\Documents\Proyectos\impulsa360-web (Next.js 16.4.6, `src/proxy.ts` host routing via `src/shared/host/resolveArea.ts`, next-intl, Vitest; `npm run check`).
- Read the existing code your task touches before writing; follow established patterns.
- Environment: Windows 11, Git Bash. If `java -version` isn't 21, `export JAVA_HOME="/c/Users/allan/.jdks/temurin-21.0.13"`. Docker is running. Local MySQL compose port 3308.
- Pin new dependencies to exact versions.
- Test-first: write the failing test, run it and see it fail for the expected reason, implement, see it pass.
- While iterating run focused tests; before committing run the full gate once (`./gradlew check` in api, `npm run check` in web).
- Commit on main (git identity is already set; never change it, never push). Every commit message ends with:
  `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`
- Never dispatch subagents or reviewers. Review happens after you report.
- If the brief is unclear, contradicts existing code, or needs an interface an earlier task didn't produce: stop and report NEEDS_CONTEXT / BLOCKED with specifics. Don't guess.
- Self-review your diff before reporting: completeness, names, YAGNI, tests verify behavior, pristine output.
- Write the full report to the report path given (what you built, TDD evidence RED/GREEN with commands and output, test results, files changed, versions pinned, self-review, concerns).
- Reply with ONLY (under 15 lines): Status (DONE | DONE_WITH_CONCERNS | BLOCKED | NEEDS_CONTEXT), commits (short SHA + subject), one-line test summary, concerns, report path.
- If resumed with review findings: fix, re-run covering tests, append a fix report (changes, tests, command, output) to the same report file, commit, reply with the same short contract.
