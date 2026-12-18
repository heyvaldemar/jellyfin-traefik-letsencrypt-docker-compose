# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

_(no unreleased changes yet)_

## [1.2.25] - 2026-12-18

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:941d9c397e4e…` to `sha256:1701c98c915d…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.2.24] - 2026-12-17

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:dfa0119fead6…` to `sha256:941d9c397e4e…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`python:3.13-alpine` was rebuilt upstream**; the pin moved from `sha256:758d04216452…` to `sha256:8451adc2cf05…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.2.23] - 2026-12-11

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:e7db1d52872c…` to `sha256:dfa0119fead6…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.2.22] - 2026-12-09

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:00c9734983e7…` to `sha256:e7db1d52872c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`python:3.13-alpine` was rebuilt upstream**; the pin moved from `sha256:1e1f6334529d…` to `sha256:758d04216452…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.2.21] - 2026-12-06

### Changed

- **Traefik 3.7 moved to 3.8.** Traefik 3.7 left support on 2026-11-23; 3.8.0 is the supported line. The pin moved from `3.7` to `3.8@sha256:00c9734983e7…` (the multi-arch index digest, checked against Docker Hub). Nothing in this template's Traefik configuration is on the 3.8 migration list: the changes are to the Kubernetes Gateway API and Ingress-NGINX providers, wildcard ACME hosts, BasicAuth passwords over 1024 bytes and path-sanitising edge cases. Deployment Verification runs the stack on it.

### Fixed

- **ShellCheck 0.12.0 no longer fails this template's CI.** The test scripts had `grep -q` at the end of a pipe under `pipefail`. `grep -q` quits at the first match, the producer can then die of SIGPIPE, and the pipeline's exit code becomes a race: a check could fail or pass by timing. They now read the whole stream (`grep PATTERN >/dev/null`), which keeps the same meaning without the race (ShellCheck SC2337). The lint job runs ShellCheck 0.12.0 pinned by digest instead of `:stable`, so a new ShellCheck arrives as a refresh on a branch and not as a red main. `jellyfin-drop-orphans.sh` is one of the scripts changed: its orphan count is now read without the race.

## [1.2.20] - 2026-11-24

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:b7b1b31e6440…` to `sha256:649c6476d4c4…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.2.19] - 2026-11-14

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:c1ea95f3b3ea…` to `sha256:b7b1b31e6440…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.2.18] - 2026-11-12

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:f4bb143d1135…` to `sha256:c1ea95f3b3ea…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Fixed

- **An index pushed again over the same build is no longer reported as drift.** The daily pin check compared each pin with the digest the tag's index has now and failed on any difference, so a publisher re-pushing the index over the very same images (a platform added, an attestation rewritten) turned it red for an image nobody rebuilt, and no pin would ever move to turn it green. It now also compares the linux/amd64 build under both digests, the one CI runs and proves: the same build passes with a notice naming both digests, a new build fails as drift exactly as before, and a build that cannot be read still fails.

## [1.2.17] - 2026-11-06

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:68ae5fe5b64c…` to `sha256:f4bb143d1135…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`python:3.13-alpine` was rebuilt upstream**; the pin moved from `sha256:7984cf56cead…` to `sha256:1e1f6334529d…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`alpine:3.22` was rebuilt upstream**; the pin moved from `sha256:2e0b81d60597…` to `sha256:bfe7ceb9f09e…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.2.16] - 2026-11-04

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:e9338a01a433…` to `sha256:68ae5fe5b64c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.2.15] - 2026-10-31

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:1336e85aaed2…` to `sha256:e9338a01a433…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.2.14] - 2026-10-30

### Security

- **`python:3.13-alpine` was rebuilt upstream**; the pin moved from `sha256:8bcfa47b04b8…` to `sha256:7984cf56cead…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.2.13] - 2026-10-27

### Changed

- **`jellyfin/jellyfin:12.3` moved to `jellyfin/jellyfin:12.4`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:c8a121e4bb13…` to `sha256:1336e85aaed2…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`python:3.13-alpine` was rebuilt upstream**; the pin moved from `sha256:bf12ecc0bea3…` to `sha256:8bcfa47b04b8…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.2.12] - 2026-10-23

