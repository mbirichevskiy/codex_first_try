# AGENTS.md

Guidance for AI/code agents working in this Unity project.

## Scope
- Applies to the whole repository unless a deeper `AGENTS.md` overrides it.

## Project Type
- Unity game project.
- Primary editable source is under `Assets/` and `Packages/`.
- Do not edit generated folders: `Library/`, `Temp/`, `Logs/`, `Obj/` (if present).

## Safe File Editing Rules
- Prefer editing C# scripts, ScriptableObjects, and project configs in text form.
- Preserve Unity `.meta` files; if you add/move assets, ensure matching `.meta` stays consistent.
- Never mass-rewrite YAML scene/prefab files unless required for the task.
- For scene/prefab changes, keep diffs minimal and avoid reformat-only modifications.
- Do not delete assets unless explicitly requested.

## C# Conventions
- Keep classes small and single-purpose.
- Prefer explicit access modifiers.
- Use `SerializeField` for private fields that must be editable in Inspector.
- Avoid expensive per-frame work in `Update()`; prefer events/coroutines/timers.
- Guard null references and log actionable errors.

## Unity-Specific Practices
- Runtime code: `Assets/Scripts/Runtime/`.
- Editor-only code: `Assets/Scripts/Editor/` (inside an `Editor` folder).
- Tests:
  - EditMode tests in `Assets/Tests/EditMode/`.
  - PlayMode tests in `Assets/Tests/PlayMode/`.
- Keep script execution order default unless task explicitly requires changes.

## Dependency and Package Changes
- If adding packages, modify `Packages/manifest.json` intentionally and minimally.
- Do not upgrade Unity version or large dependency sets unless requested.

## Validation Before Completion
- If possible, run relevant tests.
- At minimum, ensure changed scripts compile (no obvious API misuse).
- Summarize:
  - files changed,
  - behavior impact,
  - any manual Unity Editor steps required.

## Git Hygiene
- Keep commits scoped to the task.
- Avoid touching unrelated files.
- Do not revert user changes you did not make.

## When Unsure
- Choose the smallest safe change.
- Leave clear TODO notes only when blocked by missing product decisions.
