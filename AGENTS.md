# Too Much Horror — local contributor and agent contract

Shared repository: Tyr-Development/Tyr-Development-Standards
Governance ref: main (resolve full SHA at session startup)
Profile: Minecraft

Resolve current shared main SHA at startup; read [shared AGENTS.md](https://github.com/Tyr-Development/Tyr-Development-Standards/blob/main/AGENTS.md) and applicable routes (including Minecraft profile) at that exact snapshot. Record the SHA. Recheck before mutations/build decisions, material scope changes and handoff; reload at a safe transaction boundary. Follow [adoption](https://github.com/Tyr-Development/Tyr-Development-Standards/blob/main/workflows/adoption.md). If unavailable stop affected mutations. Keep executable tooling and software/artifact pins immutable.

Resolve this repository's current main SHA and read its root AGENTS.md and applicable normative local routes at that snapshot even when developing elsewhere. General policy belongs upstream; branch-local instruction copies are non-authoritative. Correct stale copies during ordinary reconciliation. Intentional instruction changes require reviewed PRs to main. Recheck both main snapshots at safe boundaries; stop affected mutations if unavailable.

Read [repository settings](docs/repository-settings.md) for verified nonsecret settings; administrator reconciliation follows the shared contract. Never copy credentials or override live contradictions.

## Local contract

- TMH is an independent horror-first Minecraft modpack, not a Java module, not a fork of Too Much Magic or Too Much Tech. See [design](docs/DESIGN.md), [decisions](docs/DECISIONS.md), [prospect register](docs/MOD-PROSPECTS.md) and [work ledger](docs/WORK-LEDGER.md). Design hypotheses and prospects do not authorize implementation or installation.
- Platform remains undecided. Minecraft 1.20.1 Fabric is an investigation candidate, not a pin. Do not inherit sibling pack versions, mods, Paths, balances or build pipelines.
- Pack owns selection, configuration, balance and pack-specific data. Tyr-Horror, Creatures of the Night and Dreadlands remain distinct upstream products. Reusable functionality belongs in its owning module or Library when justified; consult the shared class catalog before creating new runtime capability.
- GitHub issues are the actionable work ledger; preserve approved decisions, research evidence, dependencies and QA obligations. Search live work before branching; one writer per scope, one PR per coherent change. Use shared status labels; where unavailable record exact status in the issue body until administrator reconciliation.
- Initial permanent branch: main. New permanent branches require owner decision. After initial empty-repository seed, use reviewed feature PRs; owner retains integration authority until explicit local delegation. No custom controller, native queue activation, inherited #103 delegation or automatic merge authority at bootstrap.
- Quick checks are proportionate static checks and future approved repository CI only. No actual CI is installed at bootstrap. Native protection and required checks must be verified before integration activation.
- Each complete assembly, full modded server boot, Prism package, client launch or release requires separate explicit owner authorization for the exact scope/run. No automated build/release dispatch, secret use, or rolling publication is enabled. Follow shared Minecraft QA levels and A/B/C evidence distinctions; source readiness is not gameplay acceptance.
- No destructive operations without exact owner authorization. Never force-push, manufacture evidence, or commit credentials, saves or private client settings.
- Original Tyr software follows the shared MIT default where rights permit; third-party assets/code retain their terms. Do not redistribute mods without verified rights.
- Product integration onboarding is a separate reviewed adoption using current shared installation contract, verified local settings and reviewed immutable tooling. The bootstrap does not grant activation, build, release or merge permissions.

Owner: Daniel / heatwaveqc. Repository timezone: America/Phoenix.
