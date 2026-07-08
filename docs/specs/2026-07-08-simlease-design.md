# SimLease — Design

**Date:** 2026-07-08
**Status:** Approved
**Repo:** `alexissan/simlease` (public)

## Problem

Running several AI coding agents in parallel (Claude Code sessions, Codex, multiple worktrees) creates two failure modes:

1. **Collisions** — an agent grabs a simulator another agent is actively using and relaunches/reinstalls over it.
2. **Anonymity** — the human stares at several identical iPhone windows with no idea which task, agent, or session each belongs to.

A working prototype exists (`~/bin/connect-sim.sh`, the `sim-orchestrator` skill): shared JSON registry, POSIX-atomic `mkdir` locking with 10s stale-lock stealing, sticky allocation, GC that only deletes simulators it created. It is hardwired to Connect git worktrees, claims never expire, nothing is visible on the simulators themselves, and there is no UI. SimLease is the distribution-ready generalization.

## Decision summary

- **Approach:** Swift monorepo — `SimLeaseCore` library shared by a `simlease` CLI (swift-argument-parser, single binary) and a SwiftUI `MenuBarExtra` app. Rejected: evolving the bash/python script with a separate app (two codebases, weak OSS story) and Electron/Python (heavyweight, non-native).
- **Name:** SimLease. `simlock` rejected for SEO collision with carrier SIM-locking.
- **Scope:** CLI + menubar app ship together in v1 (user's explicit choice).
- **Hosting:** public GitHub repo with README, install instructions, and screenshots suitable for sharing on X.

## How it works

1. **Claim** — agent runs `simlease claim --label "TEF-4297 checkout"` → UDID on stdout.
2. **Rename** — the simulator is renamed `🔒 TEF-4297 checkout · iPhone 17 Pro`, so the Simulator window title names the task. Original name stored and restored on release.
3. **Lease** — every claim carries a TTL (default 2h). `simlease renew` extends it; expired leases are claimable again.
4. **Release/GC** — `simlease release` restores the name and deletes SimLease-created sims. GC self-heals after crashed agents.

## CLI surface

| Command | Behavior |
|---|---|
| `simlease claim` | Claim/reuse a simulator. Flags: `--label` (defaults to git branch, else cwd basename), `--agent` (defaults from env, e.g. `CLAUDECODE` → `claude-code`), `--device "iPhone 17 Pro"`, `--ttl 2h`, `--no-rename`, `--json`. UDID on stdout, human messages on stderr. Sticky per workdir. |
| `simlease release` | Free this workdir's sim (or `--udid` / `--label`). Restores original device name; deletes created sims. |
| `simlease renew` | Extend the lease (heartbeat). Build scripts call it per build. |
| `simlease status` | Table of leases: device, label, agent, workdir, lease remaining. `--json` for agents/app. |
| `simlease gc` | Reap expired leases and gone workdirs: restore names, delete created sims. |
| `simlease focus <label\|udid>` | Bring that simulator's window to the front. Shared with the app's row-click. |

## Allocation (ported from connect-sim.sh, plus leases)

On `claim`, under the lock:

1. **GC** — reap expired leases and dead workdirs (restore names; delete only `created: true` sims; never touch devices SimLease didn't create).
2. **Sticky** — this workdir already holds a live sim → renew and reuse.
3. **Claim free** — unclaimed available device, preferring newest iPhone Pro models.
4. **Create** — clone a new sim on the latest iOS runtime, marked `created: true`.

Concurrency: `mkdir` lockdir with 10s stale-steal around read-modify-write + atomic replace. Boot happens outside the lock.

## Registry — the CLI ⇄ app contract

`~/.simlease/registry.json`:

```json
{
  "schema": 1,
  "leases": {
    "<udid>": {
      "label": "TEF-4297 checkout",
      "agent": "claude-code",
      "workdir": "/Users/alexis/…/TEF-4297-worktree",
      "original_name": "iPhone 17 Pro",
      "renamed": true,
      "created": false,
      "claimed_at": "2026-07-08T10:12:00Z",
      "expires_at": "2026-07-08T12:12:00Z"
    }
  }
}
```

## Menubar app

- SwiftUI `MenuBarExtra`, `LSUIElement` (menubar-only), macOS 14+.
- Watches the registry file (DispatchSource) + polls `simctl` every few seconds for boot state.
- Rows: boot-state dot, task label (bold), device name, agent badge, lease countdown. Expired leases dimmed with warning tint.
- Click row → focus that simulator window: baseline `open -a Simulator --args -CurrentDeviceUDID <udid>` (zero permissions), upgraded to exact AXRaise window matching when Accessibility permission is granted.
- Row actions: release, copy UDID. Footer: GC now, launch at login, quit.

## Repo, docs & launch assets

- Layout: `Package.swift` (products `SimLeaseCore`, `simlease`), `App/` Xcode project for SimLease.app, `docs/`, `assets/` (screenshots), `Tests/`.
- README: hero screenshot (menubar open over named simulator windows), pitch, install, 60-second quickstart, AI-agent integration snippets (Claude Code + generic shell), architecture notes.
- Install: `brew install alexissan/tap/simlease` (tap formula builds CLI; app via GitHub Releases zip) + `make install` from source.
- CI: GitHub Actions — `swift build` + `swift test` on macOS runner.
- Screenshots captured on this machine once v1 runs; stored in `assets/`, embedded in README.

## Error handling

- Corrupt registry → backed up to `.corrupt`, start clean. Unknown `schema` → refuse with upgrade message.
- Crashed agent → lease expires; next claim/GC restores the name and frees the sim.
- `simctl rename` failure → non-fatal (lease still works; warning on stderr).
- No free device and create fails → clear error listing current leases.

## Testing

- `SimLeaseCore` unit tests with an injected fake process runner (no real simctl).
- Concurrency test: parallel claims must yield distinct UDIDs.
- Registry corruption/migration tests.

## v1 cut

**In:** everything above. **Out (v1.1+):** per-task colors, Sparkle auto-update, connect-sim.sh registry migration (Connect just switches `build-run` to `simlease claim`), Android emulators, multi-machine registries.
