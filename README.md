<p align="center">
  <img src="docs/assets/bulwark-256.png" width="140" alt="Bulwark OS logo">
</p>

<h1 align="center">Bulwark OS</h1>
<p align="center"><b>Fortified AI infrastructure.</b><br>
A hardened, Debian-based server distribution for self-hosted AI, from a single mini PC to a GPU fleet.</p>

<p align="center"><a href="https://paulmmoore3416.github.io/bulwark-os/">Website</a></p>

---

> **Status: v0.1 "Rampart", private alpha.** This repository is an overview of the project.
> The source code is not public.

## Why Bulwark
Self-hosted AI puts your most sensitive data next to code you didn't write: model weights,
runtimes and agents. Bulwark treats every one of them as untrusted.

- **Models are admitted, not downloaded.** Only safe model formats are accepted, never executable
  pickle. Every model is pinned and re-verified before it is served.
- **Runtimes are sealed.** Inference runs with no privileges and no network egress. A poisoned model
  can't phone home.
- **The network is closed by default.** Nothing listens until you open it, and administration goes
  through an encrypted tunnel.
- **Everything is audited.** Changes to models, policy and identity are recorded.

## Highlights
| | |
|---|---|
| **Bulwark Console** | A keyboard-driven desktop on the node's own screen, with live security and AI status |
| **Bulwark Command** | A home-screen dashboard: live metrics, network, messages, a real terminal, and a chat box linked to the local model and memory |
| **Security Center** | Defenses that update themselves daily: threat-intel blocklists, intrusion detection, malware and rootkit scanning, file integrity and vulnerability tracking |
| **AI platform** | Multi-GPU model roles, one gateway for every app with a prompt firewall, and verified model downloads sized to your hardware |
| **Bring your own agent** | Connect Hermes Agent, Claude Code, opencode, Codex or Gemini, all bound by the same security rules |
| **Personal assistant** | A private, growing memory that keeps work and personal life apart, plus email, invites and admin tasks that each need two approvals |
| **Bulwark Companion** | An Android admin and developer app with a built-in encrypted tunnel, live monitoring, terminal, files, git, and approvals signed by a hardware key behind your fingerprint |
| **Voice** | Talk to your agent through an ElevenLabs voice connection |
| **Snapshots** | System configuration is versioned and snapshotted before every approved change |
| **Installer** | An offline graphical installer with optional full-disk encryption |
| **Look** | Linux Mint typography, an animated boot, and a gallery of original wallpapers |

## Screenshots
<p>
  <img src="docs/assets/screens/home.png" width="49%" alt="Bulwark Command home dashboard">
  <img src="docs/assets/screens/sec.png" width="49%" alt="Security Center">
</p>
<p>
  <img src="docs/assets/companion/home.jpg" width="16%" alt="Companion home">
  <img src="docs/assets/companion/approve.jpg" width="16%" alt="Companion approvals">
  <img src="docs/assets/companion/terminal.jpg" width="16%" alt="Companion terminal">
  <img src="docs/assets/companion/git.jpg" width="16%" alt="Companion git">
  <img src="docs/assets/companion/security.jpg" width="16%" alt="Companion security center">
  <img src="docs/assets/companion/settings.jpg" width="16%" alt="Companion settings">
</p>

## Scales
**Nano** (CPU, 8–16 GB RAM) · **Edge** (one consumer GPU) · **Pro** (2–4 GPUs) · **Enterprise** (multi-node GPU fleet)

## Legal
All rights reserved. Bulwark OS is an independent project, not affiliated with Omarchy, Hyprland,
Linux Mint, Canonical or Debian.