### Changed

- **`jellyfin/jellyfin:12.2` moved to `jellyfin/jellyfin:12.3`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Security

- **`alpine:3.22` was rebuilt upstream**; the pin moved from `sha256:d406446bc05b…` to `sha256:2e0b81d60597…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.2.11] - 2026-10-23

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:22a759fb803a…` to `sha256:c8a121e4bb13…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`python:3.13-alpine` was rebuilt upstream**; the pin moved from `sha256:c50ccfb66e5c…` to `sha256:bf12ecc0bea3…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.2.10] - 2026-10-22

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:6d3e069ee484…` to `sha256:22a759fb803a…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`python:3.13-alpine` was rebuilt upstream**; the pin moved from `sha256:2d9aefe2fef0…` to `sha256:c50ccfb66e5c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`alpine:3.22` was rebuilt upstream**; the pin moved from `sha256:822614ea121e…` to `sha256:d406446bc05b…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.2.9] - 2026-10-22

### Security

- **`alpine:3.22` was rebuilt upstream**; the pin moved from `sha256:5291449c3df7…` to `sha256:822614ea121e…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.2.8] - 2026-10-21

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:0f6150202bc1…` to `sha256:6d3e069ee484…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.2.7] - 2026-10-16

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:575fa15b1350…` to `sha256:0f6150202bc1…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Fixed

- **`.env.example` names the versions the compose file pins**: `JELLYFIN_IMAGE_VERSION` from 12.0 to 12.2. The commented-out examples had fallen behind the pins, so uncommenting one would have downgraded the service. The fleet's conformance check reported it.

### Added

- **CI fails on an anonymous volume.** A `VOLUME` an image declares and no mount covers becomes an anonymous volume: never backed up, and replaced by an empty one on `down`/`up`. The deployment verification now inspects every container it starts and fails on one, unless `.github/anonymous-volumes` lists it with the reason. GLPI's data lived in exactly such a volume from 2026-08-31 to 2026-10-11.

## [1.2.6] - 2026-10-09

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:b588cb566045…` to `sha256:575fa15b1350…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.2.5] - 2026-10-07

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:24841fe2de73…` to `sha256:b588cb566045…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.2.4] - 2026-10-06

### Changed

- **`jellyfin/jellyfin:12.1` moved to `jellyfin/jellyfin:12.2`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Fixed

- **`update.sh` no longer stops without a word when a release adds a variable and no compose file requires one.** The search for `${VAR:?}` came back empty, and under `pipefail` that empty result ended the script with status 1 right after it listed the new variables.
- **`update.sh` stops on a `.env` it cannot read, before the checkout.** It used to fall through: every new required variable read as "not set", or, with none, the tree moved to the new tag and `docker compose up` failed on the permission. Now it names the file, its owner and mode, and changes nothing.

## [1.2.3] - 2026-10-04

### Security

- **`python:3.13-alpine` was rebuilt upstream**; the pin moved from `sha256:2dd78ad5cf13…` to `sha256:2d9aefe2fef0…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.2.2] - 2026-10-02

### Security

