# Run EF Mesh for your festival

A step-by-step playbook, from nothing to festival day and the deletion afterwards. It is written so a person,
or an AI agent pointed at these repos, can follow it in order. Each step names the files to change, the
command that proves it worked, and what is **not built yet**.

EF Mesh is a community project. It is not affiliated with or endorsed by Electric Forest, Insomniac,
Madison House Presents or the Meshtastic project. Use your own event's name, map and artwork only with its
organisers' permission, and call your copy something else.

> **Status (December 2026).** Everything here exists as code and passes its tests locally, against
> simulated radios. Not yet done anywhere: the server has not been bought or deployed, no release firmware
> has been built, the apps are in no store, and nothing has run on a real phone with a real radio. Items
> marked **[not built]** or **[placeholder]** below are gaps you will meet.

## 0. The pieces

```
 attendees' radios --LoRa--> gateways (phones via the app, Wi-Fi nodes, camp nodes)
                                  | TLS MQTT, write-only login, 3 public channels only
                                  v
   one VPS: nftables -> mosquitto (broker) -> ingest -> internal busy/heat files, organiser pages
                                                 \-> sanitized feed -> Sonoran map (private)
   website (GitHub Pages): guide + /setup + /flash + /talk
   phones: EF Mesh app (squad chat, offline map, stage busy estimate worked out on the phone)
```

