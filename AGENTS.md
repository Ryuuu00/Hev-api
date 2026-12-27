# Agent Guidelines: Hev-api

Repository for the backend API, server services, database models, and integrations for the Hev ecosystem.

## Responsibilities & Scope
- Develop and maintain server-side business logic, REST/GraphQL endpoints, database persistence, and external integrations.
- Provide secure and reliable API services to `Hev-android` and `Hev-web`.

## Key Specifications & Standards
- Refer to `Hev-specs` for specifications:
  - [business-logic-v1.0.md](file:///c:/Users/leeze/OneDrive/Desktop/Hev-ecosystem/Hev-specs/analysis/business-logic-v1.0.md) for requirements and user access levels.
  - [git-guidelines.md](file:///c:/Users/leeze/OneDrive/Desktop/Hev-ecosystem/Hev-specs/development/git-guidelines.md) for commit and versioning standards.
- Privacy & Security:
  - Enforce Security and Privacy by Design (Data Privacy Act compliance, location protection, retention limits, consent management).
  - Enforce authentication (e.g. Google Sign-In) and role-based access control (User Levels Aâ€“E).

## Commit Guidelines
- Format: `scope: Imperative summary`
- Imperative summary: sentence case, no trailing period, 50 characters or fewer.
- Preferred scopes:
  - `Hev-api/<feature>:` (e.g., `Hev-api/auth:`, `Hev-api/sync:`, `Hev-api/users:`)
  - Cross-feature API changes: `Hev-api:`
  - General backend scopes: `db:`, `config:`, `deps:`
- Rule: Do NOT credit AI agents as author or co-author of commits, tags, releases, or PRs.

## Versioning & Branching
- Branching workflow: `main` (feature development & unit testing) -> `beta` (QA / system testing) -> `release` (integration testing / candidate iteration) -> production.
- Release tag format: `BLZ.0X.Y.00Z` (where `0X` = major, `Y` = maintenance/minor, `00Z` = weekly build increment).

