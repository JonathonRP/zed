# RP stable release authorization

`JonathonRP/zed` has one owner, so it cannot truthfully require approval from a
second GitHub account. RP stable releases instead separate merge, compatibility
evidence, and publication into auditable owner actions.

## Manual v1.33.0 product port

The source foundation is official `v1.33.0` at
`3b41dc26161f439597e42a189131869c46775d8c`. This port rebases the RP patch
series onto that exact upstream stable commit and integrates it with the
preceding `release/rp-stable` tip (`58bdd6bd42be6a51056be378028f9ebd1797d785`)
as first parent so `HEAD^{tree}` matches the rebased source tree byte-for-byte.

The ACP v2 adapter adopts upstream's `agent-client-protocol` `5.7.0` SDK APIs
(`v2::schema`, `v2::SentRequest`, `v2::SessionSetup.response`, and direct
`v2::schema::RequestId` handles) while preserving RP's native MCP setup
registration, response ordering, cancellation, session-ownership boundaries,
and Experimental Settings UI toggle. Document color inlay position and shape
settings adopt upstream's unified `BufferColors.colors` representation.

Windows system shell resolution (`crates/util/src/shell.rs`) is implemented
directly in `zed` without selecting any `WindowsApps` executable (resolving
non-WindowsApps PowerShell 7 -> non-WindowsApps `powershell.exe` on `PATH` ->
`%SystemRoot%\System32\WindowsPowerShell\v1.0\powershell.exe` ->
`%SystemRoot%\System32\cmd.exe`) so Copilot CLI / ACP external agents and
terminals do not rely on broken MSIX `WindowsApps\pwsh.exe` aliases.

## Manual v1.27.0 product port

The source foundation is official `v1.27.0` at
`c84af5b99cbc366d675064e52b23664a015b6e35`. This port integrates that exact
upstream commit additively after the existing manual-port request and
Experimental ACP v2 UI commits; it does not rewrite the pushed feature history.
The source-base metadata, app version and upstream ancestry must agree before
the normal PR compatibility check can succeed.

The ACP adapter adopts upstream's SDK 3.6 initialization outcome handling and
request-ID conversion while retaining RP's native MCP setup registration,
response ordering, cancellation and session-ownership boundaries. Native setup
and resume requests use the same checked v1-to-v2 request-ID conversion as the
upstream prepared-request path. ACP v2 remains an opt-in and explicitly
v1-only agents still use a fresh-process v1 fallback.

The user Settings Editor exposes **Experimental > External Agents > ACP v2**
without enabling generic staff overrides. It displays the effective flag value,
writes the existing `feature_flags["acp-beta"]` string override and resets only
that entry. Changes require new agent connections; they do not restart agents
or migrate active sessions.

The scoped stateless MCP 2026-07-28 project-file service, metadata RPC field
numbers, updater identity, calendar floor, packaging checks, authorization
records and release-control workflows remain RP behavior. Source compatibility
does not authorize publication, installation, copied-profile acceptance or
changes to the separate trusted automation control.

## Manual v1.26.2 product port

The next product foundation is exactly official `v1.26.2` at
`c4273271092b0287f7d181f616bd5171e0a2f70c`. It retains the v1.25.3 RP
behavior described below, including opt-in ACP v2, fresh-process v1 fallback,
the session-scoped read-only native MCP service, and replay location guards.
The earlier ACP backports are reconciled against their original upstream
snapshot so the v1.26.2 subagent ownership, submission state, and UI changes
remain intact rather than being replaced by the older backported copies.

The metadata RPC retains upstream's `canonicalize` field at tag 3 and RP's
`check_binary` at tag 4. Release workflows, provenance and authorization
verifiers, embedded-binary metadata diagnostics, multiline Windows build
metadata, and the exclusive installed-calendar floor remain unchanged.
The preceding v1.25.3 product merged normally at
`0f9a1e0d02d26b414f6584dbc7738f6749a66c83`, with the same tree as its tested
head `c147e5957e146c3b32b340bf33497ef90c15b478`. That actual release merge,
not the earlier candidate, is this port's integration first parent.
This source port does not authorize publication, installation, or
copied-profile acceptance.

## Manual v1.25.3 product port