| Repo | Fork it to change |
|---|---|
| [site](https://github.com/efmesh/site) (`draft/ef27`) | the guide, privacy page, hardware advice; `make site` assembles the tool pages into `dist/` |
| [setup](https://github.com/efmesh/setup) | **the festival rules** (region, preset, channels, keys, precision, MQTT preset): the single source of truth the apps port |
| [app](https://github.com/efmesh/app) | shared spec, rule vectors, the offline map package and its tools, stage busy rule, radio simulator |
| [app-android](https://github.com/efmesh/app-android), [app-ios](https://github.com/efmesh/app-ios) | the phone apps |
| [firmware](https://github.com/efmesh/firmware) (`ef27`) | the festival firmware build (fork of meshtastic/firmware) |
| [flasher](https://github.com/efmesh/flasher) (`ef27`) | the browser flasher for that build (fork of meshtastic/web-flasher) |
| [broker](https://github.com/efmesh/broker) | mosquitto ACL and TLS listeners, haproxy, nftables |
| [ingest](https://github.com/efmesh/ingest) | what the server keeps, coarsens, counts and deletes |
| [stack](https://github.com/efmesh/stack) | the whole server as one Compose model, run locally; `make chain` |
| [deploy](https://github.com/efmesh/deploy) | putting the stack on one Ubuntu VPS; runbook, preflight, wipe |
| [pages](https://github.com/efmesh/pages) | "Why can't I talk?" (public) and organiser pages (behind Access) |
| [sim](https://github.com/efmesh/sim) | airtime and crowd simulation behind the position and broker settings |

Sonoran (the mesh map) is its maintainers' project, run unmodified from
`github.com/ArizonaMeshtasticCommunity/sonoran`; only its configuration lives in `stack/config/sonoran/`.
The best single overview is deploy [`docs/HANDOVER.md`](https://github.com/efmesh/deploy/blob/main/docs/HANDOVER.md).

## 1. What you need

- **Radios.** Attendees bring their own; the setup page, flasher and site recommend a short list (17 boards
  in flasher `utils/ef27/allowlist.ts`, site `docs/docs/recommended-hardware.md`). For yourselves: two or
  more radios for the bench test, and a few Wi-Fi nodes (for example a Station G3) as camp gateways.
- **A VPS.** One Ubuntu 24.04 box. The EF plan is an OVHcloud US VPS-3 (6 vCores, 12 GB) all year, about
  $148 a year; Vultr is the documented alternative with smaller off-season sizes (deploy `docs/COST.md`,
  `docs/PROVIDERS.md`). Provider backups must be off (they would copy raw data).
- **A domain** with DNS you control. EF uses Cloudflare for DNS, a Tunnel and Access (deploy `docs/DNS.md`):
  `mqtt.` and `camp-mqtt.` (DNS only, never proxied), `s.` for Sonoran and `org.` for organiser pages, both
  behind Access. The public site can stay on GitHub Pages.
- **A machine to build on**: Node 24, Python 3, Docker (or Colima), PlatformIO for the firmware, JDK 21 + the
  Android SDK, and a Mac with Xcode 16+ for the iPhone app. A password manager for the few secrets.

## 2. Fork and check out

Fork every repo above, then check them out side by side in one folder (builds read their siblings):
`code/efmesh-site`, `code/efmesh-setup`, `code/efmesh-app`, ... The forks on `ef27` (rename the branch for
your event if you like), the site on `draft/ef27`. Run each repo's tests once before changing anything
(each `AGENTS.md` lists them), so you know what green looks like.

## 3. Change what makes it your festival

Work through this list in order. **There is no single festival config file yet [not built]**: the festival
identity is spread over the files below, and the order matters because the apps port setup's rules. The
plan for one file, with every value and where it lives today, is deploy
[`docs/FESTIVAL-CONFIG.md`](https://github.com/efmesh/deploy/blob/main/docs/FESTIVAL-CONFIG.md) (a good first
contribution).

| What | Change it in | Then |
|---|---|---|
| LoRa region, modem preset, hop limit | setup `src/checker.js` (`EF.region`, `EF.preset`), `src/profile.js`; firmware `efmesh/userPrefs.ef27.jsonc` (`USERPREFS_CONFIG_LORA_REGION`, `..._MODEM_PRESET`, `..._HOP_LIMIT`) | `npm test` in setup |
| Public channel names and keys (EF: default MediumFast, `forest-chat`, `Weather`), the sample squad slot | setup `src/squad.js` (`FOREST_CHAT_KEY_B64`, name lists), `src/checker.js` (`publicNames`), `src/profile.js`; firmware `userPrefs.ef27.jsonc` (`USERPREFS_CHANNEL_*`); ingest `efmesh_ingest/config.py` (the channel-key allowlist); broker `config/acl` (the three topic names); apps: Android `core/.../rules/Squad.kt` + `mqtt/PhoneUplink.kt` (`EF_PUBLIC`), iOS `EFMeshKit/.../EF/Squad.swift` + `Uplink/PhoneUplink.swift` (`efPublic`); the user-facing words in both apps (`PlainWords.kt`, `AppWords.swift`) | regenerate vectors in app: `node spec/gen-vectors.mjs`; copy `spec/vectors/*.json` to iOS `EFMeshKit/Vectors/`; run both apps' tests |
| MQTT host and topic root (EF: `mqtt.efmesh.com`, `msh/EF`, camps `msh/EFT`, Sonoran `msh/EFS`) | setup `src/profile.js` (`EF_MQTT_ROOT`), `src/mqtt.js`; firmware `userPrefs.ef27.jsonc` (`USERPREFS_MQTT_*`); ingest `config.py` (`mqtt_root`, `trusted_root`); broker `config/acl`; Android `core/.../rules/EfMqtt.kt`; iOS `EFMeshKit/.../EF/Profile.swift`; deploy `config/stack.env.example` (`CAMP_SNI`) | broker `sh test/acl_run.sh`; ingest `pytest` |
| Map package and stage outlines | app `map/` ([map/README.md](https://github.com/efmesh/app/blob/main/map/README.md), "Updating for 2027"): `map/years/<year>/` traces and control points, `map/tools/georef.py`, `build_all.sh`, `preview.mjs`; it writes `map/package/` (both apps bundle it unchanged) and `map/stages.geojson` (ingest `--stages`, deploy `STAGES_GEOJSON`) | `sh map/tools/build_all.sh`; never edit generated files |
| How busy a stage is (thresholds per stage) | app `map/years/<year>/busy-hints.json` -> `map/tools/make_busy.py` -> `map/package/years/<year>/busy.json`; rule in `spec/BUSY.md` | `node spec/busy.mjs --check`. **[placeholder]** EF's 2027 thresholds are guesses and the 2027 stages are borrowed from 2026 until the venue map is out |
| Festival dates and the wipe | deploy `config/festival.env.example` -> `/etc/efmesh/festival.env` `FESTIVAL_END` (last day, UTC); ingest `--festival-end`; raw data is wiped at last day + 30 days; deploy `docs/RUNBOOK.md` header and sections 10-11; setup `src/checker.js` `buildVersion` (the firmware freeze) | `sh test/validate.sh static` in deploy |
| Broker logins | none in git: `efmesh-secrets-init` and `efmesh-logins` on the server make them (deploy `docs/SECRETS.md`). The shared gateway login is write-only, public by design, at most 31 bytes, and injected at build time only (deploy `docs/HANDOVER.md` section 3) | `efmesh-guard` refuses test logins in production |
| App identity | app ids are the placeholder `com.efmesh.app` **[placeholder]**; names, icon (`app/brand/`), store text (`app/docs/STORE-LISTING.md`) | both apps' tests and screenshots |
| The site's words | site `docs/index.md`, `docs/docs/2027/*.md` (start here, app, squad, settings, privacy), `mkdocs.yml`, `CNAME`; setup `web/` (the Start here page); pages `site/public/talk.html` | site `make site && make verify` |

Keep the privacy rules (CONTRIBUTING.md section 5) whatever you change: squad channels and DMs never leave
the mesh, public positions at most 19 bits, no exact positions or message text stored, organiser counts
k >= 5, raw data deleted after the festival. Change the privacy page to match your copy, and run deploy
`docs/PREFLIGHT.md` against it.

## 4. Test it all without radios

- Per repo: the commands in each `AGENTS.md`.
- Two simulated radios (meshtasticd, no RF): app `sim/up.sh && python3 -I sim/smoke.py && sim/down.sh`;
  the apps' integration tests against them (`-Pefmesh.sim=true`, `--sim 127.0.0.1:4403,127.0.0.1:4404`).
- Your firmware build in the simulator, privacy checked: app `sim/ef/` (`sim/ef/RESULTS.md`), and each app's
  radio code against it: `sim/ef/apps/run.sh ios|android <out-dir>`.
- The local server: stack `make up seed verify` (synthetic festival traffic, PASS/FAIL checks), then
  **`make chain`**: seven simulated nodes on your firmware, set up by setup's own code, a squad, a camp
  gateway, phone uplinks, broker, ingest and Sonoran, about 5 minutes, exit 0 only if every check passes
  (stack `chain/README.md`; a sample run is in `docs/chain-2026-12-30.txt`).
- Crowd and airtime: sim `./sim.sh -m pytest -q simtests`, then `run_sim.py` and `REPORT.md` for your crowd
  size. Its stage layout is fake; change `efsim/geo.py` to your venue's rough shape.

## 5. Build the releases

1. **Firmware** (firmware `efmesh/BUILD.md`): merge the Meshtastic release you want, `efmesh/install-prefs.sh
   --test`, `efmesh/build-all.sh`, `python3 -I efmesh/verify-dist.py <dist>`, native unit tests. Release:
   `install-prefs.sh --release <password file>`, rebuild, `verify-dist.py --release`; publish the exact
   source commit with a tag next to the binaries (GPL corresponding source). **[not built]** for 2027.
2. **Flasher**: `EF_DIST=<dist> npm run ef27:fixtures`, `npm run ef27:test`, `ef27:build`, `ef27:e2e`.
   Until then its `ef27-local/` holds **placeholder files, not firmware**.
3. **Site**: `FIRMWARE_DIR=<dist> SETUP_MQTT_PWFILE=<file> make site`, then `VERIFY_RELEASE=1 make verify`.
   The site's GitHub workflow still publishes only the MkDocs part, not `dist/` **[not built]**; host `dist/`
   on a host that sends its `_headers`, or move the workflow (site `README.md`, "Hosting and headers").
4. **Apps**: release builds take the gateway login from outside the repo (iOS `EFM_MQTT_PASSWORD`, Android
   `-Pefmesh.mqttPassword`). Store accounts, signing, TestFlight and Google Play listings
   **[not built]**: app `docs/STORE-READINESS.md` lists the decisions and the checklist. Until then people
   use the stock Meshtastic apps with the setup page (which works today: setup "I already use the Meshtastic
   app" door).

## 6. Deploy the server

Follow deploy [`docs/RUNBOOK.md`](https://github.com/efmesh/deploy/blob/main/docs/RUNBOOK.md) section 1
(create the box, `sbin/efmesh-provision-ssh` if the provider takes no user-data, DNS, certificates,
secrets, start) and section 2 (smoke test), after [`docs/PREFLIGHT.md`](https://github.com/efmesh/deploy/blob/main/docs/PREFLIGHT.md)
maps every privacy promise to a check. Camps get their own logins (section 3). Organiser pages: deploy
`docs/ORGANISER.md` (behind Access, never on the public site). Sonoran: stack `scripts/fetch-sonoran.sh`
pins the release, `config/sonoran/` holds the only changes.

## 7. Bench test with real radios

Before the firmware freeze, on two or more real radios and phones in one room, low power, on your own test
channel: first-run setup from the app and from the setup page, squad join by QR, messages with the screen off,
reconnects, the phone uplink to your real broker over mobile data, a camp gateway on Wi-Fi, battery over an
hour. Lists of what only real hardware can show: app `docs/HANDOVER.md` ("What needs a real phone and
radio") and firmware `efmesh/BUILD.md` ("Bench before May", release checklist). EF's own session is still
to do **[not built]**.

## 8. Festival days

Work from deploy [`docs/FESTIVAL-DAY.md`](https://github.com/efmesh/deploy/blob/main/docs/FESTIVAL-DAY.md):
the week before (freeze, certificate, date, pre-flight), arrival, gateways up, daily checks, monitoring, what
to do when something happens, and the end-of-festival wipe. Each line points at the `docs/RUNBOOK.md` section
with the detail. Stage busy levels are worked out on each phone from what its radio hears (app
`spec/BUSY.md`); nothing extra is transmitted. The DM "busy" bot in setup `bot/` is **on hold** **[not built]**:
answering on the mesh needs an on-site node with an internet link, and is not part of the 2027 plan.

## 9. After the festival: delete

Ingest stops keeping anything at the last day + 30 days and wipes its tables; `efmesh-wipe.timer` removes the
data volumes within the hour (deploy `docs/RUNBOOK.md` section 10: check `WIPED`, take **no** snapshot, revoke
camp logins). Publish only totals already approved. A year-round box stays up empty until the next
`FESTIVAL_END` is set (section 11).

## 10. Share back

Fixes that help every festival (bugs, privacy checks, docs) are welcome upstream as pull requests
([CONTRIBUTING.md](CONTRIBUTING.md)). Questions: open an issue with the "Run EF Mesh at another festival"
template.
