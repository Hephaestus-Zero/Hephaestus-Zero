# Onur Eşer

**B.Sc. Computer Engineering (3rd Year, GPA 3.61/4.00)** · Bandırma Onyedi Eylül University (BANÜ), Türkiye  
**Extremal Combinatorics · Lean 4 & Independent-Kernel Formal Verification · C11 AI-Agent Systems**

[ORCID `0009-0006-1294-8677`](https://orcid.org/0009-0006-1294-8677) · [Research Dossier](https://hephaestus-zero.github.io/dossier/) ([1-Page PDF](https://hephaestus-zero.github.io/dossier/Onur-Eser-Research-Dossier.pdf)) · [Ramsey Graph Repository](https://www.ramseygraphs.org/user/OnurEser) · [Research Homepage](https://hephaestus-zero.github.io/) · [Schur 545 Verifier](https://hephaestus-zero.github.io/schur-545/) · [Schur Thresholds](https://hephaestus-zero.github.io/schur-thresholds/)

---

### Independently Verified Mathematical Records

All constructions, proofs, and searches below were conducted solo on a single consumer laptop (*Monster Tulpar T6 V3.7* — Intel Core i9-13900HX, NVIDIA RTX 5070 Ti Laptop GPU 12 GB VRAM, 32 GB RAM) using a transparent human-directed AI (`OpenAI Codex` / `Gemini 4 Neon`) + C++ + Lean 4 + Rust Nanoda verification workflow.

| Record / Contribution | Verified Result | Independent External Verification |
|---|---|---|
| **Sixth Classical Schur Number** | **$S(6) \ge 545$** (+7 over prior 538 record) & **$R_6(3) \ge 547$** | [Leaps in Bounds PR #488](https://github.com/daniel-munro/leaps-in-bounds/pull/488) — **Merged** (`a4d6508`, `2026-12-13`), [`schur-6`](https://leapsinbounds.org/constants/schur-6/) `Checked construction` |
| **Multicolor Ramsey $K_{546}$ Colouring** | **148,785 edges**, 0 monochromatic $K_3$ (best construction on record) | [Ramsey Graph Repository `3-3-3-3-3-3-546-1`](https://www.ramseygraphs.org/coloring/3-3-3-3-3-3-546-1) — **`[VERIFIED OFFLINE]`** (`2026-12-18`, `pcheck.c`) · [Cell Page](https://www.ramseygraphs.org/mcell/3-3-3-3-3-3) |
| **8 Derived Schur / Weak-Schur Bounds** | $S(11..13)$ & $WS(7,10,12,13,14)$ via Rowley / Ageron et al. / Masbatin templates | [Leaps in Bounds PR #488](https://github.com/daniel-munro/leaps-in-bounds/pull/488) — **10/10 `Checked construction`** + standalone Lean 4.36.0 (`Schur545.lean`, `Nine.lean`) |
| **Upstream $S(6) \le 545$ Obstructions** | Five-split closure at 546 & Lean 4.37.0 four-split 18-support reduction (removing `RamseyFive307`, assuming only $S(5) \le 160$) | [`mysticflounder/schur-numbers-research` PR #1](https://github.com/mysticflounder/schur-numbers-research/pull/1) (`d1a9579`) & [PR #2](https://github.com/mysticflounder/schur-numbers-research/pull/2) (`96c4153`) — **Both Merged** (4 review rounds, Lean CI passing) |

---

### Formalized Preprints & Active Research Frontier

- **[`schur-545`](https://github.com/Hephaestus-Zero/schur-545)** ([v1 Release](https://github.com/Hephaestus-Zero/schur-545/releases/tag/v1) · [In-Browser Verifier](https://hephaestus-zero.github.io/schur-545/)) — *A six-colour Schur partition of $\{1, \ldots, 545\}$* (Dec 2026). Zero-dependency Lean 4.36.0 certification of all 10 lower bounds (standard 3 axioms only; word SHA-256 `71267cc6...da4725`), plus a separate finite Python proof (`anc/Distance.py`, 120,120 choices) of distance $\ge 50$ separation on a connected 539-family. *Submitted to the Bulletin of the London Mathematical Society (Dec 2026; currently in preliminary editorial checks; preprint not yet peer reviewed).*
- **[`schur-thresholds`](https://github.com/Hephaestus-Zero/schur-thresholds)** ([v1 Release](https://github.com/Hephaestus-Zero/schur-thresholds/releases/tag/v1) · [Interactive Calculator](https://hephaestus-zero.github.io/schur-thresholds/)) — *Exact two-colour Schur numbers with prescribed support* (Dec 2026). Resolves **Gaiser's Open Question 6.4** via a closed-form integer square-root onset $K(m)$, disproves **Sun's Conjecture 12** proving $(92,79)$ is the sole exception (forcing length 298,091), and proves $WS_{20} = 4{,}770$. **37 theorem statements verified by dual kernels:** Lean 4.36.0 + independent Rust kernel **Nanoda** across **7,844 declarations** (0 errors, standard 3 axioms only). *Submitted to Mathematika (Dec 2026; currently in preliminary editorial checks; preprint not yet peer reviewed).*
- **Active Frontier — $S(6) \le 545$ ([`Hephaestus-Zero/schur-numbers-research`](https://github.com/Hephaestus-Zero/schur-numbers-research)):** The exact value of $S(6)$ and the upper bound $S(6) \le 545$ remain **open**. Public milestone branches provide unconditional $\ge 4$ mixed pairs (Lean 4.37.0 + Nanoda 4,308 decls + `lean4lean` 114,177 decls), conditional $\ge 5$ mixed pairs assuming $S(5) \le 160$ (Nanoda 14,229 decls), and $\ge 22$ noncentral deficiencies across 1,872,426,446 pairs when $182, 364$ avoid the final colour (finite C++ premises outside Lean).

*Note: arXiv `math.CO` submission prepared (awaiting first-time endorsement); immutable v1 PDFs, Lean code, and SHA-256 supplements are hosted directly on GitHub Releases & Pages.*

---

### Open-Source AI-Agent & Verification Infrastructure (MIT · CI Green)

| Repository | Stack | Core Capability & Measured Benchmark |
|---|---|---|
| **[`hslice`](https://github.com/Hephaestus-Zero/hslice)** (`v0.2.0`) | C11 | Sub-2ms `mmap` 3-gram indexer & structural AST code slicer (`1.26–1.74 ms` lookups; **-93.5% to -96.2%** coding-agent file-read tokens in 1-shot `-x`); Claude Code, Codex, Grok Build, Cursor & Gemini CLI integrations |
| **[`kv-cache-optimizer`](https://github.com/Hephaestus-Zero/kv-cache-optimizer)** (`v1.0.0`) | Python + C11 | Forensic KV-cache auditor + `1.21 ms` C11 guard for short-TTL (`~25s`) LLM endpoints (measured on 80 transcripts / 656.2M input tokens; counterfactual `+11.9` to `+26.8 pp` hit lift) |
| **[`hshield`](https://github.com/Hephaestus-Zero/hshield)** (`v0.2.1`) | C11 | Unprivileged Linux Landlock (ABI v6 FS + TCP) agent sandbox, repo-trap auditor, and zero-import Pickle VM scanner |
| **[`hveritas`](https://github.com/Hephaestus-Zero/hveritas)** (`v0.1.0`) | Python | Network-isolated (`--network=none`) anti-reward-hacking verification harness with `O_NOFOLLOW` staging, AES-256-GCM held-out oracle vaults & `O(log n)` bisect |
| **[`hephaestus`](https://github.com/Hephaestus-Zero/hephaestus)** (`v0.1.0`) | C11 + SQLite | Modular 5-organ agent spine (`slice`, `shield`, `verify`, `memory`, `voice`; 16 MCP tools) |