The product foundation is exactly official `v1.25.3` at
`8dd255c3eafb5231056fe4e6f601cedd011f1c93`, not the moving latest release.
The RP updater, extension catalog, document-color controls, Windows identity,
and exact-source remote behavior are retained. The metadata RPC keeps
upstream's `canonicalize` field at tag 3 and adds RP's `check_binary` at tag 4;
both ends must come from the same product source.

The ACP runtime includes selected upstream backports through
`fae8a354829e56bf5615fedfa8cdfecb124550c4` (v2 selection), including the
retained-session-owner prerequisite `39323b8179`. Enable v2 for subsequent
connections with `"feature_flags": {"acp-beta": "on"}`; `"off"` selects v1.
This is an explicit opt-in to a draft protocol, not a change to the installed
profile. Negotiation uses the real v2 adapter and preserves fresh-process v1
fallback, prompt receipts, reported foreground state, replay, cancellation,
and session teardown.

ACP v2 and MCP 2026-07-28 are different protocols. A v2 agent that advertises
native MCP-over-ACP can receive the SDK-backed `zed-project-files` offering on
new and resumed sessions. Its read-only `read_text_file` tool uses Zed's
project buffers, including unsaved edits. The native binding supports
`server/discover`, `tools/list`, and `tools/call` with per-request MCP metadata
and no MCP `initialize` handshake. Inner MCP outcomes remain distinct from
outer ACP errors; cancellation and registration cleanup are request-scoped.
This is not a full MCP extension implementation: no write/terminal tools,
subscriptions, or interactive MRTR tools are offered. External MCP server
configuration can still be passed to capable agents via stdio/HTTP, but that
does not establish which MCP version those agents use. Zed's separate
`context_server` client remains on its existing initialize-based revisions
(latest `2025-11-25`), not stateless MCP 2026-07-28.

The curated source is a descendant of the pinned upstream commit. Its
integration commit has the exact previous release tip as first parent, the
curated source as second parent, and a tree byte-identical to that second
parent. The ordinary stable-sync workflow and release-authorization verifier
remain unchanged. Supplementary focused protocol tests are not owner
attestation and do not replace the ordinary compatibility check.

An installed schema-1-only RP updater needs a one-time installer bootstrap
before it can consume schema-2 manifests. A normal source-readiness merge does
not authorize publication, installation, or profile migration.

## Trust boundaries

The release workflow distinguishes two commits:

- The **control SHA** is the current `release/rp-stable` tip selected for
  `workflow_dispatch`. It supplies the workflow, verifier, and committed
  authorization records.
- The **product SHA** is the historical merge named by `release_sha`. It
  supplies the source and packaging scripts only after authorization succeeds.

The authorization job checks out the control SHA under `control/`, confirms it
is still the live release-branch tip, and executes the verifier from that path.
It does not replace that checkout with historical source. Later jobs start on
clean runners and check out the authorized product SHA explicitly.

Pushes to `release/rp-stable` perform only inexpensive PR/check provenance and
authorization-record validation. Metadata allocation, Windows/Linux builds,
assembly, and publication run only for a manual dispatch. A manual dispatch
with `publish_release=false` performs a complete non-publishing rebuild.
Release runs are never canceled by a newer run, avoiding interruption while an
immutable release is being created.

Windows packaging preserves all `ZED_RP_*` values across Visual Studio developer
shell initialization. That shell imports a line-oriented environment and can
otherwise truncate the JSON manifest and release notes to their first lines.
Before Cargo runs, packaging checks the restored identity and release-notes
SHA-256. Before copying the built client into the bundle, it runs
`zed.exe --verify-rp-release-metadata target/rp-release-metadata` to compare the
actual embedded manifest, source/version identity, and complete notes with the
generated files. This command exits without initializing the app, opening a
profile, or checking for updates.

Run the focused multiline environment and Rust `option_env!` regression with:

```powershell
pwsh -NoProfile -File script\test-rp-release-metadata.ps1
```

The Windows packaging identity check also runs this regression.

## Installed calendar floor

The product source pins an exclusive minimum calendar version in
`.github/rp-release-calendar.json`. Metadata generation requires this file and
allocates each new version above both its floor and all published calendar tags.
The floor is read from the exact product commit using `git show`, never from an
uncommitted working-tree file or a later control commit.
The floor is `20261028.1` because that calendar is already installed from the
unpublished 1.22 bootstrap. Publishing `20261028.1` again would not offer that
installation an update, even if the public release points to a new source.

