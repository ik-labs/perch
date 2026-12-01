<div align="center">

# Perch: Coding Agent Monitor

**A native macOS menu bar app that watches every AI coding agent on your Mac — and lets you answer them from your iPhone or Apple Watch.**

Claude Code · Codex · Cursor · Devin · OpenCode · Amp · Antigravity · Droid · Muse Code

[**perch.run**](https://perch.run) · [**⬇ Download for macOS**](https://github.com/ik-labs/perch/releases/latest) · [Changelog](https://perch.run/changelog) · $29 one-time

</div>

---

Running several agents across terminals and projects? Perch shows which are working, which are waiting on you, and which are idle, with the one that's blocked at the top. When an agent stops for a permission or a question, you hear about it in the menu bar, as a Mac notification, and on your phone, and you can Allow, Deny or answer from any of them.

<!--
Screenshots: capture with the demo fleet (scripts/demo-fleet.sh in the app repo)
so no real project names, commands, costs or usage end up in a public image.
-->

## What it does

**Every session, without setup.** Every Claude Code, Codex, Cursor, Devin, OpenCode, Amp, Antigravity, Droid and Muse Code session on your Mac — running, waiting on you, idle, done — sorted so whatever is blocked floats to the top. Subagents nest under their parent, and task checklists show what each agent is working through.

**What each agent is doing.** The live command, the current task, the model, context, cost and git branch, per session.

**Answer agents without switching windows.** Permission prompts and questions come with **Allow / Deny** in the menu bar and in the Mac notification. Ignore them and your terminal prompts as usual.

**Your usage limits.** Your plan's 5-hour and weekly limits, with reset times, for the agents that have them.

**Jump to the exact pane.** Click a session and land in its terminal tab or split: Warp, iTerm2, Ghostty, Terminal.app, tmux, herdr and Rex.

## iPhone and Apple Watch companion

[Perch Companion](https://apps.apple.com/app/id6789181048) is free on the App Store (iOS 18 or later). Pair it once by scanning a QR code, then:

- **The whole fleet in your pocket**, with push alerts the moment an agent needs you.
- **Allow or Deny from your iPhone or Apple Watch**, with your Mac locked.
- **Works on your own Wi-Fi with nothing to set up**, and from anywhere through your own [Tailscale](https://tailscale.com) network.
- **Optional Perch Pro** (in the iPhone app) adds the whole conversation and replying straight back into the session.

## Guides

- [Get notified when Claude Code needs your input](https://perch.run/get-notified)
- [Approve Claude Code from your iPhone and Apple Watch](https://perch.run/approve-from-iphone)
- [Run several Claude Code agents at once, and know which one needs you](https://perch.run/run-multiple-claude-code-agents)
- [Claude Code waiting for approval while you're away?](https://perch.run/claude-code-waiting-for-approval)
- [Claude Code notifications not working? Mac fixes](https://perch.run/claude-code-notifications-not-working)

## Requirements

- macOS 13 (Ventura) or later, **Apple silicon**
- At least one of Claude Code, Codex, Cursor, Devin, OpenCode, Amp, Antigravity, Droid or Muse Code
- For the companion: iOS 18 or later

## Install

1. Download the latest **`Perch.dmg`** from [Releases](https://github.com/ik-labs/perch/releases/latest).
2. Open it, drag **Perch** to **Applications**.
3. Launch it. On first run it explains what it sets up.

Signed and notarized by Apple (Developer ID: Inkryptis Labs LLP), so it opens with no Gatekeeper warnings. Perch keeps itself up to date after that — updates are signed and verified before they install.

Perch is a paid app: **$29 one-time** for one Mac, or $29 per seat for teams. [Buy a licence at perch.run](https://perch.run/#pricing); you'll be asked for the key on first launch. There is no trial yet, and if Perch doesn't fit your workflow we'll refund it.

## Privacy

Your sessions stay on your Mac. Specifically:

| | |
|---|---|
| **Session data** (projects, commands, tasks, costs) | Stays local. Never sent anywhere, unless you turn on the iPhone companion. |
| **iPhone companion** (optional) | Your Mac talks **directly to your phone**, encrypted, device to device. On your own network that's it — no account, no server, no Tailscale. To reach your Mac over the internet you add [Tailscale](https://tailscale.com), which is still a direct link between *your* devices. Either way it never passes through us. |
| **Push alerts** (optional) | To reach your phone when the app is closed, Apple requires a server. The alert text (project name, what the agent is asking) passes through our relay to Apple's push service. Turn the toggle off and nothing is sent. |
| **Licence check** | Your licence key is verified with our payments provider. |
| **Update check** | Perch asks for a version file. Nothing about you is sent. |
| **Analytics / telemetry** | **None.** There is no tracking in Perch, of any kind. |

## Uninstall

⚙︎ → **Remove Perch integration** (restores your previous `settings.json`), then drag Perch to the Trash.

## Feedback

- 🐛 [Report a bug](https://github.com/ik-labs/perch/issues/new/choose) — or use ⚙︎ → **Report an Issue…** in the app, which fills in your version for you
- 💬 [Discussions](https://github.com/ik-labs/perch/discussions) for questions and ideas

---

<div align="center">
<sub>© 2026 Inkryptis Labs LLP · <em>Claude</em> and the Claude mark are trademarks of Anthropic, used to identify Claude Code sessions.</sub>
</div>
