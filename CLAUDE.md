# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**Eclipse Fennec MCP** — A lightweight, reactive MCP (Model Context Protocol) server framework for OSGi environments. Enables AI/LLM clients to interact with live OSGi runtimes via the MCP protocol. Built with Java 21, OSGi Declarative Services, and Project Reactor.

The current concrete use case is exposing Apache Felix Gogo shell commands as MCP tools over HTTP.

## Build Commands

```bash
./gradlew build                                       # Build everything + run tests
./gradlew clean build                                 # Clean build
./gradlew :org.eclipse.fennec.mcp.gogo.tools:test    # Run tests for a single module
./gradlew codeCoverageReport                          # JaCoCo coverage report (HTML + XML)
./gradlew perfTest                                    # Run @Tag("perf") benchmarks only
./gradlew release                                     # Release build (CI only)
```

**Requirements:** Java 21, Gradle wrapper included (bnd 7.2.1+ workspace plugin)

## Build System

- **Gradle** with **bnd workspace plugin** (`biz.aQute.bnd.workspace`) — each module is an OSGi bundle project
- Central bnd config: `cnf/build.bnd` (libraries, repos, base version 0.1.0, Java 21 target)
- Maven coordinates under group `org.eclipse.fennec.mcp`
- Workspace library definitions in `org.eclipse.fennec.mcp.workspace.library/`
- `@Tag("perf")` tests are excluded from normal builds; run via `./gradlew perfTest`

## Architecture

### Module Dependency Flow

```
org.eclipse.fennec.mcp.endpoint          <- Client half: MCPEndpoint + RemoteMCPEndpoint (OSGi only, no MCP SDK)
    ^
    |
org.eclipse.fennec.mcp.api               <- Server half: whiteboard API (interfaces + abstract bases, MCP SDK)
    ^           ^           ^
    |           |           |
gogo.tools  tool.provider  http.component
(MCPTool     (Aggregates    (HTTP servlet
 impls)      MCPTools)       transport)
    |           |           |
    +------ gogo.runtime ---+             <- Activator wiring all services
                |
      gogo.runtime.config                 <- OSGi Configurator JSON (resource-only bundle)
```

### Module Purposes

