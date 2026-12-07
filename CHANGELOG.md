# Changelog

All notable changes to kk-sessions are documented in this file.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [0.3.0] - 2026-11-13

Final release from the original burst of work. Changes since 0.2:

- Fixed the turn hint never firing in Codex; hooks now require the project folder to be trusted, and document that hooks fail (not a trust issue) when the Codex project folder no longer exists.
- Keep the ⏳ pending marker in sync every turn, retry failed Codex routing, and propose new sections when the map does not cover a workspace.

## [0.2.0] - 2026-11-11

Packaging and Codex support:

- Packaged as a Claude Code / Codex plugin; added a standalone restore script.
- Codex background routing, install fixes, setup section alignment, README redesign.
- Setup, tidy and snapshot actions scope to recent sessions on large sidebars.
- Setup can reuse an existing map for a second agent.
- Added a Stop hook that backfills routing on the first turn (Claude Code).

## [0.1.0] - 2026-11-10

Initial release: session routing skills and adapters for Claude Code, Codex, Z Code, WorkBuddy; snapshot-based restore; kk-session-setup and kk-session-route skills.

## [Unreleased]

Maintenance by [langkeshuo-ai](https://github.com/langkeshuo-ai) on the `maintenance-update` branch:

- Added this CHANGELOG (Keep a Changelog 1.1.0).
- Added GitHub Actions CI (`.github/workflows/validate.yml`): Python byte-compile of all scripts, JSON validity of manifests and hook configs, plugin/marketplace version match.
- Merged the Claude SessionStart echo into session_start.py (--claude picks the Claude wording); one injection mechanism instead of two.
- Split codex_route.route() into route_checks / route_target / route_apply and hoisted ask_model's disable-flag lists into constants.
- CI runs a Python 3.8 + 3.11 matrix, covering the lowest version the Codex manifest claims.
- No functional changes to skills, hooks, scripts or installer in the first maintenance pass.
