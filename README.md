# android-pr-checker

Independent, zero-context Android PR reviewer skill (`SKILL.md`) enforcing:

1. **appFramework** — Project structure, naming, `@Keep` / R8 safety, `StateFlow` exposure, coroutine/logging/error/build hygiene
2. **Jetpack Compose** — State hoisting, `<Feature>Action` (> 3 callbacks), lifecycle-aware collection, single-thing-per-file screens & components with `@Preview`, string/color/badge/dimension tokens, component reuse, edge-to-edge insets
3. **REST API** — Environment URLs, `ApiService` contract, `RetrofitManager` setup, `ApiResult` & `safeApiCall`, no extra wrapper interfaces, DTO isolation, no unrequested test/build churn

## Usage

Copy `SKILL.md` into your skill directory:

- **Workspace-level:** `.agents/skills/android-pr-checker/SKILL.md`
- **Global:** `~/.gemini/config/skills/android-pr-checker/SKILL.md`

Then ask your agent to review a `git diff` using the `android-pr-checker` skill.
