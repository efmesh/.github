# 🌲📡 EF Mesh

**Talk & find your squad without cell service.**

Sherwood Forest eats cell signal alive. So the community built its own network — out of tiny [Meshtastic](https://meshtastic.org/) radios that clip to your pack and pass messages crowd-to-crowd, phone-to-phone, hop-by-hop. No towers. No bars. No problem. From the far side of the Forest, your "where you at?" hops through the trees until it finds your people.

Last year: **120+ nodes, 15,000+ messages, 4 days off-grid.** Lost friends found. Stages located. Sunrises shared. This is the radical-community spirit of Electric Forest, running on LoRa.

Start here 👉 **[efmesh.com](https://efmesh.com)** — the full community guide: how to connect, what hardware to buy, recommended radio settings, camp relay nodes, and troubleshooting.

> Community-run and **not affiliated with or endorsed by** Electric Forest, Insomniac, or Madison House Presents.

---

## 🛠️ What's in here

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
