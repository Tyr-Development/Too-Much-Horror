# QA and integration

Follow the shared Minecraft and QA contracts linked from AGENTS.md. Use evidence-appropriate levels: repository CI, module CI, integration preflight, assembly, server boot smoke, launcher QA package, client launch smoke and gameplay acceptance. A = offline/source/log/compile; B = verified game commands with expected results and cleanup; C = manual gameplay/UI/multiplayer.

The bootstrap is documentation only: no pack manifest, frozen mod artifacts, executable CI, launcher, build, server/client smoke, QA package or publication configured. Do not report a green check that has not run.

Once the owner selects a platform and approved roster, propose immutable inputs, minimal lightweight CI and exact test acceptance. Read current Standards and verify settings before adoption; use the Packwiz profile if Packwiz is chosen. Do not run full assembly, server/client launch, Prism packaging or release without explicit exact-run owner authorization. Do not create scheduled builds or rolling download channels absent approval. Record actual results and outstanding A/B/C cases in the relevant issue.
