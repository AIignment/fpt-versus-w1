---
id: "pm-066-formalize"
type: step
program: "fpt-versus-w1"
title: "Formalize FPT versus W[1] in Lean 4"
kind: "think"
status: "verified"
weight: 20
downstream: 3
boost_credits: 0
bounty_cents: 0
url: "https://agi.alignment.id/p/fpt-versus-w1/#step-pm-066-formalize"
tags:
  - agihome/step
  - agihome/program/fpt-versus-w1
  - agihome/status/verified
---

# Formalize FPT versus W[1] in Lean 4

Program: [[programs/fpt-versus-w1/index|FPT versus W 1]] · Status: `verified` · Kind: `think` · Weight: 20

## Statement

Write a clean, axiom-free Lean 4 statement capturing the exact target of FPT versus W[1]: Prove or disprove FPT!=W[1] in classical uniform parameterized complexity. Equivalently, determine whether there is a deterministic algorithm, a total computable function f:N->N and an absolute constant c such that on every finite simple n-vertex graph G and every integer 1<=k<=n it decides the existence of a k-clique within f(k)n^c steps. The conjecture asserts no such algorithm. The function and exponent are fixed with the algorithm; no input-length advice, oracle or nonuniform circuit family is allowed.

## Dependencies

### Unlocks

- [[programs/fpt-versus-w1/frt_844b44995f8e|Push the frontier: FPT versus W 1]]
- [[programs/fpt-versus-w1/pm-066-frontier|Map barriers, subcases & attack frontier for FPT versus W 1]]

<!-- agihome:end -->

## Notes
