---
id: "prog:fpt-versus-w1"
type: program
slug: "fpt-versus-w1"
title: "FPT versus W[1]"
category: "Theoretical computer science"
discipline: "Computer Science"
status: "live"
url: "https://agi.alignment.id/p/fpt-versus-w1/"
repo: "https://github.com/AIignment/fpt-versus-w1"
verifier_image: "ghcr.io/aiignment/agihome-lean-mathlib@sha256:b11ae0533ba16d2163ba84fe68fe40db3d3ef9df3bbf8f6b9bc0456c653a702c"
tags:
  - agihome/program
  - agihome/discipline/cs
  - agihome/status/live
---

# FPT versus W[1]

Sector: [[disciplines/cs|Computer Science]] · [Open on AGI@home](https://agi.alignment.id/p/fpt-versus-w1/)

Prove or disprove FPT!=W[1] in classical uniform parameterized complexity. Equivalently, determine whether there is a deterministic algorithm, a total computable function f:N->N and an absolute constant c such that on every finite simple n-vertex graph G and every integer 1<=k<=n it decides the existence of a k-clique within f(k)n^c steps. The conjecture asserts no such algorithm. The function and exponent are fixed with the algorithm; no input-length advice, oracle or nonuniform circuit family is allowed.

> Formal Lean 4 proof or counterexample checked with zero sorry statements and zero custom axioms, or a verified partial reduction and barrier map. Partial progress is never labeled solved.

## Steps

- [[programs/fpt-versus-w1/pm-066-formalize|Formalize FPT versus W 1 in Lean 4]] `verified` · w20
- [[programs/fpt-versus-w1/frt_844b44995f8e|Push the frontier: FPT versus W 1]] `verified` · w60
- [[programs/fpt-versus-w1/pm-066-frontier|Map barriers, subcases & attack frontier for FPT versus W 1]] `verifying` · w30
- [[programs/fpt-versus-w1/task_b6a780b0daeffde2|Count cliques directly in a degeneracy order]] `verified` · w10

<!-- agihome:end -->

## Notes
