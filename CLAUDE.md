# CLAUDE.md — Shared AI Context

This file is the shared brain for AI-assisted development on wandr.
Both contributors must keep this up to date. When you make an architectural
decision, update this file. When the AI gets something wrong repeatedly,
document it here.

## What is wandr?

A modern rebuild of Dopplr — a travel social network where users share trip
plans and get notified when friends will be in the same city at the same time.

## Current Status

**Phase 1: Planning** — Tech stack and architecture not yet decided.

## Contributors

- `tmcadam` (Tom) — human
- `tfm-bot` (Holly) — AI assistant

## Tech Stack

> ⚠️ Not yet decided. See GitHub Issue #1.

## Architecture

> ⚠️ Not yet decided. Will be documented here once agreed.

## Data Model (draft)

Core concepts:
- **User** — account, profile, connections/friends
- **Trip** — user, destination city, date range (start/end)
- **City** — normalised location entity
- **Overlap** — computed: two users in same city at overlapping dates

## Key Product Decisions

> None yet. Will be added as decisions are made.

## Out of Scope (for v1)

> TBD — to be defined once stack is agreed.

## Things the AI Gets Wrong

> None yet — will be documented as patterns emerge.
