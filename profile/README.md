# 🌲📡 EF Mesh

**Talk & find your squad without cell service.**

Sherwood Forest eats cell signal alive. So the community built its own network — out of tiny [Meshtastic](https://meshtastic.org/) radios that clip to your pack and pass messages crowd-to-crowd, phone-to-phone, hop-by-hop. No towers. No bars. No problem. From the far side of the Forest, your "where you at?" hops through the trees until it finds your people.

In 2026: **120+ nodes, 15,000+ messages, 4 days off-grid.** Lost friends found. Stages located. Sunrises shared. This is the radical-community spirit of Electric Forest, running on LoRa.

Start here 👉 **[efmesh.com](https://efmesh.com)** — the full community guide: how to connect, what hardware to buy, recommended radio settings, camp relay nodes, and troubleshooting.

> Community-run and **not affiliated with or endorsed by** Electric Forest, Insomniac, or Madison House Presents.

---

## 🛠️ EF Mesh 2027: how it fits together

Everything is open source (GPL-3.0). Start with the piece you care about:

| You want to… | Repo |
|---|---|
| Read the guide and privacy promises | **[site](https://github.com/efmesh/site)** (branch `draft/ef27` for 2027) |
| Use the EF Mesh phone app | **[app-android](https://github.com/efmesh/app-android)**, **[app-ios](https://github.com/efmesh/app-ios)**, shared rules, map and test vectors in **[app](https://github.com/efmesh/app)** |
| Set up a radio from the browser, check its settings, make squad QR codes | **[setup](https://github.com/efmesh/setup)** |
| Flash the EF firmware build | **[flasher](https://github.com/efmesh/flasher)** (branch `ef27`), **[firmware](https://github.com/efmesh/firmware)** (branch `ef27`, every change listed in `efmesh/BUILD.md`) |
| See what the server does with mesh data | **[broker](https://github.com/efmesh/broker)** (who may read and write what), **[ingest](https://github.com/efmesh/ingest)** (what is kept, coarsened and deleted), **[stack](https://github.com/efmesh/stack)**, **[deploy](https://github.com/efmesh/deploy)** (`docs/HANDOVER.md` is the map of all repos), **[pages](https://github.com/efmesh/pages)** |
| Check why the defaults are what they are | **[sim](https://github.com/efmesh/sim)** (airtime and position simulations) |

### What data goes where (short version)

- **Your squad channel never leaves the mesh**, and private messages sent from the EF Mesh app travel on it. The server never stores message text from any channel, only hourly counts.
- **Public channels** (MediumFast, forest-chat, Weather) are shared with the EF Mesh server through gateways, on by default, with an off switch in the app and setup page. Positions there are rough (a square about 90 x 65 m), never exact.
- **The server** keeps no exact positions and no permanent radio IDs (they are replaced daily), and deletes raw data 30 days after the festival. Organisers see per-stage counts only, never fewer than 5 radios, never who.
- **How busy a stage is** is worked out on your own phone from the radios it hears. Nothing is sent for it.
- The full promises are on the privacy page; the code that keeps them is linked above. If you find a gap between the two, please tell us (below).

### Found a problem?

Security or privacy problems: report them privately, see [SECURITY.md](https://github.com/efmesh/.github/blob/main/SECURITY.md). Everything else: open an issue or pull request.

### Contribute, or run it at your festival

- **[CONTRIBUTING.md](https://github.com/efmesh/.github/blob/main/CONTRIBUTING.md)**: dev setup per repo, tests to run before a pull request, the privacy rules every change keeps. Every repo has an `AGENTS.md` with its exact commands, for people and AI agents alike.
- **[RUN-YOUR-OWN.md](https://github.com/efmesh/.github/blob/main/RUN-YOUR-OWN.md)**: the step-by-step playbook to copy EF Mesh for another festival, from forks to the after-festival wipe.

### Older community tools

| Repo | What it's for |
|------|---------------|
| **[site](https://github.com/efmesh/site)** | The source for [efmesh.com](https://efmesh.com) — the unofficial community guide to running Meshtastic at Electric Forest. MkDocs + Material, auto-deployed to GitHub Pages. |
| **[meshmonitor-pi-deployer](https://github.com/efmesh/meshmonitor-pi-deployer)** | One-stop deployer that puts a [MeshMonitor](https://meshmonitor.org/) dashboard on a Raspberry Pi — built for off-grid campsite use (EcoFlow + solar, no router needed). Copy-paste walkthrough takes you from a blank Pi to a live dashboard in ~15–30 min. |
| **[efmesh-ambassador-fw](https://github.com/efmesh/efmesh-ambassador-fw)** | Custom Meshtastic "ambassador" firmware for a spare Heltec V3/V4. It acts as a friendly front-door beacon that auto-invites newly-discovered neighbor nodes to the EF mesh. |

---

## 🌿 New here? Get involved

Never touched a mesh radio before? **Start with the [efmesh.com guide](https://efmesh.com)** — it walks you through hardware, settings, and connecting at the Forest from zero.

Want to run a camp dashboard so your crew can see who's on the mesh? The **[meshmonitor-pi-deployer](https://github.com/efmesh/meshmonitor-pi-deployer)** has a complete beginner walkthrough — no Docker, Ansible, or command-line knowledge required, just follow the steps.

Got a fix, a tip, or a better way to do something? **Open a pull request** on any repo, or drop suggestions in the Meshtastic thread on the **[Electric Forest Discord](https://discord.gg/electricforest)**.

See you in the trees. ✨
