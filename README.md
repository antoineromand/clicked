# Clicked

> Codename. The final product name is still to be chosen.

Clicked replaces the paper business card. A professional designs their card on their phone, then shares it by NFC, QR code or email. The person receiving it doesn't need to install anything: they open the card in their browser and add it to their contacts.

The app also keeps a **meeting log**: every card you receive is saved with the context of the meeting (where, when, a note).

*We clicked.* Clicked helps you stay in touch with the people you clicked with.

## Project status

The project is just starting: no code has been written yet. The first milestone lays the foundations (API, database, continuous integration, deployment).

Progress is tracked in the [milestones](../../milestones) and [issues](../../issues).

## Tech stack

- **Backend** (`backend/`): Java 25, Spring Boot, Spring Modulith, built with Gradle (Kotlin DSL)

## Git conventions

### Branches

One branch per issue: `<issue-number>-<short-description>`

Example: `7-google-sign-in`

### Commits

Commits follow [Conventional Commits](https://www.conventionalcommits.org/):

    <type>(<scope>): <summary>

- **Types:** `feat`, `fix`, `refactor`, `test`, `docs`, `chore`, `ci`, `build`
- **Scopes:** `api`, `mobile`, `infra`, `docs`
- **Summary:** imperative mood, lowercase, no trailing period, 72 characters max

Examples:

    feat(api): verify google id token
    fix(mobile): keep sync queue when app is killed
    ci(infra): run backend tests on pull requests

### Pull requests

One pull request per issue, with `Closes #<issue-number>` in the description.
