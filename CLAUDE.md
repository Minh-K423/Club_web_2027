# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Current state

This repository holds planning documents only: no application code, package manifest, build, lint or tests yet. When the app is scaffolded, replace this section with the real commands, including how to run a single test.

The project is a from-scratch redesign of the website for CLB Học thuật Khoa Toán - Tin học, a student academic club.

## Source documents

- `CLB_HT.md` (Vietnamese): the club's own notes and requests. It is the authority on club facts and is never overridden by assumptions.
- `design.md`: the redesign brief.
  - §1: content, routes, redirects, data models and features to keep.
  - §2: the old design's tokens. A record only, not a starting point.
  - §3: 18 hard bans. Read them before any UI or copy work.
  - §4: the new design direction. It is to be filled in **before any CSS is written**; check for remaining `[TODO]`s and get the user's decisions rather than inventing them.

Text marked `[draft]` in `design.md` has not been confirmed by the club.

## Old code is not here

Paths in `design.md` such as `src/...`, `vite-plugins/` and `club-website/` refer to the previous site, on branch `redesign-fresh` (commit `5f3b3f2`). That branch was never pushed, so ask the user for those files instead of assuming they exist or recreating them silently. §1 "Code to copy" lists what to carry over and what to rewrite from zero.

## Planned architecture (from `design.md` §1)

- A Vite site whose papers are Markdown files. Build plugins validate front matter, render math (MathJax 4 to SVG) and code (Shiki), and emit per-route HTML and RSS.
- A paper's file name is its permanent slug at `/publications/:slug`. Keep the listed 301s from the old `/research` and `/competitions` paths.
- All user-facing content is bilingual. `L` in the data models means `{ vi, en }`; the default language is `vi`.

## Constraints that are easy to break

- Missing data hides its element or section. Never render placeholders, sample content or project-status notes in production.
- Show only the three board members, and no member achievements section: the club asked for both.
- Check every candidate font with stacked Vietnamese diacritics (test string and sizes in §3, ban 3).

## Unresolved questions

Ask the user before building anything that depends on these:

- `design.md` §4 says the site will host online competitions, but §1 only models contest listings.
- `CLB_HT.md` item 8 asks for a Facebook chat/feedback channel, which `design.md` does not plan for.
- Board roles are given in `design.md` §1 but also listed there as still needed, and they are absent from `CLB_HT.md`.
