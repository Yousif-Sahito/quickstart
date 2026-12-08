---
title: "MYCMD — Personal Command Center"
description: "Offline-first command center with a Python CLI, PySide6 desktop app, and restricted public React portfolio."
summary: "Manage personal records locally, synchronize through an API, and use distinct desktop and public web interfaces."
ShowBreadCrumbs: true
ShowToc: true
ShowReadingTime: false
sourceUrl: "https://github.com/Yousif-Sahito/MYCMD"
techStack: "Python · Typer · PySide6 · React · FastAPI · SQLite · MySQL"
---

## Overview

MYCMD is an offline-first personal command center with a native command-line interface, a desktop application, and a public React portfolio. The README documents phases 0–10 and exact-SHA CI verification for Phase 10.

## Main capabilities

- Create, search, edit, archive, and manage projects, skills, education, certificates, and milestones.
- Store local data in SQLite with schema migrations, a transactional outbox, and conflict records.
- Synchronize owner-scoped changes with a FastAPI service and MySQL using idempotent operations and cursors.
- Use a PySide6 desktop interface for records, settings, synchronization, and local terminal sessions.
- Create, verify, and restore encrypted SQLite backups.

## Separate execution boundaries

The desktop terminal opens a local operating-system shell. The public portfolio terminal is deliberately different: it only accepts an allowlisted set of portfolio commands and does not provide shell, SQL, or filesystem access.

## Verification notes

The README identifies Python 3.13 as the target and reports Windows and Ubuntu CI coverage. It does not claim macOS support, direct Kali verification, or a verified public production deployment.
