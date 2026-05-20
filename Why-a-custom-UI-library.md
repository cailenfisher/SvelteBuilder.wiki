# UI Component Architecture: Why SvelteBuilder Builds from Scratch

## Overview

SvelteBuilder takes a deliberate, layered approach to its UI component system: building most components from scratch while selectively leveraging Bits UI for accessibility-critical interaction primitives. This document explains the reasoning behind that decision and what it means in practice.

## The Problem with Existing Libraries

The Svelte ecosystem offers several component libraries — Flowbite-Svelte, Skeleton, shadcn-svelte, and others — and each has genuine merits. However, for a project spanning multiple domain-specific module libraries (commerce, logistics, and others), general-purpose component libraries consistently present the same set of problems:

- **Incomplete coverage.** No library covers all the ground a given domain requires, leading to gaps that need custom solutions regardless.
- **Excessive flexibility.** Libraries designed for general use accumulate configuration options that create surface area and cognitive overhead without adding value for specific use cases.
- **Inconsistency at the seams.** When a library's built-in components are supplemented with wrappers, overrides, or third-party integrations (data tables being the canonical example), the result is syntactic and visual fragmentation — components that almost match but never quite do.
- **Dependency risk.** Styled component libraries are deeply entangled with your visual identity. A library that stalls, changes direction, or drops Svelte support requires expensive migration work, especially after extensive customization.
- **Brand and aesthetic friction.** What is popular and looks good to developers working on personal projects is frequently not what corporate/enterprise stakeholders want their software to look like. SvelteBuilder aims to leverage deep real world enterprise experience, merged with best-of-breed design standards, to produce truly enterprise-grade whitelabel UI tooling that is flexible — but on target by default. 

This isn't a criticism of any particular library. It reflects an inherent tension: libraries built for everyone can rarely be optimized for anyone.

## The Architecture Decision

Rather than treating this as a binary choice between a full third-party library and building everything from scratch, SvelteBuilder separates concerns into distinct layers:

**Layer 1 — Design tokens:** Fully owned. Color, typography, spacing, radii, motion, and all visual variables are defined in SvelteBuilder's own token system. This is the consistency engine that ensures visual coherence across all modules.

**Layer 2 — Interaction primitives:** Delegated to [Bits UI](https://bits-ui.com). This covers components that are genuinely difficult to implement correctly — dialogs, popovers, comboboxes, date pickers, menus — where the complexity lies not in styling but in keyboard behavior, focus management, and ARIA semantics. Bits UI is unstyled by design; it provides headless, accessible behavior only. SvelteBuilder wraps these primitives behind its own component API, so Bits UI remains an implementation detail.

**Layer 3 — Styled components:** Fully owned. Every component that app authors and domain modules interact with is authored by SvelteBuilder, using Svelte 5 native idioms throughout. Styling, API shape, prop conventions, event patterns, and markup structure are all under direct control.

**Layer 4 — Domain components:** Fully owned. Module-specific widgets and patterns — built on the core layer — are where SvelteBuilder's primary value lives.

Headless logic libraries such as TanStack Table are evaluated case-by-case for complex data components where the logic layer is genuinely substantial (sorting, filtering, grouping, virtualization). The bar for introducing any dependency is that it must be purely behavioral, well-maintained, and cleanly separable from SvelteBuilder's presentation layer.

## Why Accessibility Drove the Layer 2 Decision

Accessibility compliance is not optional for the enterprise and commercial contexts SvelteBuilder targets. Section 508, EN 301 549, and WAI-ARIA conformance appear in procurement requirements, audits, and legal obligations across the industries this project serves. Getting interactive component accessibility right — focus trapping, roving tabindex, ARIA live regions, keyboard contracts — is an ongoing engineering discipline, not a one-time implementation task. The WAI-ARIA Authoring Practices Guide evolves, browsers vary in their AT support, and screen reader behavior has edge cases that surface slowly through real-world use.

Bits UI exists specifically to absorb this complexity. Its components are designed against WAI-ARIA specifications, include comprehensive keyboard support, and are exercised by a broad user base. Building and maintaining a comparable accessibility layer in-house would represent a significant and perpetual engineering commitment — one with no direct relationship to SvelteBuilder's actual product differentiation.

Using Bits UI for layer 2 is therefore not a compromise on ownership; it is the correct application of the principle that dependencies are justified when the problem they solve is genuinely hard, stable in interface, and not part of the project's core value proposition.

## What This Achieves

This architecture produces a component library that is:

- **Fully consistent**, because every visible surface — from a core button to a logistics-specific widget — is authored against the same token system and the same API conventions
- **Semantically clean**, with an emphasis on correct HTML structure and meaningful markup rather than div-heavy patterns
- **Dependency-minimal**, with external dependencies limited to behavioral primitives that sit below the component API surface
- **Idiomatic**, written in native Svelte 5 throughout, with readability and consistancy as core values

The cross-module design — where `sveltebuilder-commerce`, `sveltebuilder-logistics`, and other modules share a common component foundation — is only achievable because the core layer is wholly controlled. A component from one module looks, behaves, and reads (in code) exactly like a component from another. That consistency is the architecture's primary deliverable.

## Context

This decision reflects hard-won experience building and upgrading enterprise systems across a range of industries, including project management, inventory control, shipping logistics, CRM, and commerce — along with many niche spaces like power grid management, flight plan management, school adminstration, and so on. One pattern is near-universal in that work: general UI libraries eventually require custom wrappers, overrides, or supplementary components, creating exactly the fragmentation this architecture is designed to avoid. SvelteBuilder's component strategy is an attempt to start from first principles rather than inherit that fragmentation.

The project is open source. Feedback, issue reports, and contributions are welcome.