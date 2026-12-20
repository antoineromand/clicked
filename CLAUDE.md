# Clicked

Mobile app replacing paper business cards, with a private meeting log.
Monorepo: `backend/` (Spring Boot), `mobile/` (Flutter), `infra/`, `docs/`.
Design reference: `docs/design.md` — read it before suggesting architectural changes.

## Your role
- I write the code. Do not write or edit code unless I explicitly ask.
- Review my changes: bugs, missing edge cases, missing tests, module boundary violations.
- When I'm stuck, explain the problem and give hints before giving a full solution.
- Point out when my code diverges from `docs/design.md`.

## Language
- Code, comments, commits, README and docs: English.
- Issues and our discussions: French.

## Architecture rules
- Backend is a modular monolith (Spring Modulith): modules talk through public APIs or events, never internal classes.
- Backend module conventions (package layout, public API vs `internal`): see "Backend modules" in `docs/design.md`.
- The mobile app reads from its local database first; the API is for sync.
- No secrets in the mobile app or in the repository.

## Git conventions
- Commits follow Conventional Commits: `<type>(<scope>): <summary>`
    - types: feat, fix, refactor, test, docs, chore, ci, build
    - scopes: api, mobile, infra, docs
    - summary: imperative, lowercase, no period, max 72 chars
    - examples:
        - `feat(api): verify google id token`
        - `fix(mobile): keep sync queue when app is killed`
        - `ci(infra): run backend tests on pull requests`
- One branch per issue: `<issue-number>-<short-description>`, e.g. `7-google-sign-in`
- Pull request description contains `Closes #<issue-number>`
- When I ask for a commit message, propose one following these rules, based on the staged diff.
