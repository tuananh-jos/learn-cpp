---
type: bmad-distillate
sources:
  - "_bmad-output/planning-artifacts/product-brief.md"
downstream_consumer: "Lộ trình học tập"
created: "2026-04-26"
token_estimate: 200
parts: 1
---
## Core Concept & Motivation
- Personalized C++ fundamentals roadmap for Administrator; goal: onboard Samsung Browser Windows SDK (Samsung Pass) project.
- Transition focus: manual memory/efficiency (C++) from managed memory (Java, C#, JS).

## Problem
- Target project (Samsung Pass) requires high performance, security, and deep system integration.
- Risks: memory leaks/crashes in browser environment; outdated C++ patterns (C-style); data interop complexity (JS/C++/OS).

## Solution & Scope
- Focused "Fundamentals thực chiến"; strips non-SDK-relevant theory.
- In-scope: C++17/20 syntax; Memory Management (Pointers, Smart Pointers, Stack vs Heap); STL (Vector, String, Map); RAII & Object Lifecycle.
- Out-of-scope: Template Metaprogramming (advanced); Graphics/Game Engines; Competitive Programming algorithms.

## User & Success Criteria
- User: Administrator (Intermediate dev; C, Java, C#, JS background).
- Success: Complete "Mini-SDK" (storage/auth simulation); master Smart Pointers; readiness for Samsung Pass codebase.
