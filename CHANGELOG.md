# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-12-15

### Added
- Full `discord.js` v14 ticket workflow with interactive category select menus, buttons, and creation/closing modals.
- Single-file `config.yml` configuration for categories, branding, roles, anti-spam thresholds, and localization.
- Bilingual greeting & automatic language detection (`en` / `ro`) with instant manual language switcher buttons.
- Temporary category role assignment (`tempRoleId` + `tempRoleDurationMinutes`) with persistent expiration cleanup across restarts.
- Anti-spam rate limiter and ticket creation cooldowns with automatic staff and founder exemptions.
- Standalone dark-mode HTML and Markdown transcript archiving sent to staff log channels and user DMs on ticket closure.
- Slash commands (`/ticket panel`, `/ticket add`, `/ticket remove`, `/ticket rename`, `/ticket claim`, `/ticket close`, `/ticket stats`).
