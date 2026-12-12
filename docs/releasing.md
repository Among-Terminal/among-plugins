# Independent plugin packages

Plugin versions belong to each static `plugins/<id>/among-plugin.json`, not the
application or the historical Cargo package version. The current manifests prepare
`0.2.0`; preparation creates no Git tag or release. Change an individual
manifest's version when that plugin's release changes. The README is the single
human-readable catalogue; this guide intentionally does not maintain another list.

For current schema2 release assets, native preparation and publication of exact
approved bytes, use [the reusable workflow](author-release.md#publishing-approved-preparation-bytes).
The official producer commands below also retain the historical schema1 catalogue
format for artifact inspection; that catalogue is not an ordinary 0.2.x install input.

## Independent versions and snapshot releases

Every plugin has its own semantic version in `plugins/<id>/among-plugin.json`. Raise it
when that plugin changes or needs a new archive to replace a candidate-only package. A plugin changes
when its packaged content changes: the executable, the manifest apart from `version`,
or the attribution and dependency files in the package. Code in the shared `src/`
modules goes into every executable, so a change there changes every plugin that links
it. Compatibility with the application is not the plugin version: it is the `api`
major and minor the manifest declares.

A release is a snapshot of the whole repository:

- one immutable GitHub release with one `v*` tag;
- one `among-plugins.json` (schema 2) among its assets, listing exactly one version of
  every plugin;
- plugins with reusable stable archives keep their version. Each new archive
  has its own version.

The tag is only a label of the snapshot, not a plugin version. There are no per-plugin
tags such as `clock/v1.2.3`: the application reads the repository's latest release, whose
catalogue describes only that release, and the release workflows accept only tags of the
form `v[A-Za-z0-9._-]`.

An unchanged plugin from a stable release keeps its archive. Rebuilding it for a new tag would give
the same content but not the same archive (the package records the source commit in
`SOURCE.json`, and the catalogue names the tag's commit as the version's `revision`), and
the application treats the same version with another package digest or another revision
as a publisher inconsistency. Instead, the new catalogue carries the plugin's previous
entry over verbatim, with a `release` reference to the immutable release that holds its
files (see [Carrying unchanged plugins over](#carrying-unchanged-plugins-over)).

The application rejects stable catalogues that reference prereleases. When a
change requires another candidate, the planner raises the patch version of
each unchanged plugin whose files belong to the previous prerelease,
including beta versions. Only a release candidate can be promoted. The new
candidate ships those archives itself. For example, if RC1 shipped Clock
0.3.0 and RC2 changes only System status, RC2 ships Clock 0.3.1 too. A
reference to a stable archive stays intact. If a plugin already has its own
prerelease suffix, repackaging preserves it (`1.0.0-rc.1` becomes
`1.0.1-rc.1`). Repackaging alone cannot start
a release. The stable release still uses the tested candidate's exact bytes.

### Checking versions against the previous release

`among-tools changed-plugins` compares the plugins that were just packaged (the
`build.json` that `author-packages` writes, one per architecture) with the catalogue of
the previous release. It must be `author-packages`, because that is what a release
packages with; the output of the official `plugin-packages` has other members and would
differ from every release catalogue. The check fails when:

- a plugin's packaged content changed but its version did not;
- a plugin's version rose without a content change outside the candidate exception above;
- a plugin's version is lower than before, or is not a semantic version without build
  metadata.

New plugins pass, and a plugin missing from the build is reported and passes. A package
for an architecture that the previous release lacks counts as a change. Three kinds of
member are not content: `SOURCE.json` (names the commit), `THIRD_PARTY/RUST/native/`
(describes the runner's installed toolchain) and `among-plugin.json` (compared as parsed
data without `version`). Across three commits with unchanged plugin code, only these
members differed.

The previous release is the newest published release, a prerelease included, that has an
`among-plugins.json` asset; drafts are skipped. "Newest" is the latest `published_at`
(ties go to the larger release id), not the order GitHub lists them in, and all release
pages are read, 100 at a time, up to the empty one (a list longer than 20 pages is an error,
because the newest release could be beyond the cut). A prerelease counts because its bytes
are already out. When no release has a catalogue, every plugin counts as
new and the check passes. `checks.yml` runs it on every pull request, after packaging, and
further steps prove on the real build that unchanged content passes, that a changed
executable without a version raise fails, and that a version raise over unchanged content
fails with the reason `packaged content is unchanged`.

There are two modes. The default is strict: changed content must come with a raised
version. For a release, CI passes the tag printed by `previous-catalogue` as
`--previous-tag` so the checker can recognise the exact patch increment for
candidate-only archives. An ordinary pull request does not raise versions (they are raised together, once,
for every plugin that changed, in a release change), so `checks.yml` runs `--pending` for it:
changed content at the previous version passes, while a raise without a change or a lower
version still fails. The run is strict for a release change, which `checks.yml` recognises
by a branch `release/<label>`, a pull request titled `chore(release): ...`, or a push to the
default branch whose commit title starts that way. The recognition looks at names and
titles only; this check is the only thing the change adds, and it creates no tag or release.
A new plugin has nothing to be compared with, but its version must be a semantic version.

```sh
among-tools previous-catalogue Among-Terminal/among-plugins previous-catalogue.json
among-tools changed-plugins --pending previous-catalogue.json dist/author-amd64/build.json dist/author-arm64/build.json
among-tools changed-plugins previous-catalogue.json dist/author-amd64/build.json dist/author-arm64/build.json
```

When it fails because a version rose without a change or fell, revert the version.

### The release pull request

The release pull request raises the versions. It is opened by a command with the operator's
own credentials, so the ordinary required checks run on it (a pull request opened by the
workflow token would not start them). No bot opens pull requests.

1. On a clean `main` that equals `origin/main`, take the build records of that commit:
   the `plugin-version-builds-<arch>-<sha>` artifacts of its `Locked Rust source checks`
   run (`build.json` from `author-packages`, the packaging a release uses). Their
   `revision` must be the checked out commit; the tool refuses any other.
2. Run `among-tools plugin-release-pr . Among-Terminal/among-plugins [--rc N] [--dry-run]
   amd64/build.json arm64/build.json`. It fetches the previous release itself (so its tag
   and its catalogue come from the same release), prints the plan, and without `--dry-run`
   creates the branch `release/<label>`, raises the manifests, commits
   `chore(release): <label>`, pushes and opens the pull request. It refuses when the label
   is already a tag, locally or on the remote. If the commit or the push fails, it puts the
   working tree back on `main` and deletes the branch. Once the push has succeeded the branch
   is kept, locally and on origin (deleting the local copy would make a retry a
   non-fast-forward push); if only opening the pull request fails, the error says that the
   branch exists and gives the `gh pr create` call to continue with, or tells to delete the
   branch in both places and run the command again. `plugin-release-plan` prints the same plan as
   JSON and touches nothing.

How the plan is made:

- A plugin is changed when its packaged content differs from the previous release (the rules
  above); a new plugin is not bumped.
- The level comes from the Conventional Commit titles since the previous tag. For a plugin
  they are the commits scoped with its id and the commits whose scope names no plugin (shared
  code, no scope); a commit scoped to another plugin does not count. `feat` raises the minor
  version, `fix` and `perf` the patch version, and `!` before the colon or a line starting
  with `BREAKING CHANGE:` in the commit body the major version, but while the major version
  is zero a breaking change raises the minor one. The body footer counts only when it is in
  the commit message that lands on `main`; a squash commit takes it from the pull request
  description. A changed plugin without such a commit gets a patch. Other types (`docs`,
  `test`, `ci`, `build`, `refactor`, `chore`) do not count.
- The snapshot label is the previous tag raised by the largest level among the changed plugins.
  The first release is `v0.2.0`. If the previous tag is a candidate, the label stays and only
  `--rc` moves the candidate number. `--rc N` appends `-rc.N`.

Merging the pull request is the owner's decision. The `Snapshot tag` workflow then runs after
the `Locked Rust source checks` of the merge commit have passed, and only for a push to `main`
whose title is `chore(release): ...`. The commit title is not trusted. The verifying tool is
built from the parent of the release commit, never from the commit it judges. Before the
workflow creates anything it checks, with `snapshot-verify`:

- the commit changes nothing but plugin manifests, and each manifest differs from its
  parent's only in `version` (parsed JSON of both, compared without `version`, so layout and key
  order do not count and any other key or value does);
- the build records are those of this very commit, built by the checks run that just passed;
- the strict version check passes against the previous release as it is now: every changed
  plugin carries a raised version, only candidate repackaging can raise a version without a change;
- each raised version equals the bump the commits since the previous release call for (the
  plan computes it again from the old version and the commits, and refuses any other), and the
  label in the title is the next label computed from them.

The previous release is the last stable release for a stable label and the newest release of
any kind for a candidate label (see below).

Only then it creates the single tag `v<label>` on the commit, with the workflow token. An
existing tag at the same commit is confirmed, a tag anywhere else fails the run, and a tag is
never moved. A tag created this way starts no `push` workflow, and this workflow starts none:
the preparation and the publication stay manual runs of `Official plugin candidate` on the
tag. (The workflow does not dispatch it: the owner decides when a snapshot is prepared and
published.) If another release is published between the checks and the tag job, the
check against "the previous release as it is now" fails and no tag is made; the release pull
request is then rebuilt on the new state.

### Carrying unchanged plugins over

Only stable archives are reusable. In a run
for a release tag the release workflow fetches the previous release with `previous-release`
(a catalogue and a record of the release) and passes it to `author-catalogue --previous`:

- a plugin whose version and packaged content equal the previous stable archive's is left out of
  the assets, and its catalogue entry is the previous entry, verbatim, with
  `"release": {"id": <numeric release id>, "tag": "<tag>"}` naming the immutable release that
  holds its files; an entry that already carries a reference keeps it;
- the command fails when the previous release is a draft or not immutable, when an unchanged
  plugin has no entry in the previous catalogue, when content and version disagree, and when
  nothing changed at all;
- the asset inventory lists only what is uploaded, so `verify-release` needs no change;
  `prepared-inventory` accepts a carried entry without its package, refuses one whose package
  is also shipped, and refuses a release that ships no plugin of its own;
- `verify-references` then checks that every carried entry equals the previous catalogue's
  entry apart from the reference, that the reference is the previous entry's own or the
  previous release, and that every referenced release is published, immutable and explicitly stable. The
  publish job runs it again against the previous release as it is at publication time, so
  a prepared candidate whose predecessor changed is refused.

A check run on a pull request (not for a release tag) catalogues every plugin, so that it
passes when nothing changed.

### The first release

The first release of the repository (`v0.2.0`) has no previous release with a catalogue, and
its manifests already say `0.2.0`, so there is nothing to raise and no `chore(release):`
commit. Everything else about it is the same: all plugins are new, none is carried over, and
the stable release is made from a candidate's bytes (see below). Only the commit rule differs:

- for the first release, and only for it, the commit of the candidate may be any commit that
  is an ancestor of `main` and has a successful push run of `Locked Rust source checks` on
  `main`;
- every other release keeps the rule that its commit is titled `chore(release): <tag>`. A
  second candidate of the first label is not the first release, because the first candidate
  already is a release with a catalogue, and neither is any candidate while another
  `v0.2.0-rc.*` tag exists, so deleting a release cannot reopen the exemption.

`among-tools first-release Among-Terminal/among-plugins <commit>` checks that no release with
a catalogue exists, that no `v0.2.0-rc.*` tag and not `v0.2.0` exists, that the commit is an
ancestor of `main` (its merge base with `main` is the commit) and that the checks passed on it,
and prints the steps. It creates nothing. The steps are:

1. The owner creates the tag `v0.2.0-rc.1` at that commit (the command prints the `gh api` call).
   This is a tag, so it needs the owner's separate decision.
2. `Official plugin candidate` runs on the tag with `publish` off; the bytes are inspected and
   the owner approves the exact tag, commit and bytes.
3. The same workflow publishes the approved bytes with `prerelease` and the prepared inputs.
4. For the stable release, `promote-candidate` and the steps below apply; for this first
   release `promote-candidate` and `verify-candidate` accept the commit described above.

### Release candidates and the stable release made from one

A candidate is a prerelease of the same repository with a tag `v<label>-rc.N`. Plugin
manifests keep the versions they will have in the stable release; the candidate suffix is
only in the tag.

Which release is "the previous release" depends on the tag being prepared:

- a candidate (`-rc.N`, a hyphen in the tag) is compared with the newest published release of
  any kind. The next candidate carries only stable references and repackages
  any unchanged files owned by the earlier prerelease;
- a stable tag (no hyphen) is compared with the last stable release. Candidates are never its
  predecessor: a candidate is the stable release in advance, and compared with it nothing would
  have changed.

1. Open the release pull request with `--rc N`, so its title is
   `chore(release): v<label>-rc.N`, and let the owner merge it. The `Snapshot tag` workflow
   creates the tag `v<label>-rc.N` on the merge commit.
2. Run `Official plugin candidate` on that tag with `publish` off. It prepares and inspects
   the bytes (see [author-release.md](author-release.md#publishing-approved-preparation-bytes)).
3. After the owner approves the exact tag, commit and prepared bytes, the owner runs the
   workflow with `publish`, `prerelease` and the approved run, artifact and checksum
   inputs. The release is a prerelease, so the application's latest lookup ignores it.
4. Install it with the application's development mode (`--plugin-development`, "Use
   latest prerelease" for the repository).

Every release, a candidate included, gets a description written for people by
`among-tools release-notes` from the release's own inventory and catalogue (see
[author-release.md](author-release.md#commands)). A candidate says plainly that it is for
testing. The machine binding that the release checks compare stays in the description
unchanged, alone on a line inside an HTML comment at its end, which GitHub does not render.

A fix after a candidate changes a plugin, and the candidate is then the previous release for
the next candidate, so the next release pull request raises that plugin's version; make
another candidate (`--rc N+1`).

#### The stable release from a candidate: same commit, same bytes

The application installs a candidate in development mode and offers the stable release of the
same version as an update only if the manifest digest, the package digest and the commit the
tag resolves to are the installed ones; anything else is refused as a publisher
inconsistency. So the stable release is not built again and has no release pull request: it is
the approved candidate bytes published under the stable tag, which sits on the candidate's
commit. Packages record the commit in `SOURCE.json`, so a new build would differ.

Because of that, a stable label for which a release candidate tag exists (`v<label>-rc.*`)
cannot be released anew. `plugin-release-pr`, `plugin-release-plan`, `snapshot-verify`, the
preparation run and the publication run all refuse it, naming `promote-candidate`; the
publication run accepts a stable tag with candidates only with `candidate-tag` naming one of
them (`check-stable-release`). Whether a tag exists is read from the list of matching refs, an
empty list meaning "no", never from the text of an error.

1. `among-tools promote-candidate Among-Terminal/among-plugins v<label>-rc.N` checks that the
   candidate is a published immutable prerelease, that its tag still resolves to the commit
   in its release binding, that this commit is the release commit titled
   `chore(release): v<label>-rc.N` (for the first release: an ancestor of `main`, see above)
   and that a successful push run of the checks exists for it on `main` (the run that verified
   it), that the stable tag does not exist yet, and lists the
   unexpired preparation artifacts of that commit. It creates nothing and prints the steps.
2. The owner creates the tag `v<label>` at that commit (the command prints the `gh api` call).
   No workflow creates it.
3. The owner runs `Official plugin candidate` on `v<label>` with `publish`, no `prerelease`,
   the candidate's approved `prepared-sha256sums`, the preparation run and artifact, and
   `candidate-tag=v<label>-rc.N`. The release workflow then publishes those bytes and, before
   it uploads anything, `verify-candidate` requires that the candidate has the same commit in
   its binding and exactly the same assets (names, sizes, SHA-256) as the prepared stable
   release, that the candidate's tag still points at that commit and that the commit is its
   verified release commit. The stable catalogue is the candidate's catalogue, carried entries
   included, so it is not compared with a previous release again; `verify-references` checks
   that every release it points at is still published and immutable.

Publishing the stable release from the candidate's bytes needs the candidate's preparation
artifact, which is kept for 30 days (see the retention in `plugin-release.yml`). If it has
expired, `promote-candidate` says so and the stable release cannot be made from the
candidate's bytes this way: the options are a new candidate and a new approval, or a stable
release with other bytes, which the application will refuse to treat as the candidate's update.
Future work, not done here: rebuild the publication inventory from the candidate's published
assets (they are immutable and their digests are known), which would remove the 30-day limit.
Other short lifetimes: the build records that
`plugin-release-pr` reads (`plugin-version-builds-*`) are kept for 14 days, so a release pull
request is made from a `main` run that is not older than that.

Publishing and the owner's approval are separate steps that no pull request and no workflow
here performs; the only tag a workflow creates is the snapshot tag, after the owner has
merged a release pull request and the commit has been verified again.

#### Release 0.2.0 only

The workflow file of a tag is the one that runs, and `v0.2.0-rc.1` was tagged before the
description for people existed: its `official-plugin-release.yml` pins an older release
workflow. The stable `v0.2.0` is made on the candidate's commit, so it runs that same old
file, and its description is only the binding line. This is a one-time step after that
publication; later releases run the current file and need none of it.

1. Publish `v0.2.0` from the candidate as described above and check it.
2. Replace only the description of the release, nothing else:
   ```sh
   gh api repos/Among-Terminal/among-plugins/releases/tags/v0.2.0 > release.json
   jq -r .body release.json | grep '^among-release-binding: ' > binding   # exactly one line
   # The candidate's preparation artifact holds inventory.json; the stable tag replaces its tag.
   jq '.tag = "v0.2.0"' inventory.json > inventory-stable.json
   among-tools release-notes Among-Terminal/among-plugins inventory-stable.json \
     <downloaded>/among-plugins.json binding stable <preparation-run-id> notes.md
   gh release edit v0.2.0 --repo Among-Terminal/among-plugins --notes-file notes.md
   ```
   Never pass assets, tag, title or the prerelease flag to `gh release edit`.
3. Check that nothing but the description changed: fetch the release again and run
   `among-tools verify-release stable published release.json inventory-stable.json binding latest.json`
   (`latest.json` is `gh api repos/Among-Terminal/among-plugins/releases/latest`); the binding must be
   the unchanged line, the tag must still resolve to the same commit and the asset digests must be
   the same as before. GitHub accepted the same body-only edit of the immutable `v0.2.0-rc.1`.

The candidate's preparation artifact is kept for 30 days; if it has expired, rebuild
`inventory.json` from `SHA256SUMS` and the asset sizes of the published release.

## Native preparation

Use Rust 1.98.1 with its matching `rust-docs`/`rust-src` components, binutils
(`readelf`), glibc `ldd`, Git and Cargo on the actual
amd64/arm64 architecture. No host checkout, GTK, emulator or cross-built binary is
used. Run quality gates in a clean container or the native CI runners:

```sh
rustup component add --toolchain 1.98.1 rust-docs rust-src
cargo +1.98.1 fmt --all --check
cargo +1.98.1 clippy --locked --all-targets -- -D warnings
cargo +1.98.1 build --locked --example managed-status --example managed-pages
cargo +1.98.1 test --locked --all-targets
cargo +1.98.1 build --locked --release --bins
cargo +1.98.1 fmt --manifest-path tools/among-tools/Cargo.toml --all --check
cargo +1.98.1 clippy --manifest-path tools/among-tools/Cargo.toml --locked --all-targets -- -D warnings
cargo +1.98.1 test --manifest-path tools/among-tools/Cargo.toml --locked --all-targets
cargo +1.98.1 build --manifest-path tools/among-tools/Cargo.toml --locked
mkdir dist
cargo +1.98.1 vendor --locked --versioned-dirs --sync tools/among-tools/Cargo.toml vendor > dist/vendor-config.toml
tools/among-tools/target/debug/among-tools plugin-packages "$PWD" "$PWD/target/release" "$PWD/vendor" "$PWD/dist/native"
```

The tool refuses dirty source and existing output directories. Each independent
tar.gz contains its exact shared manifest, one declared executable, original
attribution, dependency licensing texts/metadata and a source receipt. It emits
regular USTAR members only, fixed modes/owners/timestamps, a gzip trailer and
complete member sizes/digests. No installer, hook, runtime build or auto-enable
operation is packaged. Source delivery contains tracked project files plus the
complete versioned Cargo vendor tree and offline source-replacement configuration.
Source collection admits each file against running 32,768-file/256-MiB limits
before reading/retaining it, and bounds directory traversal to 65,536 entries.
Dependency text collection includes README/notice/copyright/license files; this
is material for legal review, not a claim that metadata alone proves compliance.

`build.json` producer schema2 records the exact source, platform, archive digest/member inventory,
GLIBC symbol-version floor measured by `readelf`, and actual DT_NEEDED libraries.
Unmodeled libraries, RPATH/RUNPATH, wrong ELF machine/interpreter, absent symbol
floors and missing native libraries refuse packaging. The baseline compiler
target is used, not `target-cpu=native`. This checks ABI/runtime consistency, not
every CPU extension, minimum kernel, distribution certification or reproducibility.
glibc, libgcc and timezone data are supplied by the target system. No external
command grants or notification authority are declared by these status plugins.

The historical official catalogue and plugin manifests use schema1. Producer schema2
additionally requires the actual native builder's Rust release/commit/host,
compiler hash, installed component manifests and runtime rlib digests. Packaging
refuses absent/changed licence files, missing std/core/alloc/compiler-builtins
inputs or mismatched compiler/native host. Native inspection rereads those inputs
and compares its receipt; inspection of another architecture never executes it.
Empty, whitespace-only or non-UTF-8 attribution/component texts refuse both
collection and package verification, including a self-consistent empty hash.

`THIRD_PARTY/RUST` retains the actual standard-library copyright report, Rust
MIT/Apache texts, rust-src licence files, compiler-builtins/libm/libunwind terms
and source commit. The Fuchsia mutex source notice is retained conservatively
even though Linux GNU does not select that target. The runtime report and source
notices are separate from the application Cargo graph and are not replaced by
unicode-ident's notices. Common notices enter the shared source archive too;
machine-specific component/compiler receipts remain in each native package.
The two source archives must still agree. This is a conservative attribution
superset, not a per-function linker proof, compiler redistribution, independent
toolchain authentication or a claim to redistribute target OS libraries.

Package inspection reopens the archives, checks complete members/hashes/modes and
manifest agreement, then runs each extracted executable through real managed
admission/shutdown on its native architecture. The retained `checks-*` files are
inspection evidence, not extra package members. Full status/lifecycle/host UI
acceptance remains separate; handshake success does not establish installation.

CI retains native outputs under source-SHA-labelled artifacts and also builds
the delivered source offline with an empty Cargo home. CI artifacts are temporary
preparation inputs, not installable GitHub Release assets. Do not advertise an
installation catalogue until real published asset identities are bound.
Failed jobs also retain any partial package/inspection files; those artifacts are
diagnostics, never accepted build inputs merely because they were uploaded.

## Historical schema1 catalogue inspection

This records the original publication procedure. It does not authorize changing
historical releases or publishing a new schema1 installation catalogue. New
schema2 publication follows the exact-byte preparation procedure linked above.

1. Obtain the distinct plugin tag/publication approval. Record the exact tag and
   reviewed source SHA; require current native CI and independent review. Preparing
   the application RC is not permission for a stable plugin/application release.
2. Download both exact-source native artifacts. Verify their checksums, independent
   manifests and source archives. The source archives must have identical digests.
   Preserve their native `build.json` records in separate amd64/arm64 directories.
3. After approval, create the exact tag at that source and a new GitHub Release.
   Upload the six independent package archives and one complete source archive.
   Do not replace historical release assets. Draft and published metadata have
   different availability; a locally generated draft catalogue is not publicly
   installable. Keep ordinary users' install/grants/enable actions explicit.
4. At the same clean source SHA, with `gh` authenticated if inspecting a draft:

   ```sh
   tools/among-tools/target/debug/among-tools plugin-catalogue "$PWD" /path/to/amd64 /path/to/arm64 RELEASE_ID "$PWD/dist/catalogue"
   ```

   `RELEASE_ID` is an actual numeric GitHub release ID, not a version or `latest`.
   The tool queries the pinned numeric repository/publisher, reads its real
   `tag_name`, resolves the exact tag reference (including bounded annotations),
   and requires the resulting commit to match both build records. Required assets
   must have unique names/IDs and matching actual GitHub size/SHA256/upload state.
   It repeats release and complete tag-chain inspection before writing output.
   Recorded draft/prerelease state must remain unchanged; the receipt uses the
   confirmed state. Output above the host's 1-MiB catalogue limit is refused before
   creating the output directory.
   No release/asset IDs, missing platforms or empty success are invented. Observed
   consistency is not independent publisher authentication or protection from tag
   movement after inspection.
5. Publish the approved candidate, re-inspect its public metadata and submit the
   generated `among-plugins.json` at repository root through a reviewed PR. That
   catalogue commit is intentionally distinct from its release-source revision.
   Preserve `release-binding.json` and exact public asset evidence. Obtain current
   host-parser, install/review/enable/output/update/disable/uninstall acceptance
   on both architectures before closing the full distribution task.

The catalogue generator is read-only toward GitHub. It cannot create, upload,
publish, mutate tags, install plugins, grant permissions or enable processes.

## Default branch protection

The ruleset of the default branch is kept in
[`.github/rulesets/main.json`](../.github/rulesets/main.json) so that a change to it
is reviewed like code. The file is the intended state; GitHub holds the active copy.

- Pull requests merge by squash only, so the pull request title becomes the commit
  subject. The `pr-title` check rejects a title that is not a Conventional Commit
  (`feat`, `fix`, `docs`, `test`, `ci`, `build`, `perf`, `refactor`, `chore`, an
  optional `(scope)`, and `!` before the colon for a breaking change).
- Every required check is a job that runs on every pull request. `checks.yml` has no
  path filter, so a documentation-only pull request runs and passes the same jobs.
  Do not require a check that a path filter, an `if:` condition or a fork can skip:
  a check that never reports leaves the pull request pending forever. For the same
  reason the jobs of the nested `release-workflow-check` call are not required; they
  are skipped outside `Among-Terminal/among-plugins`. The job `workflow-scripts` runs on
  every pull request but only exists on a branch once the pull request that adds it is
  merged, so it joins the required checks after that merge, in the order given below.
- The up-to-date requirement (`strict_required_status_checks_policy`) is off, so
  parallel pull requests do not force each other to rebase.
- Required check names are the exact job names, including the matrix values. Renaming
  a job or changing a matrix key of `native`, `packager-regression` or `author-packages`
  therefore also changes the ruleset in the same pull request.

Applying the file is an owner action. `pr-title` must be added last: a pull request that
was opened before the `pr-title` workflow reached the default branch never reports that
check, so requiring it earlier would leave those pull requests pending forever. The order
is:

1. Merge the pull request that adds the `pr-title` workflow.
2. Send a new event to every open pull request (push a commit, or close and reopen it), so
   that each one reports `pr-title`.
3. Only then put `pr-title` into the live ruleset, by applying the file.

```sh
gh api -X PUT repos/Among-Terminal/among-plugins/rulesets/25731537 --input .github/rulesets/main.json
gh api repos/Among-Terminal/among-plugins/rulesets/25731537 |
  jq -S '{name,target,enforcement,conditions,bypass_actors,rules}' |
  diff - <(jq -S . .github/rulesets/main.json) && echo "ruleset matches the file"
```

To revert a ruleset change, apply the previous version of the file from Git history in the
same way (`git show <commit>:.github/rulesets/main.json | gh api -X PUT ... --input -`). Do
not edit the live ruleset by hand: the file is the record, and a hand edit leaves it wrong.

Release tags are protected by a separate ruleset,
[`.github/rulesets/tags.json`](../.github/rulesets/tags.json): tags matching `v*` cannot be
updated (moved) or deleted, so a published release keeps pointing at the commit its
catalogue names. Creating a tag stays allowed. It is created once with
`gh api -X POST repos/Among-Terminal/among-plugins/rulesets --input .github/rulesets/tags.json`
and is not applied by this change.
