# README ↔ Tools Sync Report

Tracks whether `README.md` accurately describes the actual tools/features in the
codebase. Two layers keep it honest:

- **Deterministic (CI):** `.github/workflows/readme-sync-check.yml` runs
  `scripts/check-readme-sync.mjs` on every push that touches docs/tool files
  (plus a weekly backstop). It asserts every tool in the canonical list
  (`src/app/landing-content.ts` `toolGroups`) is referenced in the README and
  that the "What's New" version matches `package.json`. Run locally:
  `npm run check:readme`.
- **Semantic (weekly AI):** the `weekly-readme-review` scheduled Claude routine
  reads the README against the real tool implementations and judges whether the
  *descriptions* are still accurate (not just present). It overwrites the
  "Latest semantic review" section below each week.

---

## Latest semantic review

<!-- WEEKLY-AI-REVIEW:START -->
**Review date:** 2026-12-21
**Deterministic check (`npm run check:readme`):** ✅ PASS — all **19** canonical tools are
referenced (coverage ✅) and the "What's New" top entry **v4.43.1** matches `package.json`.

The only `src/`/`README.md` change since the 2026-09-07 review is **v4.43.1** (`a72f0d5` — CI gates,
release tag check, Stripe webhook, account-approval RLS). It adds no tools and changes no tool
behavior the README describes. **All five findings from 2026-09-07 are still unfixed** and carry
forward; each code claim was re-verified this run. No new findings. Line numbers are against the
current README (shifted +10 from the last report by the v4.43.1 changelog entry).

### (a) Missing — tools in code/landing-content not documented in README
1. **DXRs project tab is undocumented.** *(carried since 2026-08-10)* Local and global project pages
   ship a **DXRs** tab backed by eight components in `src/components/dxrs/` (smart paste,
   import/export, row-detail dialog, analysis panel). **Features → Project Management**
   (lines 197–201) never mentions it; the only README occurrence of "DXR" is incidental, in the
   v4.11.0 changelog (line 81).
   → *Correction:* add a bullet to Project Management, e.g. "**DXR schedules** — Siemens DXR
   room-controller tables with smart paste, import/export, per-row detail, and an analysis panel;
   available on local and Global Projects."

### (b) Stale — README descriptions inaccurate vs the real tool
1. **Version badge + Versioning section still read v4.11.0.** *(carried since 2026-06-08)*
   - **Line 9** — badge `Version-4.11.0`.
   - **Line 365** — "**Current: v4.11.0**".
   Real version is **v4.43.1**. Ironically, v4.43.1 added a `sync-version --check` CI gate for
   `package.json`/`tauri.conf.json`/`Cargo.toml` — but it does not cover these two README strings.
   → *Correction:* bump both to v4.43.1; consider a dynamic shields.io badge, or extend
   `scripts/check-readme-sync.mjs` / `sync-version` to assert the badge and "Current:" line.
2. **Telnet HMI bullet omits Serial and says "browser-based".** *(carried)* **Line 236**: "browser-based
   Telnet terminal with session tabs, logging, and command history." The terminal has two modes,
   Telnet and **Serial** (`connectionMode === 'serial'`, `src/app/terminal/page.tsx:509,522`;
   `nativeSerialListPorts` import at `:50`), and live connections need the desktop app — the README's
   own Desktop App table (line 324: "Serial port / Telnet — Browser No / Desktop Yes") contradicts
   the bullet.
   → *Correction:* "**Telnet HMI** — terminal with Telnet (TCP) and serial-port modes, session tabs,
   logging, ANSI rendering, and command history; live connections require the desktop app."

### (c) Phantom — features described in README that don't exist in code
1. **macOS desktop app.** *(carried since 2026-06-08)* Claimed at **line 327** ("Platform — Windows +
   macOS"), **line 330** ("macOS .dmg"), and **line 103** (v4.9.1 "macOS Desktop App … macOS aarch64
   build matrix"). `.github/workflows/release.yml` (lines 15–18) builds only `windows-latest`;
   desktop releases are Windows-only by project rule.
   → *Correction:* Platform → "Windows"; drop "macOS .dmg"; strike or annotate the v4.9.1 entry.
2. **"Command palette" does not exist.** *(carried since 2026-09-07)* **Line 260**. No `cmdk` /
   `CommandDialog` / `CommandPalette` anywhere in `src/` or `package.json`; ⌘K/Ctrl+K in
   `src/components/layout/top-bar.tsx:57` calls `goToSearch()` → `router.push('/search')` (line 33).
   → *Correction:* delete the bullet or fold it into "Global search" (line 258): "… ⌘K / Ctrl+K
   from anywhere."

### Out of scope / aside (not a README finding)
- `src/app/landing-content.ts:43` still says the Register Tool decodes "BACnet, Modbus &
  **LonWorks** values"; no LonWorks handling exists in the register tool. README line 229 is
  accurate — the drift is landing-page copy only. (Carried from 2026-08-10.)

**Summary:** deterministic ✅ PASS · missing **1** · stale **2** · phantom **2** — all carried, none new.
<!-- WEEKLY-AI-REVIEW:END -->
