---
type: path
track: Projects
time: ~6 h
projects: ["[[Homelab]]"]
tags: [path, project]
updated: 2026-12-20
---

# Project - Game day

> **Goal:** practise incidents before they happen: break things on purpose, one at a time, find the cause from symptoms only, fix it, and write a short postmortem.
> **Time:** ~6 h. Best with a friend who breaks things while you're out of the room.
> **Before:** [[Path - Security and failure]] · [[Path - Seeing inside]]. **All paths:** [[Paths]]

## Rules
- One fault at a time; note the time you start.
- Diagnose only from symptoms: the portal, Slack, `make status`, Headlamp, `kubectl describe`, logs, metrics, traces. No peeking at what was changed.
- Fix it the proper way (git, a release or `make unpin`), then [[Homelab - Check the homelab]] passes.

## Faults (pick, or have a friend pick)
| Fault (how to cause it) | Symptom you should see |
|---|---|
| Delete a Deployment by hand: `kubectl --context homelab -n apps delete deploy kitchen-atelier` | the Kitchen page fails for a few seconds, then Argo CD recreates it (self-heal); its history shows the sync |
| Scale the model server to 0: `kubectl --context homelab -n llm scale deploy llm --replicas=0` | Argo CD puts it back at once: the change never sticks. Ask what else would undo a hand-made change |
| Memory limit too low, on a branch: `resources.limits.memory: 32Mi` for `homelab-ui`, pushed, then `make pin VERSION=<branch>` | `OOMKilled`, `CrashLoopBackOff`, an alert in Slack. Undo: `make unpin` |
| A typo in a component's values on a branch (a wrong indentation in `gitops/values/loki.yaml`) | `make check` fails before anything deploys: the safety net working |
| Restart Keycloak: `make restart APP=keycloak` | new sign-ins wait; pages already open keep working until their 5-minute token needs renewing |
| Take the `agent:kitchen` role from a test account (Keycloak admin console, the account's groups) | the kitchen agent answers `403` for that account only; everyone else is fine |
| Stop Tailscale on the worker for 5 min: `sudo systemctl stop tailscaled` (from its console, not SSH over Tailscale!) | the cluster talks over `tailscale0`, so the worker goes `NotReady`, the apps' addresses fail and probe alerts fire; the watchdog restarts tailscaled within ~2 min |

## Postmortem (one per fault, 10 lines)
What happened · how it was noticed · time to cause · time to fix · the root cause · what would have caught it earlier (an alert? a test?) · one action. Blameless: about the system, not the person.

## Reward
Faster than you think: the second time is half the first. Keep the postmortems in the [[Log]] — they're the most valuable notes a team has.
