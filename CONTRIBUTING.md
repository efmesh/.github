# Contributing to EF Mesh

Thanks for helping. EF Mesh is a volunteer, community-run Meshtastic mesh for Electric Forest, and every
part of it is open source: the website, the phone apps, the setup page, the flasher, the firmware build,
the MQTT broker config, the ingest and the server deploy kit. Fixes, ideas, docs, tests and reviews are
all welcome, and so are people who want to run the same model at another festival
([RUN-YOUR-OWN.md](RUN-YOUR-OWN.md)).

This file is the default for every repository in the `efmesh` organisation that has no CONTRIBUTING file
of its own. The two forks (`firmware`, `flasher`) keep upstream Meshtastic's files; their EF-specific notes
are in `efmesh/AGENTS.md` and `efmesh/BUILD.md` (firmware) or `README.md` (flasher).

## 1. Where to start

1. Read the repo map in the [organisation profile](profile/README.md): which repo does what.
2. For the whole picture (architecture, privacy rules, yearly rebuild), read `docs/HANDOVER.md` in
   [deploy](https://github.com/efmesh/deploy/blob/main/docs/HANDOVER.md).
3. Each repo has an `AGENTS.md` at its root (forks: `efmesh/AGENTS.md`) with its build and test commands,
   the rules that must not break and where to start reading. It is written for people and AI agents alike.
4. Small first changes: wording on the site, a test case, a doc that is out of date. Open an issue first
   for anything bigger, so nobody builds the same thing twice.

Check out the repos side by side in one folder (for example `code/efmesh-app`, `code/efmesh-setup`, ...):
several builds and tests read their siblings (`../efmesh-app/map/package`, `../efmesh-ingest/.venv`,
`../efmesh-setup`). The forks are on branch `ef27`, the site on `draft/ef27`.

## 2. Dev setup per stack

| Stack | Repos | Setup | Tests |
|---|---|---|---|
| Node (24 recommended; the flasher pins 24.x) | setup, flasher, pages, app (`spec/`), site (tool pages) | `npm install` in setup and flasher | setup: `npm test`; flasher: `npm run ef27:test`, then `npm run ef27:build && npm run ef27:e2e` (headless, Web Serial stubbed); app: `node spec/gen-vectors.mjs --check`, `node spec/busy.mjs --check`; pages: `node test/public-guard.mjs` |
| Python 3 | ingest, stack, sim, deploy, site | `python3 -m venv .venv && .venv/bin/pip install -r requirements.txt` in ingest (stack, sim and pages reuse that venv); site: a `.venv` with `mkdocs mkdocs-material mkdocs-minify-plugin` | ingest: `.venv/bin/python -m pytest -q`; stack: `../efmesh-ingest/.venv/bin/python -m pytest -q tests`; sim: `./sim.sh -m pytest -q simtests`; deploy: `sh test/validate.sh static`; site: `mkdocs build --strict`, then `make site && make verify` |
| Docker | broker, stack, app (`sim/`) | Docker or Colima; containers are memory-capped | broker: `sh test/acl_run.sh` (plus the nft, CGNAT and SNI tests in its README); stack: `make up seed verify`, `make chain` |
| Kotlin / Gradle | app-android | JDK 21, Android SDK (platform 36), the Gradle wrapper; `efmesh-app` checked out next to it | `./gradlew --no-daemon :core:test :app:testDebugUnitTest :app:assembleDebug` |
| Swift | app-ios | Command Line Tools for the kit; Xcode 16+ and XcodeGen for the app | `cd EFMeshKit && swift run EFMeshKitSelfTest`; app: `xcodegen generate` then `xcodebuild` (BUILD.md) |
| C++ / PlatformIO | firmware | PlatformIO, native macOS or Linux build | `efmesh/install-prefs.sh --test`, `efmesh/build-all.sh`, `python3 -I efmesh/verify-dist.py <dist>`, native unit tests in `efmesh/BUILD.md` |

Exact versions live in each repo's README or BUILD.md; those win over this table.

**No radio needed.** Everything above runs without transmitting. Radio tests use meshtasticd, the
simulated Meshtastic radio, over TCP on loopback (`efmesh-app` `sim/`, `efmesh-stack` `make chain`).
Never test by transmitting on a real mesh or by connecting to the live EF Mesh server.

## 3. Run the tests before you open a pull request

**CI is not the test runner.** Most repos run no paid CI, and green or missing checks on GitHub prove
nothing. Maintainers check out your branch and run the repo's tests locally before merging. Please do the
same first and paste the commands and their results into the pull request (the template asks for them).

If your change touches more than one repo (for example a setup rule and both apps), say so in each pull
request and link them. The order for EF rules is fixed: `setup` first, then `app` vectors
(`node spec/gen-vectors.mjs`), then both apps (`efmesh-app` `docs/HANDOVER.md`, section 4).

## 4. Pull requests

- **One topic per pull request.** A bug fix, a feature or a wording pass, not all three. Small pull
  requests get merged fast.
- **Security and privacy fixes go in their own pull request**, never mixed with feature work, and are
  **reported privately first** ([SECURITY.md](SECURITY.md)): open the repo's Security tab and choose
  *Report a vulnerability*. Don't open a public issue or pull request that explains the hole before a fix
  is ready.
- Keep the plain-words style of the apps and the site: "radio", "squad", "nearby"; short sentences; no
  jargon on screens people see at the festival.
- Both apps show the same screens and words. A user-visible change on one app needs the matching change on
  the other, or an issue saying it is still to do.
- UI changes need screenshots (Android: Paparazzi `:app:recordPaparazziDebug`; iOS: `scripts/screenshots.sh`;
  site: `make verify` writes them).
- Don't commit generated files by hand (`map/package/`, `map/stages.geojson`, `spec/vectors/`): change the
  source and rerun the generator.
- Never commit a secret. Placeholders only: `SET_AT_BUILD_TIME` (firmware), `EF-TEST-NOT-REAL` (setup and
  apps), `REPLACE_WITH_EF_MQTT_PASSWORD` (site). Release builds read real values from files outside the repo.
- No personal data in the repos: no home-folder paths, no private network addresses, no real names, phone
  numbers or e-mail addresses except placeholders (`example.com`, `.test`, `.invalid`).

## 5. Privacy rules every change must keep

These are promises on the site's privacy page. A change that breaks one is not merged, however useful.

| Rule | Where it is enforced (change it there, with a test) |
|---|---|
| **Squad channels and private messages (DMs, PKI) never reach the server.** Only MediumFast, forest-chat and Weather are shared | firmware `efmesh/userPrefs.ef27.jsonc` (squad slot uplink off); setup `src/profile.js` (uplink only on the three public channels); apps: Android `core/src/main/kotlin/com/efmesh/core/mqtt/PhoneUplink.kt` (`isEfPublic`), iOS `EFMeshKit/Sources/EFMeshKit/Uplink/PhoneUplink.swift` (`efPublic`); broker `config/acl` (`efgw` may write only those three topics, no PKI); ingest `efmesh_ingest/config.py` + `ingest.py` (channel allowlist, PKI dropped) |
| **Positions on public channels are at most 19 bits** (about 90 x 65 m at EF) | firmware `src/mesh/PositionPrecision.cpp`; setup `src/squad.js` `FOREST_CHAT_PRECISION` and `src/checker.js` `publicPrecisionMax` (anything finer is flagged red); Android `core/.../rules/Squad.kt`; ingest `efmesh_ingest/position.py` (re-coarsens, capped at 19) and `schema.sql` (`cell_bits BETWEEN 1 AND 19`) |
| **No exact positions and no message text are stored.** Text is counted per channel per hour, never kept | ingest `efmesh_ingest/schema.sql` (`text_counts`, no text column), `position.py`, `sanitize.py` (Sonoran gets the coarse, pseudonymous feed only); stack `scripts/sonoran_cleanup.py` (24 h in Sonoran) |
| **Organiser counts are never under 5** (k >= 5), and never say who | ingest `config.py` `k_min = 5`, `busy.py` (applied to the noisy count), `heat.py`, `schema.sql` `CHECK (n >= 5)`; pages `test/public-guard.mjs` keeps organiser pages and crowd data off the public site |
| **No permanent radio ids on the server**, raw data deleted 30 days after the festival | ingest `pseudo.py` (daily pseudonyms, in-memory keys), `storage.py` + `purge.py`; deploy `sbin/efmesh-guard`, `sbin/efmesh-wipe` |
| **Stage busy levels on the phone are worked out on the phone**, with no extra transmissions | app `spec/BUSY.md` + `spec/busy.mjs` (shared vectors both apps test against) |

The full list, each promise mapped to a check, is deploy `docs/PREFLIGHT.md`. If you find a gap between
what the site promises and what the code does, that is a privacy report: report it privately.

## 6. Licence and sign-off

- The code is **GPL-3.0-or-later**, *inbound = outbound*: your contribution is licensed under the same
  terms as the repo you send it to. The site's own content and code are MIT (`efmesh/site` `LICENSE`); the
  forks keep upstream Meshtastic's GPL-3.0. Third-party files (Meshtastic protobufs, map data, fonts) keep
  their own licences and stay byte-identical to their source.
- **No CLA.** Instead, sign off each commit (`git commit -s`), which adds
  `Signed-off-by: Your Name <you@example.com>`. It means you agree to the
  [Developer Certificate of Origin 1.1](https://developercertificate.org/): you wrote the change, or have
  the right to submit it under the repo's licence. A handle and a no-reply address are fine.

## 7. AI-assisted contributions

Welcome. Many of these repos were written with AI help, and `AGENTS.md` in each repo is there so an agent
can find its way. The same rules apply as for any pull request: **you** have run the tests, you
understand the change and can answer questions about it, and the privacy rules above still hold. Please
say in the pull request that a tool helped, and don't paste session links or tool transcripts into commits.

## 8. Conduct

Be kind; this is a festival community. [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) (Contributor Covenant 2.1)
applies to every repo, issue, pull request and discussion space of the project.
