# Liberu Ecommerce — Laravel Go

> A Liberu modular product application.

---

[Laravel Filament reference](https://github.com/liberusoftware/project-ecommerce-laravel-filament) · [Boilerplate reference](https://github.com/liberusoftware/project-boilerplate-laravel-filament) · [Liberu Software](https://liberusoftware.com)

## Overview

This repository is the Go implementation track for Liberu Ecommerce. It follows Liberu's Laravel-style modular application architecture while using a compiled Go backend. The Go application owns domain rules, persistence, authentication, tenancy, authorization, jobs, and web delivery.

The planned runtime is Go with context-aware HTTP handlers, a modular service composition model, and the Inertia.js v3 server protocol. The existing Inertia React and Vue frontend specifications remain the presentation layer; this repository does not introduce a separate frontend architecture.

## Planned product scope

The following capabilities summarize the Laravel Filament reference application and describe the intended scope for this implementation:

- A Liberu modular product application.

## Module architecture

Product capabilities are intended to live in independent `module-*-laravel-go` packages. The project repository composes those modules and owns host-specific configuration, application shell, migrations, and cross-module integration. Modules should depend on public contracts rather than on the host application.

## Repository status

This is a public project skeleton. The README records the product scope and intended runtime direction; application code, migrations, frontend assets, tests, and CI have not yet been added. The scope above is a plan, not a claim of implemented feature parity.

## References

- [Laravel Filament product reference](https://github.com/liberusoftware/project-ecommerce-laravel-filament)
- [Liberu Boilerplate README](https://github.com/liberusoftware/project-boilerplate-laravel-filament/blob/main/README.md)
- [Liberu documentation](https://github.com/liberusoftware/documentation)
