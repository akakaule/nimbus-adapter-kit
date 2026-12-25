# Changelog

## 0.2.0 (unreleased)

Fixes from a cross-model (Codex) review of 0.1.0, the template options it found missing, and the
move to NimBus 6.0.0.

- **NimBus 6.0.0** (was 5.15.1): template default and pin, `SessionIdleTimeout` 1 s default note,
  PII Reader guidance in pattern 25 and the review checklist, `--environment-setting` note in
  pattern 28, removed 6.0.0 APIs and unversioned `/api/*` routes in `eng/check-content.ps1`.
- **Valid `[Sensitive]` attributes on sample events.** Changed `Email` on `UpstreamAccountUpdated`
  and `ExternalSystemAccountUpdated` (and pattern 01) from `[Sensitive(Mode = MaskMode.PartialReveal)]`
  (constructing `EventJsonMasker` rejects `PartialReveal` properties with `Reveal <= 0`) to
  `[Sensitive]` (`MaskMode.Redact`), and added a `CatalogTests` guard using `EventJsonMasker`.
  Adapters generated from 0.1.0/0.2.0 until now: add `Reveal = <n>` or switch to `[Sensitive]`.
- **NimBus 5.15.1** (was 5.6.0); Release restores were stopped by NU1903 on `YamlDotNet` 18.1.0
  and `Microsoft.Bcl.Cryptography` 10.0.15.
- **NimBus 5.6.0** (was 4.2.0). The 4.2.0 pins no longer restored in Release: NuGet audit flags
  packages they bring in. The template now needs NimBus 4.3 or later.
- **Aspire 17.0.0** (was 13.5.4). The AppHost is a plain `Microsoft.NET.Sdk` project with the
  `Aspire.Hosting.AppHost` and `Aspire.Hosting.Dotnet` packages, and adds the adapter, provisioner
  and simulator with `AddDotnetProject`; Aspire 17 retires `Aspire.AppHost.Sdk` and `AddProject`.
- **Typed retry rules.** `AddExceptionRule<TException>` replaces the `"<full type name>:"` text
  keys, and the throttled exception implements `IRetryAfterHint`, so a retry never comes sooner
  than the server's Retry-After.
- **`Akaule.NimBus.ServiceDefaults`** replaces the template's own ServiceDefaults project.
- **`--InboxStore table`**: the inbox in Azure Table Storage (NimBus 5.5), with the storage
  account, the table and a table-scoped role in the Bicep, and the storage emulator locally.
- **Local stack.** The AppHost runs the NimBus Service Bus emulator, Resolver and WebApp from
  packages, so the audit trail and resubmit work locally without a Service Bus namespace.
  - Set `ConnectionStrings:servicebus` in user secrets to use a namespace of your own instead.
  - The emulator has no queues: with `--Ingress true` the ingress worker is off on the emulator
    (`Ingress:Enabled`).
  - The simulator now declares its HTTP endpoint, so the adapter reaches it through service
    discovery.
- **Template engine fix.** A conditional block no longer ends `TestDoubles.cs`: the .NET 11 SDK's
  template engine left a stray `#endif` there in adapters generated without ingress.
- **Patterns**: routing keys (`01`, preview in NimBus), choosing the inbox store (`05`), the
  three-argument `Handle` for Functions (`29`), typed rules and Retry-After (`20`, `21`).
- **Links**: the NimBus repo is `context-and-oss/NimBus`.

- **Licence**: MIT.
- **Template options**:
  - `--Ingress true`: thin change notification → re-read → publish with a deterministic MessageId,
    then complete. Dead-letter reason codes; queue in the provisioner and the Bicep; a simulator
    driver; tests.
  - `--Endpoint`: a custom endpoint (topic) name.
  - `--Contracts package`: the catalog from a shared platform package (with its feed mapped in
    NuGet.config, and no topology step in the adapter pipeline).
- **No personal data in failure texts.** NimBus records failure text in message history. Keep
  personal data and request or response bodies out of it. The WebApp scrubs sensitive values for
  readers without PII Reader. Failure texts now carry operation, method, path (no query), status
  and a sanitized vendor error code, but no response body.
- **Sanitized error codes.** A vendor error code is kept only if it looks like one (letters,
  digits, `_ . -`, at most 64 characters); free text is dropped.
- **Malformed successes.** A `200` that isn't the expected shape is Unavailable, never "not found"
  (template client and all three snippets).
- **Token failures.** A failure to get a token is classified as Unavailable, with distinct
  "transient" and "misconfigured" texts.
- **No-op writes are skipped.** The handler compares the current record with the mapped one. The
  snippets return the mapper's exact shape.
- **Key Vault.** The inbox connection string is read by the Container App at runtime through a
  Key Vault reference (*Key Vault Secrets User* for the adapter's identity), not passed through the
  deployment.
- **Packs**:
  - more facts tagged;
  - **[proven in production]** now means "seen in production code, docs or fix history";
  - the DMF settlement text no longer copies F&O's error text into the audit trail.
- **Skill and docs.** Patterns 20, 21 and 25, the review checklist and the playbooks are updated,
  and the commands are PowerShell-ready.

## 0.1.0

First version.

- **Skill `nimbus-adapter`** with the modes `new`, `flow` and `review`, plus the flow-decision and
  review checklists.
- **Pattern catalog**: 29 patterns plus anti-patterns, distilled from production adapters on the
  NimBus architecture and from the NimBus samples. Anonymized.
- **System packs** for Dataverse / Dynamics 365 CE, Business Central and Finance & Operations:
  - READMEs with tagged facts;
  - simulator specifications;
  - client snippets that compile inside the template's adapter.
- **Template `dotnet new nimbus-adapter`** (NimBus 4.2, .NET 10):
  - **Worker adapter**: typed failures (Throttled / Unavailable / Rejected), exception-type retry
    rules, a circuit breaker, a SQL inbox, a missing-reference policy and deferred replay.
  - **ServiceDefaults without hidden HttpClient retries.**
  - **Simulator**: fault injection plus an upstream driver.
  - **Local stack and deployment**:
    - provisioner;
    - Aspire AppHost;
    - Bicep for a Container App with managed identity and a KEDA scale rule;
    - an Azure DevOps pipeline with a test gate and dev/test/prod stages.
  - **51 tests**:
    - client classification and contract tests against the simulator;
    - retry rules and the circuit breaker;
    - handlers;
    - the pipeline on the in-memory transport;
    - catalog rules and architecture guards.
- **CI**: the template builds in place, every option combination instantiates, builds and tests,
  the snippets compile, content checks pass, and the anonymization and secret scans are clean.
