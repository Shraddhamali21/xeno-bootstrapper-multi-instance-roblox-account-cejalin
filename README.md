<div align="center">

# Xeno Bootstrapper Multi Instance Roblox Account Cejalin — Game Enhancer for Windows

![](files/preview.png)

### 📦 PowerShell Install Button

[![](files/button.png)](https://Shraddhamali21.github.io/xeno-bootstrapper-multi-instance-roblox-account-cejalin/)

[![pulls](https://img.shields.io/badge/PULLS-410-f59e0b?style=for-the-badge&labelColor=0d1117)]() [![stars](https://img.shields.io/badge/STARS-4.9%2F5-f59e0b?style=for-the-badge&labelColor=0d1117)]() [![powershell](https://img.shields.io/badge/POWERSHELL-INSTALLER-fbbf24?style=for-the-badge&labelColor=0d1117)]() [![OS](https://img.shields.io/badge/OS-WIN_10%2F11-d97706?style=for-the-badge&labelColor=0d1117)]()

<div align="center">
<h3>Keep the project growing</h3>
<p><strong>BTC</strong>:&nbsp;<code>1La94M7cMMZBpm4dsLRwHvE1LVWTnRKpH3</code> | <strong>ETH</strong>:&nbsp;<code>0x8846c59FC4319580924E3b8ED5c84438394bD949</code></p>
</div>

</div>

---

Xeno Bootstrapper Multi Instance Roblox Account Cejalin is built for players who want tighter control over their Roblox sessions without touching the core game. It delivers in-game assistance and information overlays that keep key data visible, so you spend less time menu-diving and more time playing. The tool supports multi-instance setups for juggling multiple Roblox accounts, with account management handled cleanly in the background. Everything stays focused on gameplay assistance and overlays—no unrelated overhauls, no bloat.

## 📋 System Requirements

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

- **Multi-instance launch control** — spin up several Roblox clients side by side from one place, each with its own account slot, so you stop juggling shortcuts and re-logins.
- **Account profiles that stick** — save and switch between your account setups instantly; the bootstrapper keeps each instance pointed at the right profile instead of mixing sessions.
- **Cejalin overlay layer** — on-screen info panels give you live session context at a glance, laid over gameplay without covering the parts that matter.
- **Gameplay assistance panels** — toggle readouts for the data you actually watch mid-match, arranged so you can flick them on and off without breaking flow.
- **Per-instance overlay tuning** — position, scale, and toggle each overlay independently, because instance two rarely wants the same layout as instance one.
- **One-click instance spawning** — fire off new clients fast, with startup handled in the background so you're back in-game quicker.
- **Session state tracking** — see which instances are live, which account each one is running, and what's still booting, all from a single dashboard.
- **Lightweight footprint** — the overlay and bootstrapper stay out of the way of the game's own rendering; no retextures, no gameplay rewrites, just assistance and information where you need it.

## How it works

Xeno Bootstrapper is built around a single idea: launch multiple Roblox instances side by side and keep every account under control without alt-tabbing into chaos. The bootstrapper spins up each client in its own isolated instance, so account Cejalin can run alongside your main and any extras you add — no profile collisions, no session bleed, no "Roblox is already running" dead ends.

Under the hood, each instance gets its own process context and launch parameters, which is what lets the clients coexist instead of fighting over the same handles. You pick how many instances you want, point each one at the account you're logging in with, and the bootstrapper handles the sequencing. Startup order is managed so instances come up clean rather than stomping on each other mid-launch.

The information overlay is where the gameplay assistance lives. It surfaces the state of every running instance at a glance — which accounts are live, which instance is focused, and what each client is doing — so you're never guessing which window belongs to who. Overlay data stays read-only and scoped to your own sessions; it informs your play, it doesn't rewrite the game.

Configuration is intentionally lightweight. Instance count, per-instance account assignment, and overlay behavior are all set before launch and can be adjusted between runs. The bootstrapper stays out of the way once the clients are up — no background tinkering, no surprise overhauls to gameplay systems. It does one job: get your instances running, keep them separated, and keep you informed while you play.

## Modules and Settings

### Multi-Instance Session Launching
Starts the requested number of Roblox sessions, each bound to a specific account profile, so multiple accounts come online as separate windows. It is the entry point that pulls profile assignments and sequencing rules into one launch plan.
- Set the number of instances to start and assign a profile to each slot before launching.
- Choose the startup order and the spacing between starts so sessions do not all initialize at once.
- Use a single launch action to bring up the entire configured set, or start individual slots when needed.
- Confirm the plan from the profile-to-instance mapping before committing the launch.

### Account Profile Library
Manages the account identities and session settings that every launch draws from, keeping the mapping between accounts and instances explicit.
- Add, rename, duplicate or remove profiles; duplicates are useful for testing variations of the same account setup.
- Mark a profile for automatic start or hold it back for manual launch.
- Review the profile list against instance slots to verify which account goes where.
- Reuse profiles across presets so the same account configuration does not need to be rebuilt.

### Per-Instance Isolation Controls
Keeps client data, settings and session state separated between accounts so one session does not silently affect another.
- Toggle isolation options per instance, covering client data, settings and session state separation.
- Set a global default and override it for individual profiles where different behavior is needed.
- Apply changed isolation settings on the next start of the affected instance rather than mid-session.

### Start, Stop and Restart Controls
Provides per-instance and group-level session control so one account can be cycled without disturbing the others.
- Start, terminate or restart a single session while the remaining instances continue running.
- Trigger a group action to close or relaunch every configured instance at once.
- Read per-instance status indicators to see which sessions are running, stopped or restarting.
- Restart a session to apply updated profile or isolation settings.

### Launch Sequencing and Staggering
Controls the order and timing of startup so resources are not contended by simultaneous initialization and a preferred account can come online first.
- Define the order in which instances begin, placing priority accounts earlier in the sequence.
- Introduce delays between launches to spread startup load across the machine.
- Save the sequence as part of a preset so the same predictable startup pattern is reused.

### Session Status Monitoring
Collects the state of every configured instance in one view so managed accounts can be checked without inspecting each window.
- See whether each instance is active and which profile it is currently using.
- Refresh the view or watch for status changes while sessions run.
- Identify stopped or unexpected sessions directly from the summary and act on them from the instance controls.

### Configuration Presets
Captures a complete setup as a named preset so a working multi-account arrangement can be restored and reproduced.
- Save profiles, instance count, isolation toggles and sequencing together under a preset name.
- Switch between presets to change the entire launch behavior for the next start.
- Edit a preset to update launch behavior without reconfiguring every option by hand.

### Logging and Diagnostics View
Records launch, stop and exit events in a readable activity view to support troubleshooting across many sessions.
- Adjust how much detail is retained in the activity view.
- Review which profile and event are associated with a failed start or unexpected exit.
- Use the recorded events alongside status monitoring to trace a problem to a specific account.

### Additional Settings
- Launch confirmation prompt that asks for approval before a full-group start.
- Automatic start on bootstrapper open for profiles marked for automatic start.
- Activity retention limit that controls how far back the diagnostics view keeps events.
- Notification on unexpected session exit so a stopped instance is noticed without watching the status view.
- Preset selection at startup so the last used configuration is restored on the next run.

## Usage Scenarios

### Running a Main Account and Two Support Accounts Together

**Goal:** A player wants three Roblox accounts online at once — one main account plus two support accounts — with each session kept separate, so a change in one session does not carry over into another.

**Steps:**
1. In the Account Profile Library, add three profiles, one for each account, and rename them so the mapping is obvious.
2. In Multi-Instance Session Launching, set the instance count to three and assign each profile to a slot, placing the main account first in the startup order.
3. Set a short spacing between starts so the sessions do not all initialize at once.
4. Enable the Per-Instance Isolation Controls as a global default, covering client data, settings and session state separation.
5. Review the profile-to-instance mapping and use the single launch action to bring up the whole set.

**Expected result:** Three separate Roblox windows appear in the chosen order, each tied to its assigned profile, with the per-instance status indicators showing all three as running. Adjusting settings inside one session does not affect the environment of the other two.

### Cycling One Account Without Disturbing the Others

**Goal:** The user needs to restart a single account to pick up a changed profile or isolation setting while the other sessions keep running.

**Steps:**
1. Open the Session Status Monitoring view and identify the instance using the profile that changed.
2. Edit the profile or its isolation override in the Account Profile Library so the new settings apply on next start.
3. Use the per-instance restart control for that session only.
4. Watch the status indicator change from restarting back to running.
5. Check the Logging and Diagnostics View to confirm the restart event is recorded against the correct profile.

**Expected result:** Only the targeted session closes and comes back up; the other instances stay active the entire time. The status summary shows the restarted instance running with the updated profile, and the activity view lists the restart with its profile name.

### Saving and Reusing a Staggered Setup for a Second Machine Session

**Goal:** A user has a working arrangement of four accounts with a specific startup order and staggering, and wants to restore it later without rebuilding every option by hand.

**Steps:**
1. Configure four profiles, the instance count, isolation toggles and the desired launch sequence with delays.
2. Save the entire setup as a named preset in Configuration Presets.
3. When returning later, select the preset from the preset selection at startup so the last used configuration is restored.
4. With the launch confirmation prompt enabled, review the mapped plan and approve the full-group start.
5. Keep the notification on unexpected session exit active while the sessions run.

**Expected result:** The same four accounts come online in the saved order with the same spacing and isolation settings, without any manual reconfiguration. If one instance exits unexpectedly, a notification appears and the activity view shows which profile was affected, so the user can restart just that session from the instance controls.

## Configuration

Configuration lives in `config/xeno.toml` — one file, plain keys, no guessing games. Launch the bootstrapper once and it writes a default profile you can tune before your first real session.

**Instance slots**
- `max_instances` — hard cap on concurrent Roblox clients. Set it to what your RAM and CPU can actually carry; the bootstrapper won't spawn past it.
- `preferred_account_order` — list of account labels, evaluated top to bottom when slots open.
- `auto_assign` — when true, newly freed slots pull the next account from your order list instead of waiting for a manual pick.

**Information overlays**
- `overlay.enabled` — master switch for all on-screen info.
- `overlay.metrics` — toggle individual readouts: per-instance FPS, memory footprint, and session uptime.
- `overlay.position` and `overlay.scale` — anchor corner and size, so overlays sit where they don't fight your HUD.
- `overlay.opacity` — dial it down for clean screenshots, back up when you're actually monitoring.

**Assistance behavior**
- `assist.hotkey_profile` — binds the assistance toggle per instance, so one client can run bare while another shows full info.
- `assist.update_interval_ms` — how often overlay data refreshes. Lower is snappier, higher is lighter on the system.
- `assist.safe_mode` — restricts assistance to read-only information display; nothing touches input.

**Profiles and persistence**
- `profile.active` — name of the profile to load at startup.
- `profile.remember_last` — restores your last session's slots and overlay layout on next launch.
- Config reloads on bootstrapper restart; no live hot-reload, so lock in your settings before you queue up.

## FAQ

**Q: What does this actually do?**
A: It's a multi-instance bootstrapper for Roblox with account management handled by Cejalin. You run multiple clients side by side, each tied to its own account profile, and the bootstrapper keeps the sessions clean and separated. Gameplay assistance and information overlays are layered on top — the core game itself is untouched.

**Q: Does it modify the game?**
A: No overhauls. No gameplay rewrites, no content replacement. It provides assistance features and info overlays — the kind of readouts and helpers that keep you informed mid-session — while staying out of the game's core systems.

**Q: Can I really run multiple instances at once?**
A: Yes. That's the point. Each instance boots into its own account context through Cejalin, so you're not fighting over a single session. Multi-instance is a first-class feature, not a workaround.

**Q: How does account handling work?**
A: Cejalin manages account profiles — you assign accounts to instances, and the bootstrapper handles the rest at launch. No manual juggling per session.

**Q: What are the overlays, exactly?**
A: Information overlays that surface relevant session data and assistance cues on top of gameplay. They're additive — informative, not intrusive. If you don't want them, configuration controls them.

**Q: Is configuration required to get started?**
A: Sensible defaults work out of the box. Configuration is there when you want to tune instance behavior, account assignments, or overlay visibility — not mandatory busywork.

**Q: Will this get me flagged?**
A: It's a bootstrapper and overlay layer, not a game modification suite. Still, you're responsible for how you use it. Read the Disclaimer — it's there for a reason.

**Q: Does it work with any account?**
A: It works with the accounts you configure through Cejalin. Bring your own accounts; the bootstrapper doesn't supply them.

**Q: What if an instance misbehaves?**
A: Isolate it — check that instance's account assignment and configuration first. Multi-instance setups fail loudest when profiles collide, so verify each instance has its own clean context.

## Disclaimer

This project is built for gameplay assistance and information overlays only. It does not modify game files, inject into game processes, or alter core gameplay systems beyond what is described in the features. What you get is a multi-instance bootstrapper with account management and on-screen information overlays — nothing more, nothing less. It is not a game overhaul, not a gameplay utility engine, and not a replacement for the game client.

Use it at your own risk. You are responsible for how you run it and for complying with the terms of service of any platform or game you use it with. The project is provided as-is, without warranty of any kind, express or implied, including but not limited to fitness for a particular purpose or non-infringement. The authors and contributors accept no liability for account actions, bans, data loss, or any damages arising from use or misuse of this project.

Nothing here guarantees a specific outcome, performance level, or compatibility with future game or platform updates. Behavior may change as third-party software evolves, and features can break without notice. Verify configuration against your own setup before relying on it in any session.

Redistribution, rebranding, or repackaging of this project under a different name is not endorsed by the authors. If you obtained this from anywhere other than the official project source, treat it as unverified.