| Module | Purpose |
|--------|---------|
| `org.eclipse.fennec.mcp.endpoint` | **The client half, and the only bundle a pure MCP client needs.** `MCPEndpoint` (name + URL of an addressable MCP server) and `RemoteMCPEndpoint` (factory PID, `server.name` + `server.url`) publishing a server hosted elsewhere — configuration is the whole implementation, and the URL is never probed. Imports nothing but `java.*`: no MCP SDK, no Reactor, no Jackson, so a consumer that only has to *reach* a server never drags the SDK closure in (#31). |
| `org.eclipse.fennec.mcp.api` | **The server half.** Depends on `mcp.endpoint`. `MCPServer` (extends `MCPEndpoint`, adds the aggregated tool/prompt/resource specs), `MCPTool`, `MCPToolProvider`, `MCPResourceProvider`, `MCPPromptProvider`. Abstract bases: `AbstractMCPTool` (schema loading), `AbstractHttpMCPServer` (servlet lifecycle). Bind to `MCPEndpoint` to merely reach a server, `MCPServer` to read what it serves. Also the one place both tool bundles can share: `UriPatterns` (the exact / `prefix*` / `*` matcher every allow- and deny-list speaks) and `AnnotationVisibility` + its `MCPAnnotationVisibility` PID, which is here rather than in either tool bundle so an annotation deny-list cannot be half-enforced. This is the only bundle in `api` carrying a DS component. |
| `org.eclipse.fennec.mcp.gogo.tools` | Concrete tool implementations: `ExecuteGogoTool` (runs Gogo commands), `ListCommandsTool` (discovers available commands). |
| `org.eclipse.fennec.mcp.emf.tools` | EMF model tools (28 MCP tools): build/validate/serialize EMF instances **and** author Ecore metamodels (EPackage/EClass/EDataType/EEnum/EAnnotation/EOperation/features + full generics), register them into a session-local `PackageRegistry` (so their classes become instantiable), and round-trip via hardened inline-XMI import. `create_epackage` and `add_eclass` are **composite**: they take their children inline (`eClassifiers` / `eAttributes` / `eReferences` / `eAnnotations` / `eLiterals`), wired in a second pass so intra-package `#//<Name>` refs are order-independent, all-or-nothing against the dataset, and returning the `objectId` of every nested element — an agent authors a package in one call instead of one per element. `export_package` emits a registered package's full `.ecore` (annotations, abstract classes, nsURI-based hrefs for cross-package supertypes) — the full-fidelity read `describe_eclass` cannot give. `list_metamodel`, `describe_eclass` and `export_package` also take a `fingerprint`: they read through an `EPackage.Registry` (one package per nsURI), so without it they are blind to a second registered version rather than merely ambiguous — the fingerprint resolves via `MetadataService` and reaches a version the registry does not hold, an nsURI with several versions is refused, and `export_package` refuses a version mismatch outright. Session-scoped datasets with replayable recipes. Deny-all allow-lists on `EMFModelGuard` PID (exact / `prefix*` / `*` patterns via `UriPatterns`, shared with `EMFPackageRegistry`; `allowedPackages()` filters the live registry so late-registered packages match a prefix rule, and the package and class lists stay independent), registration policy + LRU cap on `EMFPackageRegistry` PID, caps on `EMFDatasetRegistry` PID. See `docs/emf-metamodel-authoring.md`. |
| `org.eclipse.fennec.mcp.metadata.tools` | Discovery tools (9) over the EMF metadata layer (`MetadataService` / `MetadataIndexReader`): query classes/features/operations by EAnnotation across every registered package (omitting `value` matches any value for the key), resolve a bare class name, enumerate annotation sources and aspect type ids, read one element's parsed aspects with their diagnostics, and report index wiring. **Every nsURI-addressed read also takes a `fingerprint`**, because registration is keyed by model fingerprint and one nsURI can hold several versions (one model at two atlas stages): an ambiguous nsURI is refused via `PackageSelector`, never resolved to the newest, and the refusal lists the fingerprints (`describe_metadata_status` lists them unprompted). Hits carry `modelFingerprint` and de-duplicate per version, so a wide query stops collapsing two versions into one. `origin` is three-way and read positively — `osgi-service` (has `service.id`), `session` (announced with no properties), `external` (registered with build context by a third party, e.g. model.atlas staged reads) — because the old two-way split attributed anything without a `service.id` to the caller's own session. Identity-and-structure results, no package/class allow-list — "query wide to locate, read narrow to copy" — but the `MCPAnnotationVisibility` deny-list **is** enforced here (a source denied only in `emf.tools` would still be enumerated by `list_annotation_sources` and returned by `find_*_by_annotation`). No codec dependency. See `docs/metadata-discovery-tools.md`. |
| `org.eclipse.fennec.mcp.tool.provider` | Whiteboard aggregator: collects `MCPTool` services (dynamic — changes propagate as `notifications/tools/list_changed`), converts to MCP `AsyncToolSpecification` objects. 1-minute timeout per tool execution. Notifies **every** server bound to it, not just the last to activate; servers add and remove their listener (`onToolsChanged` / `removeToolsChangedListener`) around their own lifecycle. |
| `org.eclipse.fennec.mcp.service.tools` | Bridge exposing `ServiceClient` operations (imported SOAP/OpenAPI/gRPC documents from emf.util) as MCP tools. Deny-all (`clients.target` + `operations.allow`), tools carry `tool.namespace=service-bridge`. See `docs/service-client-bridge.md`. |
| `org.eclipse.fennec.mcp.auth.jwt` | `McpTokenVerifier` validating JWTs offline against an IdP's JWKS (Keycloak etc.). See `docs/mcp-auth-keycloak.md`. |
| `org.eclipse.fennec.mcp.http.component` | HTTP transport: `HttpMCPServerComponent` extends `AbstractHttpMCPServer` and is registered via OSGi HTTP Whiteboard as a servlet; it publishes both `MCPServer` and `MCPEndpoint` from one registration, so a client binding to `MCPEndpoint` is satisfied by this or by a `RemoteMCPEndpoint` without knowing which. |
| `org.eclipse.fennec.mcp.gogo.runtime` | Activator component that triggers the MCP server lifecycle for Gogo integration. Has `launch.bndrun` for local runs. |
| `org.eclipse.fennec.mcp.gogo.runtime.config` | Resource-only bundle with OSGi Configurator JSON (HTTP port 8088, servlet at `/mcp/gogo`). |
| `org.eclipse.fennec.mcp.emf.runtime` | The base EMF server runtime — activator providing `osgi.implementation=mcp.emf`. `launch.bndrun` resolves an enclosed runtime: no model.atlas, no JAX-RS, no inference. `secrets.bndrun.template` (copy to an untracked `secrets.bndrun`) feeds `MCP_EMF_AUTH_TOKEN` through configadmin interpolation. |
| `org.eclipse.fennec.mcp.emf.runtime.config` | Configurator JSON for the base EMF runtime: Felix HTTP on 127.0.0.1:8099, `MCPToolProvider~emfModel` (28) and `~emfMetadata` (9), and the `/mcp/emf` server. Its `toolProviders.target` also names `model_atlas_tool_provider`, but the minimum is **2** — the third binds only when the model.atlas bundles are deployed. Owns the singleton PIDs `EMFModelGuard` and `EMFPackageRegistry`, which are deployment-wide and **cannot** be contributed to from another config bundle. |
| `org.eclipse.fennec.mcp.emf.runtime.config.atlas` | Optional overlay pointing the runtime at a model.atlas scope for **reading** EPackages (`rest.client~jena`); needs the `model.atlas.rest.client.*` bundles. Read side only — publishing config lives in the model.atlas project's `model.atlas.mcp.config`. `base.uri` is `$[env:MODEL_ATLAS_BASE_URI]`, deliberately the same variable the publisher reads, so one value configures both directions. The three scope keys follow the same rule one step further: `MODEL_ATLAS_SCOPE`, falling back to `MODEL_ATLAS_PUBLISHING_SCOPE`, then to `jena` (#51) — a renamed tenant is renamed once, and the fallback is on an *unset* variable, never an empty one. `~jena` is only a factory instance name and stays put. |
| `org.eclipse.fennec.mcp.inference.runtime` | **Resolution anchor for the inference feature.** Provides `osgi.implementation=mcp.inference` and requires the closure it needs: `emf.tools`, `metadata.tools`, `inference.config`, and the model.atlas project's `model.atlas.mcp.tools` + `model.atlas.mcp.config`. One `-runrequires` on the capability turns the feature on, which is what makes `~inference`'s hard minimum of 20 safe. Its `MCPServer` reference is targeted at `(server.name=osgi-emf-inference-mcp-server)` — a runtime hosting both endpoints publishes more than one. Has `launch.bndrun` + `secrets.bndrun.template` for both tokens, and `inference.runtime_docker.bndrun` — the same requirements resolved for a container, exported by `export.inference.runtime_docker` into `docker/inference/` (see that folder's README). Its `-dependson` lists every bundle the bndruns name only by identity: without it an export resolves against the previously built copy, so a changed configurator JSON ships stale. Its `build.gradle` adds **`verifyRunbundles`**, the gate for #50: it re-resolves both bndruns into the build directory and fails when the committed `-runbundles` no longer match, as a *set* — bnd appends while a fresh resolve sorts, which is also why bnd's order-sensitive `failOnChanges` cannot be used. `export` only checks that a named bundle can be found, so it is blind to a new requirement. The docker bndrun carries two things `launch.bndrun` does not need: an `-augment` giving `io.modelcontextprotocol.sdk.mcp-json-jackson3` the `osgi.service` capabilities its DS descriptors already publish (the SDK is built with bnd's DS requirements off, so under `-resolve.effective: active` nothing satisfies `objectClass=McpJsonMapperSupplier`), and `gogo.tools` on the `-runblacklist` (that same effective:active turns `MCPToolProvider`'s AT_LEAST_ONE `tools` reference into a real service requirement, which the resolver would satisfy with a shell-execution tool although `emf.tools` is already in the set). With both, the two `-runbundles` lists are identical again. |
| `org.eclipse.fennec.mcp.inference.config` | Configurator JSON for the inference feature: `MCPToolProvider~inference` (20) and the `/mcp/inference` server with its own `auth.token` and `server.instructions`. It deliberately carries **no** `ModelAtlasPublisher` config: that PID is owned by `model.atlas.mcp.config` in the model.atlas project, which `inference.runtime` requires by identity. Two configs for one factory PID would activate two publishers, and `PostToModelAtlasTool`'s unary reference would bind an arbitrary one. Its properties come from `MODEL_ATLAS_*` / `MCP_ATLAS_PUBLISH_ALLOWLIST` (env, or system properties via `secrets.bndrun`). `runtime.json`'s bind host is `$[env:MCP_INFERENCE_HTTP_HOST;default=127.0.0.1]` — loopback locally, `0.0.0.0` in the docker image, which is also why a token is mandatory there: bound to a container interface, no caller is loopback any more and a tokenless endpoint answers 401 to everything. |
| `org.eclipse.fennec.mcp.service.tools.tests` | OSGi integration test bundle: an imported OpenAPI document surfaces as a callable MCP tool. Runs under `./gradlew testOSGi`. |
| `org.eclipse.fennec.mcp.http.component.tests` | OSGi integration test bundle for the HTTP endpoint: whiteboard servlet and filters accepted (not in `failedServletDTOs`), one registration publishing `MCPServer` + `MCPEndpoint`, a real MCP client doing `initialize` / `tools/list` / `tools/call` over an ephemeral port, the auth filter and `McpTokenVerifier` over the socket, dynamic tool changes on a live session, and the provider-cardinality gate. Runs under `./gradlew testOSGi`. |
| `org.eclipse.fennec.mcp.workspace.library` | bnd workspace library: centralizes Maven dependency coordinates and runtime requirements. |

### Key Design Patterns

- **OSGi Whiteboard Pattern**: MCPTool services are discovered and aggregated by MCPToolProvider; MCPToolProvider services are consumed by HttpMCPServerComponent. LDAP filters select specific services (`tools_target`, `toolProviders_target`).
- **Reactive execution**: All tool execution returns `Mono<CallToolResult>` via Project Reactor, with bounded-elastic scheduling and timeout management.
- **Template Method**: `AbstractHttpMCPServer` defines MCP server initialization; subclasses configure capabilities.
- **OSGi Configurator**: Factory configurations use tilde notation (`component~instance`), defined in `gogo.runtime.config/configs/configuration.json`.

### Adding a New MCP Tool

1. Create a DS `@Component` implementing `MCPTool` (or extending `AbstractMCPTool`)
2. Set service properties: `tool.name`, `tool.description`
3. Add an LDAP filter match in the Configurator JSON, in the `MCPToolProvider~` config for that concern — `~emfModel` / `~emfMetadata` in `emf.runtime.config`, `~inference` in `inference.config`, `~modelAtlas` in the model.atlas project
4. Bump that provider's `tools.cardinality.minimum` to match
5. See `docs/development-guide.md` for full walkthrough

### External Dependencies

- `io.modelcontextprotocol.sdk` (2.0.0) — MCP protocol SDK, server **and** client (the client half is used by the OSGi endpoint tests)
- `io.projectreactor:reactor-core` (3.7.0+) — Reactive streams
- Jackson 3.x (`tools.jackson.core`) — JSON serialization
- `org.eclipse.fennec.codec.*` — JSON schema and EMF codec
- Apache Felix Gogo Runtime — Shell command processor

### Forbidden Dependencies

No Eclipse Platform (`org.eclipse.core.*`, `org.eclipse.ui.*`), no Xtext, no Guava, no Apache Commons.

## Code Conventions

- **Java 21** features encouraged (sealed interfaces, records, enhanced switch)
- **EPL-2.0 license header** on all Java files (enforced by license CI check via Apache SkyWalking Eyes)
- Explicit imports only (no star imports, no fully-qualified class names in code)
- Package-private by default; only `public` for API surface
- `src-gen/` folders contain generated code — never hand-edit
- Source in `src/` directories, tests in `test/` directories within each module
- DS components use `@Component`, `@Designate` (metatype), `@Reference` annotations
- Configuration interfaces use OSGi metatype annotations with `@ObjectClassDefinition`

## Testing

- **JUnit 5** + Mockito + AssertJ; `reactor-test` (`StepVerifier`) where reactive timing matters
- `@Tag("perf")` for benchmarks (excluded from normal build, run via `perfTest` task)
- OSGi integration tests when DS wiring verification is needed — `service.tools.tests` and `http.component.tests`, both under `./gradlew testOSGi`
- An OSGi test project needing a workspace bundle only by identity in its `.bndrun` must declare `-dependson`, or a clean build resolves the runtime before that bundle is built
- The test runtimes blacklist `spifly.dynamic.framework.extension` in favour of `spifly.dynamic.bundle` + a current `org.objectweb.asm`, for the same reason the launch runtimes do: the extension's embedded ASM stops at class file V22 and its weaving hook then kills `felix.http.jetty12` on Java 23+. Without that swap every endpoint test is skipped on a modern JVM (`AbstractMCPServerTest` aborts them with the reason rather than reporting failures)
- `cardinality.minimum` in a Configurator JSON is written `"tools.cardinality.minimum:int"` — the `:int` is a Configurator type hint, so a `Dictionary` built by hand uses the plain key `tools.cardinality.minimum` with an `Integer`

## CI/CD

- **GitHub Actions**: six of the seven workflows are thin callers into the org-wide reusables in [`eclipse-fennec/.github`](https://github.com/eclipse-fennec/.github), SHA-pinned with the version tag as a trailing comment — change that CI logic there, not here. The **one exception** is `reusable-container.yml`, which is repo-local and does carry inline steps: there is no org-wide container reusable, and event.atlas set the same precedent.
  - `build.yml` (all branches except main/snapshot + PRs) → `reusable-verify`, with `verifyRunbundles` and `export.inference.runtime_docker` as `extra-gradle-tasks`: the first fails when the committed `-runbundles` have drifted from a fresh resolve (a model.atlas snapshot growing a bundle), the second when a named `-runbundle` cannot be found (a renamed or dropped one). Needs `gradle-parallel: false` — bnd resolve/export is not parallel-safe in this workspace. `snapshot.yml` and `release.yml` run `verifyRunbundles` ahead of the export in their release job for the same reason.
  - `snapshot.yml` (snapshot branch; also weekly and by hand, so the image picks up base image fixes) → `reusable-verify` → `reusable-release` (`do-release: false`) → `reusable-container` (`docker-label: snapshot`) + `reusable-docs`
  - `release.yml` (main branch) → the same chain with `do-release: true` (GPG-signed, deploys to Central Sonatype) and `docker-label: latest`
  - `docs.yml` (`workflow_dispatch` only) → `reusable-docs`; `dependency-review.yml` → `reusable-dependency-review`; `scorecard.yml` → `reusable-scorecard` (scan scopes sit on the calling job)
  - `reusable-verify` runs the license header check as the first gating job, then `./gradlew clean build testOSGi` on the Java 21 + 25 matrix and `./gradlew perfTest`. Secrets reach only `reusable-release` and `reusable-container`, via `secrets: inherit`.
- **Container images**: `reusable-container.yml` pushes to `docker.io/eclipsefennec/emf.osgi-mcp` and `ghcr.io/eclipse-fennec/emf.osgi-mcp` for `linux/amd64` + `linux/arm64/v8`. This repo can produce more than one runtime image, so **the variant lives in the tag**, not in the repository name: `emf.osgi-mcp:inference-snapshot` and `:inference-<bundle version>` (the way model.atlas tags `model.atlas:jena-snapshot`). Every path is derived from the `variant` input by naming convention — `docker/<variant>/`, `org.eclipse.fennec.mcp.<variant>.runtime`, `<variant>.runtime_docker.jar` — so a second image is one more caller job, not a second workflow. The jar is **not** rebuilt there: `reusable-release` exports it via `extra-gradle-tasks` and uploads it as the `release-jars` artifact, so the image embeds exactly the jar that was published to Maven. Inside the container job both jars are located **by file name** under the download directory, never by rebuilding the path they were uploaded from: `actions/upload-artifact` strips the least common ancestor of the paths it is given, so that layout depends on how many projects the caller happened to list (with a single project it flattens to `distributions/executable/<jar>`) and changes the moment a second variant is added. Requires the `DOCKER_USERNAME` / `DOCKER_API_TOKEN` secrets and `packages: write` on the calling workflow.
- **SonarCloud**: project key `eclipse-fennec_emf.osgi-mcp`
- Branch strategy: `main` -> release, `snapshot` -> snapshot deploy, other branches -> build only (verify, no publish)