Before final source validation, record the highest calendar version installed
from any unpublished build in `minimum_exclusive`. Raise it if a later build
was installed; never lower it or create reservation tags to stand in for
installation evidence. Revalidate the resulting immutable source normally.
An existing tag on the same source remains reusable only if its version exceeds
the floor; otherwise generation fails instead of rewriting that identity.
Allocation also fails if the UTC date predates a known calendar identity or the
next patch exceeds the client's 32-bit limit.

Both compatibility and production workflows use this policy through the same
metadata generator. Passing a compatibility build does not publish its calendar
or authorize a release. Do not install a new compatibility calendar after final
source validation without rechecking the public release's exclusive minimum.

## Required evidence

Every release target must be a unique merge on the first-parent history of
`release/rp-stable`. It must be a two-parent merge whose second parent is the
tested PR head, and the merge tree must be byte-identical to that head so base
changes cannot enter after testing. Its exact PR head must have a successful
`Validate RP stable compatibility` job from
`.github/workflows/rp_stable_sync.yml`. The workflow blob is pinned in the
authorization record; ordinary pushes also require the PR not to modify its own
validation workflow. Merge `5b0c427...` is the sole explicit bootstrap
exception because its first parent predates that workflow; it must match the
audited blob `dbdb8538...`. Later releases always require equality with the
first-parent workflow blob, even if their authorization record pins another
blob.

Publication additionally requires a source-keyed JSON record under
`.github/rp-release-authorizations/`. The record keeps the ordinary PR check
separate from copied-profile evidence and binds the owner's runtime/WSL result
to:

- the exact product merge and PR head;
- the copied-profile control commit and workflow blob;
- successful Actions run and job IDs;
- GitHub artifact IDs, names, sizes, and SHA-256 digests;
- the extracted metadata manifest hash and its product/upstream identities.

The verifier compares the record with live GitHub API data and downloads the
small metadata artifact. Missing, expired, renamed, or changed evidence fails
before a product checkout or build. The committed record remains an audit trail
after artifact expiry, but cannot authorize a new publish once live evidence is
unavailable.

The sole owner can ultimately change both code and authorization records.
Removing that residual risk requires a second principal or external signing
authority; self-review cannot provide dual control.

## Adding a future authorization

1. Run the normal PR compatibility job on the final product head.
2. Run copied-profile compatibility against that same immutable head.
3. Complete copied-profile runtime and WSL validation using those exact
   source-keyed artifacts.
4. Add a new authorization record in a later control-only PR. Record the
   workflow commit/blob, run/jobs, artifact digests, metadata hashes, product
   head, merge, upstream tag, and upstream commit.
5. Merge the control-only PR after its normal compatibility check. Its push
   validates provenance but does not build or publish.
6. Dispatch the release from the current `release/rp-stable` ref.

Changing the product PR head after either compatibility run invalidates the
evidence and requires retesting.

## Release `5b0c427ee3a4956527c652ff7ea4c156113be2b1`

Do not rerun failed push run `33935425725`; it contains the obsolete
independent-review gate. After the gate-fix PR is merged, optionally perform a
full dry run:

```sh
gh workflow run fork_stable_release.yml \
  --repo JonathonRP/zed \
  --ref release/rp-stable \
  -f release_sha=5b0c427ee3a4956527c652ff7ea4c156113be2b1 \
  -f validated_pr_head_sha=407ca4bc4ff66ee6f406d2e70fa8ce5976523c22 \
  -f publish_release=false
```

Inspect the authorization summary before changing the final input to
`publish_release=true`. It must report:

- a current control SHA distinct from historical product merge `5b0c427...`;
- PR #15 and ordinary compatibility run/job
  `33908384435` / `101138690327`;
- copied-profile run `33909407320`, control commit `f5a6fdb...`, and workflow
  blob `0d2da4e...`;
- tested head `407ca4bc...`;
- upstream tag `v1.18.0` at `49448afc...`.

After publication, verify the immutable RP tag resolves to `5b0c427...`, the
release manifest records the same product/upstream identity, and `SHA256SUMS`
covers every asset. The release workflow does not install packages, alter live
profiles or processes, or mutate rollback assets.