- **`python:3.13-alpine` was rebuilt upstream**; the pin moved from `sha256:79e7a9b9ff1c…` to `sha256:2dd78ad5cf13…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.2.1] - 2026-09-28

### Security

- **The HTTPS entry point's read timeout is no longer zero.** `JELLYFIN_STREAM_TIMEOUT` and
  the fleet-wide `TRAEFIK_READ_TIMEOUT` defaulted to `0s`, which tells
  Traefik to wait for a request body for ever. A request that carries a
  `Content-Length` and sends no body then holds its connection until the
  connections run out, the shape of CVE-2024-28869, which Traefik closed in
  2.11.2 by giving that timeout a default. The comment justified the zero
  with the length of the responses this stack serves; a long response is
  the write timeout's business, and that stays `0s`. The default is now
  `60s`. Streaming a film is a long response, not a long request, so Traefik's own 60 seconds is enough here.

## [1.2.0] - 2026-09-26

### Added

- **Traefik's timeouts also answer to the fleet-wide names.**
  `TRAEFIK_READ_TIMEOUT`, `TRAEFIK_WRITE_TIMEOUT` and `TRAEFIK_IDLE_TIMEOUT` now
  set the HTTPS entry point's timeouts here as in every other Traefik template
  in the fleet. When set they win; `JELLYFIN_STREAM_TIMEOUT`, `JELLYFIN_IDLE_TIMEOUT` keep working exactly as before,
  and a deployment that sets neither gets the same defaults.

## [1.1.8] - 2026-09-23

### Fixed

- **CI had never run the restore script.** The test restored with its own
  copy of the commands. The script read `DATA_PATH` and `DATA_BACKUPS_PATH`
  from the shell that ran it rather than from `.env` or the stack, so a path
  set in `.env` was not the one it listed or cleared, and it cleared with
  `rm -rf dir/*`, which leaves every dotfile of the newer state in place. It
  now takes every path and name from the running backups container, accepts
  the backup file name as an argument, starts the application again whatever
  happens, and CI runs it: a file written before a backup and deleted after it
  must be back once that backup is restored.

### Changed

- **The freshness check has its own workflow, Pin Freshness.** It ran inside Deployment Verification, whose badge is the one at the top of this README. Across the fleet, nine red runs in ten were a pin one version behind - which the fleet's triage moves within the day - and a reader cannot tell that from a stack that does not boot. The badge now says whether the stack boots. The job itself is unchanged.

## [1.1.7] - 2026-09-21

### Security

- **`python:3.13-alpine` was rebuilt upstream**; the pin moved from `sha256:1a63a53928ce…` to `sha256:79e7a9b9ff1c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.1.6] - 2026-09-21

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:1c32e7c36820…` to `sha256:24841fe2de73…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.1.5] - 2026-09-19

### Security

- **`alpine:3.22` was rebuilt upstream**; the pin moved from `sha256:365499d9dccb…` to `sha256:5291449c3df7…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.1.4] - 2026-09-18

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:f86a2cab1b5c…` to `sha256:1c32e7c36820…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`python:3.13-alpine` was rebuilt upstream**; the pin moved from `sha256:7415fbc3c9e4…` to `sha256:1a63a53928ce…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`alpine:3.22` was rebuilt upstream**; the pin moved from `sha256:14358309a308…` to `sha256:365499d9dccb…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.1.3] - 2026-09-15

### Changed

- **`jellyfin/jellyfin:12.0` moved to `jellyfin/jellyfin:12.1`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.1.2] - 2026-09-11

### Fixed

- **The orphans service had no resource ceiling.** Every other service in this
  file carries one, and a repair tool that can take the machine down with it is
  not a repair tool. Caught by fleet conformance, which is where a missing
  ceiling should be caught rather than on the night somebody runs the tool
  against a library with four hundred thousand rows.

## [1.1.1] - 2026-09-11

### Fixed

- **An unreadable library was a stack trace, and it should have been the
  loudest refusal in the tool.** `os.path.exists` answers False for a path it
  is not allowed to look at exactly as it does for one that is not there, so a
  media root the container cannot read makes every row in the library look like
  an orphan. That is the single input that turns this tool into the accident it
  exists to prevent. It is now checked before any path is examined, and it
  refuses with a line that says which directory and why.

- **The orphans container could not read a library that was not
  world-readable.** `cap_drop: ALL` takes `DAC_READ_SEARCH` with it, and root
  without that capability cannot enter a `0700` directory owned by somebody
  else. Jellyfin itself keeps the default capability set and reads it fine, so
  the two containers disagreed about what exists. The container now adds back
  `DAC_READ_SEARCH` and only that: the right to read any file and traverse any
  directory, with no right to write a byte anywhere. `DAC_OVERRIDE` would have
  worked too, and would have handed it write access to the media it must never
  touch.

  Found by CI on a real runner. It could not be found locally: Docker Desktop
  virtualises bind-mount ownership, so the permission never bites on a Mac.

## [1.1.0] - 2026-09-11

### Added

- **A tool for library rows whose file is gone.** `jellyfin-drop-orphans.sh`
  reports them, and on request removes them.

  A library scan removes missing items only in the folders it can enter. A
  folder it cannot enter is left alone entirely, and that is deliberate: an
  unreachable library root is indistinguishable from a detached disk, and
  Jellyfin would rather keep a library than erase one because a NAS was slow to
  mount. The cost is that a root which goes away for good strands everything
  below it. Reproduced against the pinned version and now asserted in CI: move
  a library root aside, scan, restart, scan again, and the rows underneath it
  are still there. Nothing will ever walk that path again.

  Restoring a config archive over a library that has moved on since produces
  exactly the same state, which is what puts this tool in this repository
  rather than somewhere else.

  It edits the database instead of calling the API on purpose.
  `DELETE /Items/{id}` removes the row *and the file*. For an orphan there is
  nothing to delete, right up until one row's path exists in a different
  Unicode normal form and the composed twin on disk belongs to a different,
  healthy row. The path comparison is byte for byte for the same reason: the
  tolerant check that clears false alarms in a disk report is the one that
  declares such a row healthy and leaves it.

  Above fifty missing files it prints the list and refuses, because fifty
  missing files is what a detached array looks like. `JELLYFIN_ORPHAN_LIMIT`
  raises the ceiling once a person has read the list. An empty media mount is
  refused outright rather than read as a deleted library.

  The work runs in a new `orphans` service in the `tools` profile, so `up`
  never starts it and `pull` never fetches it. It has the library database, the
  same read-only media mount Jellyfin has (from one YAML anchor, so the two
  cannot drift), and no Docker socket. Stopping the server stays on the host
  with the script, which confirms the container is down by reading its state
  rather than trusting the exit status of `docker stop`. SQLite will let a
  second process write a database Jellyfin has open and report nothing at all.

  Deletion turns on `PRAGMA foreign_keys`, so the twelve tables the schema
  cascades are cleared by the schema itself, including an item's children
  through `BaseItems.ParentId`. Four tables carry an `ItemId` with no foreign
  key and are deleted by name. Two more carry a column called `ItemId` that is
  not an item reference at all: `ActivityLogs`, which should keep saying what
  happened, and `DisplayPreferences`, whose `ItemId` is a per-user view setting
  defaulting to the all-zero GUID. Both are named in the source rather than
  left looking like an oversight. Any other table carrying an `ItemId` is
  reported as schema drift instead of being deleted from or quietly ignored.

  A copy of the database goes to the backups volume first, written with
  SQLite's own backup rather than `cp`: a live database has a write-ahead log
  beside it. The name does not match the retention loop's prune pattern.

- `tests/e2e-orphan-cleanup.sh`, eight scenarios against the live stack, run by
  CI. Fixture video comes from the ffmpeg inside the Jellyfin image under test,
  because the scanner skips a file that is not really video and CI should not
  need to supply a codec to test a database tool.

- `JELLYFIN_ORPHAN_LIMIT` in `.env.example`, and the new `python` pin in the
  Trivy matrix and the daily freshness check.

## [1.0.1] - 2026-09-10

### Fixed

- **The proxy was buffering every stream instead of passing it through.** The
  compose file attached a Traefik `buffering` middleware with all four limits
  set to `0`, in the belief that Traefik buffers by default and that zero
  turned it off. Both halves of that were wrong. Traefik streams bodies unless
  a Buffering middleware is attached; attaching one is what turns buffering on,
  and `0` on its limits means *no size ceiling*, not *disabled*.

  Measured against a response that takes four seconds to produce: without the
  middleware the first byte reaches the client in 0.03s, with it at 4.15s. For
  video that is the whole film assembled in the proxy before playback can
  start, memory in Traefik proportional to what is being watched, and every
  seek paying it again.

  The middleware is gone. What actually limits a long request is the entry
  point's `readTimeout`, 60 seconds by default, which this template already
  sets to zero; `idleTimeout` is raised from the 180-second default to ten
  minutes. Those were correct and are unchanged.

  Found by reading Traefik's own API back and seeing the middleware Traefik had
  built from the labels, then measuring it rather than trusting the label.

## [1.0.0] - 2026-09-10

First release. A production deployment of Jellyfin behind Traefik, built to the
fleet standard established in
[keycloak-traefik-letsencrypt-docker-compose](https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose).

### Added

- **Jellyfin 12.0 behind Traefik with Let's Encrypt TLS.** Three images pinned
  by `tag@sha256:<digest>` in the compose `x-images` block: the server,
  Traefik, and a plain alpine for the backups sidecar.
- **Streaming that is not cut off by the proxy.** Traefik gives an entry point
  60 seconds to read an entire request by default and closes an idle connection
  after 180; both are lifted here, the idle timeout to ten minutes.
- **Hardware transcoding as an opt-in override file.** A GPU belongs to the
  host: putting `/dev/dri` in the compose file means the stack refuses to start
  anywhere that device does not exist, including the CI runner that proves this
  template works. `hardware-transcoding.override.yml` carries it, says how to
  read each value off the host rather than guessing, and says that the device
  changes nothing until Jellyfin is told to use it.
- **A read-only media mount.** Jellyfin never needs to write to the library,
  and a media server with write access is one bad plugin away from a long
  restore.
- **A backup loop that reads its own archive back before naming it a backup.**
  Each cycle writes `.partial`, verifies it with `tar -tzf`, and only then
  renames. BusyBox tar returns exit code 1 both for "a file changed while I
  read it" and for "I could not write the output at all", so the exit code
  alone would rename an empty file into place and log it as OK.
- **A restore script that stops the server first**, because the library
  database is SQLite and is written while anything is playing.
- **Deployment Verification workflow.** shellcheck and actionlint, Trivy scans
  of all three images, a daily freshness check, and a deploy job requiring the
  server to report its version through Traefik, an archive to be produced and
  to carry the config directory, seven backup and restore scenarios to pass,
  and the server to come back on the config directory the restore replaced.
- **`update.sh`**, container hardening on every service, resource limits and
  reservations on all three, and a sixty-second `stop_grace_period` on the
  server.

### Notes

- **The media is not in the archive, on purpose.** A library is not something a
  tar inside a Docker volume can hold, and shipping something that looks like a
  backup of it would be worse than saying so. What the archive holds is the
  expensive part: users, the library database with watch state, metadata,
  artwork, plugins and API keys.

[Unreleased]: https://github.com/heyvaldemar/jellyfin-traefik-letsencrypt-docker-compose/compare/v1.2.25...HEAD
[1.2.25]: https://github.com/heyvaldemar/jellyfin-traefik-letsencrypt-docker-compose/compare/v1.2.24...v1.2.25
[1.2.24]: https://github.com/heyvaldemar/jellyfin-traefik-letsencrypt-docker-compose/compare/v1.2.23...v1.2.24
[1.2.23]: https://github.com/heyvaldemar/jellyfin-traefik-letsencrypt-docker-compose/compare/v1.2.22...v1.2.23
[1.2.22]: https://github.com/heyvaldemar/jellyfin-traefik-letsencrypt-docker-compose/compare/v1.2.21...v1.2.22
[1.2.21]: https://github.com/heyvaldemar/jellyfin-traefik-letsencrypt-docker-compose/compare/v1.2.20...v1.2.21
[1.2.20]: https://github.com/heyvaldemar/jellyfin-traefik-letsencrypt-docker-compose/compare/v1.2.19...v1.2.20
[1.2.19]: https://github.com/heyvaldemar/jellyfin-traefik-letsencrypt-docker-compose/compare/v1.2.18...v1.2.19
[1.2.18]: https://github.com/heyvaldemar/jellyfin-traefik-letsencrypt-docker-compose/compare/v1.2.17...v1.2.18
[1.2.17]: https://github.com/heyvaldemar/jellyfin-traefik-letsencrypt-docker-compose/compare/v1.2.16...v1.2.17
[1.2.16]: https://github.com/heyvaldemar/jellyfin-traefik-letsencrypt-docker-compose/compare/v1.2.15...v1.2.16
[1.2.15]: https://github.com/heyvaldemar/jellyfin-traefik-letsencrypt-docker-compose/compare/v1.2.14...v1.2.15
[1.2.14]: https://github.com/heyvaldemar/jellyfin-traefik-letsencrypt-docker-compose/compare/v1.2.13...v1.2.14
[1.2.13]: https://github.com/heyvaldemar/jellyfin-traefik-letsencrypt-docker-compose/compare/v1.2.12...v1.2.13
[1.2.12]: https://github.com/heyvaldemar/jellyfin-traefik-letsencrypt-docker-compose/compare/v1.2.11...v1.2.12
[1.2.11]: https://github.com/heyvaldemar/jellyfin-traefik-letsencrypt-docker-compose/compare/v1.2.10...v1.2.11
[1.2.10]: https://github.com/heyvaldemar/jellyfin-traefik-letsencrypt-docker-compose/compare/v1.2.9...v1.2.10
[1.2.9]: https://github.com/heyvaldemar/jellyfin-traefik-letsencrypt-docker-compose/compare/v1.2.8...v1.2.9
[1.2.8]: https://github.com/heyvaldemar/jellyfin-traefik-letsencrypt-docker-compose/compare/v1.2.7...v1.2.8
[1.2.7]: https://github.com/heyvaldemar/jellyfin-traefik-letsencrypt-docker-compose/compare/v1.2.6...v1.2.7
[1.2.6]: https://github.com/heyvaldemar/jellyfin-traefik-letsencrypt-docker-compose/compare/v1.2.5...v1.2.6
[1.2.5]: https://github.com/heyvaldemar/jellyfin-traefik-letsencrypt-docker-compose/compare/v1.2.4...v1.2.5
[1.2.4]: https://github.com/heyvaldemar/jellyfin-traefik-letsencrypt-docker-compose/compare/v1.2.3...v1.2.4
[1.2.3]: https://github.com/heyvaldemar/jellyfin-traefik-letsencrypt-docker-compose/compare/v1.2.2...v1.2.3
[1.2.2]: https://github.com/heyvaldemar/jellyfin-traefik-letsencrypt-docker-compose/compare/v1.2.1...v1.2.2
[1.2.1]: https://github.com/heyvaldemar/jellyfin-traefik-letsencrypt-docker-compose/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/heyvaldemar/jellyfin-traefik-letsencrypt-docker-compose/compare/v1.1.8...v1.2.0
[1.1.7]: https://github.com/heyvaldemar/jellyfin-traefik-letsencrypt-docker-compose/compare/v1.1.6...v1.1.7
[1.1.6]: https://github.com/heyvaldemar/jellyfin-traefik-letsencrypt-docker-compose/compare/v1.1.5...v1.1.6
[1.1.5]: https://github.com/heyvaldemar/jellyfin-traefik-letsencrypt-docker-compose/compare/v1.1.4...v1.1.5
[1.1.4]: https://github.com/heyvaldemar/jellyfin-traefik-letsencrypt-docker-compose/compare/v1.1.3...v1.1.4
[1.1.3]: https://github.com/heyvaldemar/jellyfin-traefik-letsencrypt-docker-compose/compare/v1.1.2...v1.1.3
[1.1.2]: https://github.com/heyvaldemar/jellyfin-traefik-letsencrypt-docker-compose/releases/tag/v1.1.2
[1.1.1]: https://github.com/heyvaldemar/jellyfin-traefik-letsencrypt-docker-compose/releases/tag/v1.1.1
[1.1.0]: https://github.com/heyvaldemar/jellyfin-traefik-letsencrypt-docker-compose/releases/tag/v1.1.0
[1.0.1]: https://github.com/heyvaldemar/jellyfin-traefik-letsencrypt-docker-compose/releases/tag/v1.0.1
[1.0.0]: https://github.com/heyvaldemar/jellyfin-traefik-letsencrypt-docker-compose/releases/tag/v1.0.0
