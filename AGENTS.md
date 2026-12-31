# Working in this repository

The public downloads and install guide of the BioLab CLI for macOS. The CLI's
source is not here.

Read [README.md](README.md) next. This file is for any person or AI agent
taking over; the dated facts are from 31 December 2026, so check them against
`git log`.

## Run and check

There is nothing to build. The README's verification steps are the check: signature,
notarisation and checksums.

## Release

Packages are built, signed and notarised on the owner's Mac and attached to a
GitHub release tagged `v…`. After a release, update this README and the cask in
`homebrew-biolab`. Never replace a file in a published release. A release needs
the owner's yes.

## Where it stands (31 December 2026)

- 0.2.0 (`v0.2.0-preview.1`) is the current preview, for Apple silicon.

## Rules

Work on `biswa`, then fast-forward `main` to it. No pull requests, no force-push.
Fetch first. This repository is **public**: write nothing here that is not
already public.

- No secret, token or key in any file. No patient data, laboratory name or real
  sample code; test data is made up or public.
- Do not delete or move files without the owner's yes.
- Say what was run and what was not. Never write "validated" or "clinical".

## Changelogs and release notes

List major changes only: a new feature, a change in how something works, a fix
for something that was broken for users, and anything users must know
(security, privacy, breaking changes). One short, plain line each. Leave out
small fixes, wording, layout and styling tweaks, dependency bumps and internal
chores. A busy day still gets a handful of lines, not one per commit. This
covers changelog files, the portal changelog, GitHub release notes, store
"what's new" text and release-notes blog posts.
