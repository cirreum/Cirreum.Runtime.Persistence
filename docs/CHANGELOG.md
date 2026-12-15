# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [2.0.1] - 2026-12-14

### Updated

- Updated `Cirreum.Persistence.Azure` to 4.3.0, in which index attributes declare an indexing policy
  without `[IndexingPolicy]` and a policy states the root path. See its changelog.

## [2.0.0] - 2026-12-14

### Breaking

- The extension methods (`AddPersistence()`) moved from the `Microsoft.AspNetCore.Hosting` namespace to
  `Cirreum.Runtime`. The package does not use ASP.NET Core, and `Cirreum.Runtime` is the namespace an
  application already imports for `DomainApplication`. See `MIGRATION-v2.md`.

### Updated

- Updated NuGet packages (.NET 10.0.16 security servicing wave).

## [1.0.67] - 2026-12-03

### Updated

- Re-pinned **`Cirreum.Persistence.Azure`** to 4.1.0: entity `ttl` is now persisted, container time-to-live is set when a container is auto-created, and entity types sharing a container must declare the same container settings. See that package's 4.1.0 release notes before upgrading an app with auto-creation enabled.

## [1.0.66] - 2026-11-29

### Updated

- Updated NuGet packages (.NET 10.0.15 servicing wave).

## [1.0.65] - 2026-10-27

### Updated

- Updated NuGet packages.

## [1.0.64] - 2026-10-26

### Updated

- Re-pinned against the host-invocation wave: **`Cirreum.Persistence.*`**, **`Cirreum.RemoteConnections.*`**, **`Cirreum.Graph.Provider`**, **`Cirreum.Runtime.Wasm`** 4.0.3 — where referenced (all carry `Cirreum.Domain` 5.1.1 / `Cirreum.Contracts` 6.2.0).

## [1.0.63] - 2026-10-25

### Updated

- Updated NuGet packages.

## [1.0.62] - 2026-08-29

### Updated

- Updated NuGet packages.

## [1.0.61] - 2026-08-26

### Updated

- Updated NuGet packages.

## [1.0.60] - 2026-08-25

### Updated

- Updated NuGet packages.

## [1.0.59] - 2026-08-20

### Updated

- Updated NuGet packages.

## [1.0.58] - 2026-08-04

### Updated

- Updated NuGet packages (Cirreum spine 4.2.0 wave repins).

## [1.0.57] - 2026-07-31

### Updated

- Updated NuGet packages (Cirreum spine 4.0.1 wave: records-only grant semantics via `Cirreum.Domain` 4.0.1 / `Cirreum.Contracts` 4.0.1; Infrastructure and Runtime repins).

## [1.0.56] - 2026-07-30

### Updated

- Updated NuGet packages — picks up the `Cirreum.Domain` 3.0.0 authorization-enforcement wave
  (fail-open operation-authorization fix + `IPolicyAuthorizer` rename) through the re-pinned
  lower-layer packages; see Cirreum.Domain `MIGRATION-v3.md`.

## [1.0.55] - 2026-07-29

### Updated

- Updated NuGet packages.

## [1.0.54] - 2026-07-27

### Updated

- Updated NuGet packages.

## [1.0.53] - 2026-07-24

### Updated

- Updated NuGet packages.

## [1.0.52] - 2026-07-20

### Updated

- Updated NuGet packages.

## [1.0.51] - 2026-07-19

### Updated

- Updated NuGet packages.

## [1.0.50] - 2026-07-11

### Updated

- Updated NuGet packages (`Cirreum.Persistence.Azure` 2.0.10 → 2.1.1).

## [1.0.49] - 2026-07-09

### Updated

- Updated NuGet packages.

## [1.0.48] - 2026-07-04

### Updated

- Updated NuGet packages.

## [1.0.47] - 2026-05-10

### Updated

- Updated NuGet packages.

## [1.0.46] - 2026-05-10

### Updated

- Updated NuGet packages.

## [1.0.45] - 2026-05-01

### Updated
- Updated NuGet packages.

