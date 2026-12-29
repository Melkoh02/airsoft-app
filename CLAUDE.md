# Claude Code Instructions

## Project Overview
Airsoft App — React Native (0.83) + Expo SDK 55 + TypeScript strict mode. SQLite persistence via expo-sqlite. File-based routing via Expo Router. First feature: Domination game mode.

## Git Workflow

Branches, commits, PRs, CI, versioning and releases follow the universal workflow in `~/.claude/CLAUDE.md`. If you can't read that file, the essentials are: never commit directly to `main` or `develop`, branch from `develop`, open PRs into `develop`, use conventional commits with no co-author line, and never release or deploy without the user's explicit OK.

### Release Specifics

- **Version** lives in three places:
  - `package.json` → `"version"`
  - `app.config.ts` → `version`
  - `src/app/(tabs)/settings.tsx` → `APP_VERSION`
- **APK**: `npm run android:release` — runs prebuild WITHOUT `APP_VARIANT` (production config) then assembleRelease. Copy `android/app/build/outputs/apk/release/app-release.apk` to `airsoft-app-vX.Y.Z.apk` and attach it to the GitHub release.

### Signing

- `release.keystore` at repo root is committed so the signing key stays constant across rebuilds (prebuild --clean wipes `android/` but the keystore survives).
- `keystore.properties` at repo root is gitignored (passwords local-only).
- `plugins/withReleaseSigning.js` patches `android/app/build.gradle` on every prebuild to wire the signing config.

## Code Standards

### Architecture
- Atomic design: `atoms/` → `molecules/` → `organisms/` → `templates/`
- Screens live in `src/app/` (Expo Router file-based routing)
- Feature-scoped code: `src/features/<feature>/` (types, repositories, hooks, components)
- Database: `src/db/` (schema + migrations via `PRAGMA user_version`)
- State: React Context providers (Theme, DataRefresh, Settings). No Redux/Zustand.
- Data refresh: `useDataRefresh().invalidate("entity")` after mutations (generic string keys).

### Patterns
- All user-visible strings must use `useTranslation()` from react-i18next. Keys in `src/i18n/locales/en.json`. Update all locale files when adding keys (en + es).
- All modals must have `onRequestClose` (Android back button) and `SafeAreaView`.
- Forms inside modals use `ModalLayout` (includes KeyboardAvoidingView).
- Use `AppInput`, `AppText`, `AppButton`, `AppIcon` atoms — never raw RN components for UI.
- Colors always from `useTheme().colors` — never hardcoded.
- Timers / clocks in render: use `useNow(intervalMs)` from `@/hooks/useNow` to drive re-renders. Calling `Date.now()` inline in render is not reactive.

## Quality Checklist
Before any commit:
1. `npm run format` — Prettier
2. `npm run lint` — ESLint (must be clean)
3. `npx tsc --noEmit` — TypeScript must be clean
