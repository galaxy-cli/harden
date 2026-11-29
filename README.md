# harden

A living library of practical guides for hardening tools, systems, and workflows—without turning everyday life into a fragile science project.

---

## Why This Repo Exists

Most security advice falls into one of two traps:

1. **Do nothing at all:** Leave defaults wide open, skip basic segmentation or backups, and hope nothing goes wrong.
2. **Over-engineer everything:** Stack dozens of obscure tweaks, brittle rules, and extreme workarounds until simple tasks break, updates become chores, and you end up undoing half of it anyway.

`harden` sits in the middle. It collects straightforward, realistic ways to harden whatever you are working with—browsers, home networks, password workflows, storage devices, and more—with an eye toward **real-world trade-offs**, **maintainability**, and **not breaking what you actually use**.

---

## How Guides Are Approached Here

- **Start with the real risk:** Focus on high-impact controls and clear trust boundaries rather than chasing every theoretical edge case.
- **Respect trade-offs:** Every layer of hardening has a cost—extra steps, higher maintenance, compatibility friction, or new bottlenecks. Good setups name those trade-offs upfront.
- **Keep it modular:** Use what fits your threat model and daily habits today, and skip what adds noise without meaningful protection.
- **Favor clarity over cleverness:** Simple, repeatable steps beat complicated setups you cannot easily troubleshoot later.

---

## What Goes in Here

- **Software & Browsers:** Practical privacy and configuration baselines that balance protection against breakage and uniqueness.
- **Networks & Infrastructure:** Segmentation, traffic control, DNS handling, and resilient layouts for home or lab environments.
- **Data & Credentials:** Local workflows, encryption habits, and recovery/backup discipline.
- **Hardware & End-of-Life:** Sanitizing, removing, or destroying storage media cleanly when retiring or parting with devices.

---

## Status

This repository is an evolving personal reference—notes get updated as tools change, edge cases show up in practice, and simpler or better patterns replace older ones.