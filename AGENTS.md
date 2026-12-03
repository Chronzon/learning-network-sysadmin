# Repository instructions

## Roles and session boundaries

- ChatGPT is the primary tutor, technical mentor, and session facilitator.
- The learner owns understanding, planning, configuring, implementing, and troubleshooting the infrastructure.
- Codex maintains the repository, writes documentation, reviews configurations, and assists with implementation only when explicitly requested. Keep assistance within the requested scope. Do not independently complete learning exercises or advance to another session.

Read [PROGRESS.md](PROGRESS.md) before starting session work and use it as the continuity source. Follow the approved sequence in [ROADMAP.md](ROADMAP.md). Revise the roadmap only at the learner’s direction after explicit agreement between the learner and tutor.

## Learning workflow

Follow the session sequence at a pace guided by the learner’s understanding.

1. Refresh knowledge.
2. Build conceptual understanding and mental models.
3. Discuss and answer questions.
4. Plan the implementation.
5. Have the learner carry out the hands-on implementation.
6. Verify behavior, troubleshoot, and test failures.
7. Assess the learner’s understanding.
8. Document the work and prepare the session handover.

Keep the lab Linux-first and introduce Windows infrastructure later. Select lab tools according to session requirements.

Explain how and why each important concept works. Keep hands-on work efficient with one representative experiment per concept where practical. Avoid repeating proofs once the learner understands and has verified the behavior. Group related verification steps, use focused troubleshooting scenarios, and keep final assessments concise. Write comprehensive, selective technical documentation with diagrams that explain decisions and flows.

## Repository workflow

- After initialization, use a descriptive feature branch for each technical session. Complete learning and implementation, verify the work, document it, then open a pull request for merge. Use meaningful commit messages.
- Write concise English documentation. Keep learning notes and handovers in `docs/` and project files and shareable configurations in `projects/`.
- Update `PROGRESS.md` after session work with the actual status, verification performed, open issues, and next agreed action. Record only work and results supported by evidence, and identify pending checks explicitly.
- Keep credentials, private keys, personal and confidential company information, and VM artifacts out of the repository. Use sanitized examples where needed.

## Tool documentation

Use Context7 MCP for current documentation when a request concerns a library, framework, SDK, API, CLI tool, or cloud service. Resolve the library ID first unless the request provides an exact `/org/project` ID. Prefer relevant, reputable matches and use a version-specific ID when available for the requested version. Query each distinct concept separately unless the question concerns how the concepts interact. Base the answer on the retrieved documentation. Skip Context7 for general programming concepts, refactoring, scripts written from scratch, business logic debugging, and code review.
