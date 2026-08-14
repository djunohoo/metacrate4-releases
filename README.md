# MetaCrate — Desktop Releases

Installer artifacts for the **MetaCrate 4.0** desktop client.

This repo holds **no source code**. It exists solely so the shipped client can
check for updates without shipping a credential: the source repo is private, and
an unauthenticated call to a private repo's releases API returns `404`, which is
exactly what silently broke auto-update for the first month of the app's life.

## Channels

| Channel  | What it gets                                        | Who's on it            |
|----------|-----------------------------------------------------|------------------------|
| `stable` | Normal releases only (GitHub's "latest release")     | Default for every install |
| `beta`   | Highest version of **any** release, prereleases too  | Opt-in, dev boxes      |

A **prerelease** here is a beta build. GitHub's `/releases/latest` endpoint
excludes prereleases by definition, so stable clients never see them — no
client-side filtering required.

`beta` is a strict **superset** of `stable`: a beta machine still receives normal
releases, so opting in can never strand a box behind a train that stopped moving.

Switch channels in the app: **Preferences → About → Update channel**.

## Downloads

Grab the `.exe` from the [latest release](../../releases/latest). The installer is
per-user (no admin prompt) and currently **unsigned**, so Windows SmartScreen will
warn on first run — choose *More info → Run anyway*.

## Releasing

Cut from the private source repo, never by hand here:

```powershell
npm run release        # stable
npm run release:beta   # prerelease / beta channel
```
