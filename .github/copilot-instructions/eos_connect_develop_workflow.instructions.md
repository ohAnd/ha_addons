---
applyTo: "**/eos_connect* **"
---

# EOS Connect Release Preparation Workflows

This document defines two complementary workflows:

1. **DEVELOP WORKFLOW** — Frequent integration of upstream develop branch changes (eos_connect_develop/)
2. **PRODUCTIVE/RELEASE WORKFLOW** — Infrequent main branch releases to production (eos_connect/)

---

## WORKFLOW 1: DEVELOP (eos_connect_develop) — Frequent Integration

### Purpose

Regularly sync wrapper with `EOS_connect` develop branch changes. This is a lightweight, frequent operation.

### Trigger Phrases

When the user says any of the following, **IMMEDIATELY** execute the full workflow without asking for confirmation:

- "prepare to commit for eos connect develop"
- "prepare for eos connect develop commit"
- "eos connect develop commit prep"
- "bump eos connect develop version"
- "prepare eos connect develop"
- "new ride" (casual trigger for next cycle)

### Agent Rules (MANDATORY)

- NEVER perform `git commit` or `git push` without explicit human confirmation.
- The exact confirmation phrase required is: `approve eos commit`
- The agent MUST show: proposed commit message, extracted version number, list of non-[AUTO] commits used
- The agent MUST NOT accept other phrasing (e.g., "looks good", "proceed")
- The agent MAY stage changes (`git add`) but MUST NOT commit until receiving exact confirmation phrase
- If any step fails, abort and report failure; do NOT retry automatically

### Workflow Steps

#### Step 1: Sync the Submodule

- Navigate to `./eos_connect_develop/src`
- Run: `git pull origin develop`

#### Step 2: Extract Version Information

- Get latest commits from submodule
- Find latest `[AUTO]` commit (format: "Update version to X.X.X.XXX-develop")
- Extract version number: MAJOR.MINOR.PATCH.BUILD (e.g., 0.2.33.278)

#### Step 3: Update config.yaml

- Update version field: remove "-develop" suffix (0.2.33.278-develop → 0.2.33.278)

#### Step 4: Update CHANGELOG.md

- Add entry at TOP of `eos_connect_develop\CHANGELOG.md`
- Format: `**Version X.X.X.XXX** published on YYYY-MM-DD`
- For EACH non-[AUTO] commit since last wrapper commit:
  - Add ONE bullet, written from the user's point of view (see LENGTH & PERSPECTIVE below)
  - Preserve GitHub issue links: `[#XXX](https://github.com/ohAnd/EOS_connect/issues/XXX)`
  - Mark experimental features clearly ("EXPERIMENTAL", "Status: experimental")
  - Skip [AUTO] commits

##### DELIVERED VERSIONS ARE NEVER FOLDED TOGETHER (MANDATORY)

- The wrap baseline is ALWAYS determined from the wrapper's own git history
  (`git log -- eos_connect_develop/src` in the wrapper repo), never from memory,
  a session summary, or "staged but maybe uncommitted" assumptions. A version
  that has a wrapper commit is DELIVERED, whether or not it was committed in this
  session.
- Each delivered wrapper version keeps its OWN changelog entry, forever. When new
  upstream content arrives after a delivered version, the new entry contains only
  the commits since that version's submodule pin.
- Folding is allowed ONLY for versions that were never committed to the wrapper:
  if upstream adds `[AUTO]` bumps (or even non-[AUTO] commits) while a prepared
  version is still uncommitted, that entry may be re-titled to the new version
  and extended. Precedent: the 0.3.44.434 cycle.
- Before writing the changelog, verify with `git log --oneline -3` that the top
  entry in CHANGELOG.md still matches the wrapper's last commit. If a prepared
  entry was already committed and is now missing from the working tree, restore
  it VERBATIM from `git show <commit>:eos_connect_develop/CHANGELOG.md` instead
  of rewriting it.

##### LENGTH & PERSPECTIVE (MANDATORY)

The changelog is read by add-on users, not by developers of EOS_connect.

- **Hard budget: a whole version entry is at most ~25 lines.** A single bullet is a
  bold headline plus **1-3 sentences**. If it needs more, it is being written from the
  code's point of view, not the user's — cut it down.
- Write **symptom then result**: what the user saw or could not do before, and what
  happens now. Not how it was fixed.
- **Do NOT include**: file or module names, function/method/class names, HTTP endpoints,
  internal variables, HTTP status codes, refactoring notes, test/CI changes, docs-only
  changes, or an explanation of the root cause in code terms.
- **DO include** (only when it applies): configuration keys the user sets, units and
  defaults, `ACTION REQUIRED` steps, and what a user must monitor for an EXPERIMENTAL
  feature.
- Sub-bullets are for **user-facing consequences only** — a setting to change, a
  behaviour to be aware of, the PR/issue link. Not a list of the sub-commits.
- A large squashed PR gets **one entry** summarising its user-visible outcome, plus at
  most a couple of sub-bullets for separately noticeable effects. Never one bullet per
  sub-commit.
- If a commit changed nothing a user can notice (tests, CI, refactors, internal docs),
  **leave it out of the CHANGELOG entirely** — it is still listed in the commit-message
  summary and in the audit list shown for approval.

##### CONTRIBUTOR ATTRIBUTION (MANDATORY)

Every PR in the wrapped range that was NOT authored by `ohAnd` gets a visible
"Thanks" credit on its CHANGELOG bullet. This was missed for PRs #424, #425 and #426
in 0.3.44.439 — do not let it happen again. Merge commits hide the real author, so
commit titles alone are NOT enough; check authorship explicitly:

```bash
# 1. Commit authors in the range (merge commits show the maintainer — not sufficient)
cd eos_connect_develop/src
git log <LAST_WRAPPER_SUBMODULE_SHA>..<NEW_SUBMODULE_SHA> --format='%h %an <%ae> %s'

# 2. Human co-authors from commit trailers (skip bots/AI such as Copilot, Claude, ...)
git log <LAST_WRAPPER_SUBMODULE_SHA>..<NEW_SUBMODULE_SHA> --format='%b' \
  | grep -iE '^co-authored-by:' | sort -u

# 3. PR authors — the reliable source (repo owner = ohAnd; skip anything with no owner)
for pr in <PR_NUMBERS>; do
  curl -s "https://api.github.com/repos/ohAnd/EOS_connect/pulls/$pr" \
    | python3 -c "import sys,json;p=json.load(sys.stdin);print(p['number'],p['user']['login'])"
done
```

Attribution rules:

- A PR authored by anyone other than `ohAnd` → add a sub-bullet or suffix on its
  bullet: `Thanks for the contribution to @<login> - see [PR #N](…)` (existing
  history uses both this phrasing and `Reported by @<login>`; either is fine).
- A human `Co-Authored-By:` trailer on a commit inside a maintainer-authored PR →
  credit that person too.
- AI co-author trailers (Copilot, Claude, etc.) are never changelog credits.
- Report the full contributor list in the audit block shown for `approve eos commit`.
- Credit belongs to the person, not the fork branch: a PR from `ohAnd/fix/…` that
  was pushed by a contributor still credits the contributor — check the PR author,
  not the branch prefix.

#### Step 5: Stage Changes & Show Proposed Commit

- Stage: `config.yaml`, `CHANGELOG.md`, `src` submodule
- Show proposed commit message (format: `eos_connect_develop: bump version to X.X.X.XXX; update changelog with [key features]`)
- Wait for: `approve eos commit` confirmation

#### Format Example:

```markdown
**Version 0.2.33.278** published on 2026-03-31

- **NEW EXPERIMENTAL FEATURE: Feed-in Price in Battery Optimization**
  Added `battery.battery_price_include_feedin` (default: OFF) to factor your feed-in tariff as an "opportunity cost"
  Fixes [PR #234](https://github.com/ohAnd/EOS_connect/pull/234)

- **FIX: A fresh install can now be set up**
  The setup wizard could not be completed on a first boot — the final save was always
  rejected and nothing was ever stored. Setup now works end to end.
  - It starts on the built-in PV forecast, so a first run finishes without entering
    coordinates. That forecast is demo data — replace it with your own PV source
  - See [PR #290](https://github.com/ohAnd/EOS_connect/pull/290)
```

#### Counter-Example (DO NOT WRITE THIS):

```markdown
- **FIX: Saving the configuration wrote values it then refused**
  `PUT /api/config/` answered an unmet dependency with "cannot save" but had already
  written every value in the request... The check ran late because installations arrive
  as indexed keys and only become a list once the merger rebuilds; the count is now
  derived from the request directly.
```

Endpoint names, internal data flow, and the code-level cause. The user only needs:
"a fresh install could not save its configuration; it now can" — which is already
covered by the fresh-install bullet above, so this gets no bullet of its own.

---

## WORKFLOW 2: PRODUCTIVE/RELEASE (eos_connect) — Infrequent Main Branch Release

### Purpose

Prepare wrapper for production release based on main branch. Occurs less frequently than develop updates.  
**Blueprint**: Use develop workflow as foundation; add additional dependency/wrapper-level checks.

### Trigger Phrases

When the user says any of the following, **IMMEDIATELY** execute the full workflow:

- "prepare eos connect for release"
- "prepare eos connect main release"
- "eos connect production prep"
- "prepare for commit - eos connect"
- "prepare eos_connect commit"

### Agent Rules (MANDATORY)

- Same commit/push restrictions as DEVELOP workflow
- Confirmation phrase: `approve eos commit`
- Do NOT automatically stage or commit
- Show proposed commit message and all modified files
- If any step fails, abort and report; do NOT retry

### Workflow Steps (Extended from DEVELOP)

#### Steps 1-6: Same as DEVELOP workflow

- Sync submodule (to main branch, not develop)
- Check for new config parameters
- Extract version
- Update config.yaml (NO "-develop" suffix to remove - main is already released version)
- Update CHANGELOG.md (comprehensive user-facing content, mark experimental features)
- Stage changes and show proposed commit

#### ADDITIONAL Step 7: Verify Dockerfile & Dependencies (WRAPPER-LEVEL)

This is the KEY difference between develop and productive flows.

**7a: Compare Wrapper Dockerfile with Develop**

- Check `eos_connect/Dockerfile` vs. `eos_connect_develop/Dockerfile`
- Verify STRUCTURE first (see BUILD PIPELINE below). Both add-ons must use the same build
  mechanism before their package lists can be compared meaningfully:
  - Single multi-arch `FROM ghcr.io/home-assistant/base-python:<tag>`, no `ARG BUILD_FROM`
  - `LABEL` block present, including the `io.hass.*` labels build-image does not emit
  - No `build.yaml` left in the add-on directory
  - `image:` in config.yaml unchanged, still carrying the `{arch}` placeholder
- Verify alignment on:
  - System packages (apk add): gcc, python3-dev, musl-dev for build tools
  - Build cleanup: `apk del --purge gcc python3-dev musl-dev` (production must not include build tools)
  - WSGI server: must be waitress (NOT gevent for ARM64 stability)
  - Python package versions: must match or exceed develop version pinning
  - New dependencies: check for new packages in develop that should be in productive
  - Examples to check: pymodbus, psutil, waitress, numpy, pandas versions

**7b: Check requirements.txt Alignment**

- Verify `eos_connect/requirements.txt` (if exists) matches packages in Dockerfile
- Verify versions are compatible with develop submodule

**7c: Check Config Parameter Coverage**

- Ensure new config parameters are documented in:
  - `config.yaml` options section (with defaults)
  - `config.yaml` schema section (with validation)
  - `translations/en.yaml` (with UI strings)
  - All three must match exactly

**7d: Mark Experimental Features in CHANGELOG**

- Features marked "EXPERIMENTAL" in develop MUST also be marked in productive CHANGELOG
- Include clear warnings about testing requirements
- Provide user guidance for evaluation periods
- Examples:
  - `battery.battery_price_include_feedin` → EXPERIMENTAL, opt-in toggle
  - `eos.pv_battery_charge_control_enabled` → EXPERIMENTAL, affects PV routing strategy

**7e: Verify Submodule Commit**

- Confirm submodule is at main branch (not develop)
- Verify version in submodule matches wrapper config.yaml version

#### Step 8: Show Complete Change Summary

Display:

```
Files Modified (NOT staged):
1. config.yaml
   - Version: X.X.X.XXX → Y.Y.Y.YYY
   - New parameters: [list]
   - Dockerfile updates: [list]

2. CHANGELOG.md
   - User-friendly release notes with experimental warnings

3. Dockerfile
   - Dependencies aligned with develop: [specific changes]
   - Build tools: gcc/python3-dev/musl-dev added
   - Cleanup stage: build tools removed
   - WSGI server: gevent→waitress

4. translations/en.yaml
   - New parameter descriptions

5. eos_connect/src (submodule)
   - Updated to: [commit hash] (main branch, v0.2.33)

Commit Message: [show full message]
```

### DEPENDENCIES TO CHECK (Productive Workflow Only)

Always verify these align between develop and productive Dockerfile:

- **System packages**: gcc, python3-dev, musl-dev (build tools)
- **Python versions**: numpy, pandas (scientific stack)
- **Web server**: waitress (not gevent)
- **MQTT**: paho-mqtt
- **Configuration**: pyyaml, ruamel.yaml
- **Optimization**: pytz, packaging
- **Forecasting**: open-meteo-solar-forecast
- **System info**: psutil
- **Inverter**: pymodbus (NEW in v0.2.33)
- **Build cleanup**: apk del must remove build tools post-installation

### Commit Message Format (Productive Release)

```
eos_connect: release vX.X.X with [headline features]; align wrapper with main branch updates

Wrapper config/dependency updates:
- Upgrade version X.X.X → Y.Y.Y
- [New parameters with experimental status]
- [Dockerfile changes if needed]
- [Translation updates]

Submodule sync (develop→main):
- eos_connect/src → vY.Y.Y main branch (commit [hash])
- Includes: [major features from this release]

Release focus:
- [User-impacting improvements]
- All changes fully backward compatible

Status: [Production-ready/Testing phase]
```

---

## BUILD PIPELINE (both add-ons)

Home Assistant retired the `home-assistant/builder` action in favour of Docker BuildKit and
a set of composable actions. Reference workflow: <https://github.com/home-assistant/builder>.
Migration guide: <https://contributors.home-assistant.io/blog/2026/04/02/builder-migration/>.

### Target state (what a migrated add-on looks like)

- A dedicated workflow per add-on, e.g. `.github/workflows/builder-eos_connect_develop.yaml`,
  using `build-image` pinned to a release tag -- never `@master`.
- `aarch64` builds on a native ARM runner (`ubuntu-24.04-arm`), no QEMU emulation.
- KEEP the legacy `<name>_<arch>` image names and the `{arch}` placeholder in config.yaml.
  Renaming would start fresh ghcr packages and reset their download statistics, and
  downstream reporting hangs off those. Supervisor still validates and resolves `{arch}` --
  see `_RE_IMAGE_PATH_COMPONENT` in `supervisor/validate.py`. Home Assistant dropped the
  placeholder in its own add-ons, but that is style, not deprecation.
- Therefore do NOT use `prepare-multi-arch-matrix` or `publish-multi-arch-manifest`: both
  hardcode an `<arch>-<name>` scheme. Declare the matrix inline (`arch`, `os`, `image`)
  instead. `build-image` takes `image` verbatim, so it imposes no scheme. Without the
  manifest step there is no multi-arch index, which is exactly what `{arch}` replaces.
- No `build.yaml`. Its content moves into the Dockerfile:
  - `build_from` map -> one multi-arch `FROM ghcr.io/home-assistant/base-python:<tag>`
  - `args` -> `ARG` with defaults
  - `labels` -> a `LABEL` block
  - `build-image` already adds `io.hass.arch`, `io.hass.version` and
    `org.opencontainers.image.created/source/version`. Do not duplicate those.
  - It adds NOTHING else from the `io.hass.*` set, unlike the legacy builder. Declare
    `io.hass.type="addon"`, `io.hass.name`, `io.hass.description` and `io.hass.url` in the
    Dockerfile yourself, matching config.yaml. Without `io.hass.type` the image silently
    inherits `base` from the base image and claims to be a base image. These are the same
    labels Supervisor sets when it builds a local add-on itself.
- Image names MUST be written lowercase. `github.repository_owner` is `ohAnd`, and none of
  the builder actions normalise case the way the legacy builder did -- a mixed-case name is
  an invalid OCI reference. Spell the name out in the matrix rather than interpolating the
  owner.
- `strategy.fail-fast: false`, so a transient failure on one architecture does not cancel
  the other one mid-build.

### Migration status

- `eos_connect_develop`: migrated (`builder-eos_connect_develop.yaml`).
- `eos_connect`: migrated (`builder-eos_connect.yaml`). Both files are identical apart from
  the add-on name and its two image names.
- `modbus_tcp_smartmeter`, `trmnl_server`: migrated. `trmnl_server` had to drop armhf,
  armv7 and i386 to get there.
- `batcontrol`: removed from the repository. It declared no `image:`, so nothing was ever
  published for it; Supervisor built it locally.
- The shared `builder.yaml` is gone with it, and with it the last use of the deprecated
  `home-assistant/builder@master`. Every add-on now owns a `builder-<addon>.yaml`. When a
  new add-on arrives, copy one of those rather than reviving the shared workflow.
- A wrapper-only release (build changes, no new upstream code) keeps the upstream version and
  appends a patch marker, so the reason for the update stays visible in the CHANGELOG.
  Existing history uses both `0.3.38-fix1` and `0.3.41.1`.

### Only amd64 and aarch64 can be built

`build-image` passes no `platforms:` to `docker/build-push-action`; `arch` only becomes a
`BUILD_ARCH` build-arg, a label and the cache scope. The image is therefore built natively
on the runner, which is the whole point of the migration -- and the hard limit, because
GitHub offers no 32-bit runners. An add-on still listing armhf, armv7 or i386 must drop
them before it can migrate. Say so in its CHANGELOG as `ACTION REQUIRED`: existing 32-bit
installations keep running on the last legacy build but receive no further updates.

### Known fragility

Two steps pull from GitHub's release-asset CDN, which intermittently answers HTTP 504:

- the cosign install inside the builder actions (both architectures)
- the static CBC solver in the Dockerfile (amd64 only, guarded by `uname -m`)

Both retry now. A build failing with `curl: (22) The requested URL returned error: 504` is
this and not the add-on -- re-run the failed job instead of changing anything.

---

## General Guidelines for Both Workflows

### Configuration Parameter Documentation

1. Always add parameters to **all three locations**:
   - `config.yaml` options section
   - `config.yaml` schema section
   - `translations/en.yaml`

2. For EXPERIMENTAL features:
   - Default must be OFF (false/disabled)
   - Mark as opt-in
   - Explain in CHANGELOG what user needs to monitor
   - Provide warnings about side effects or tradeoffs

### CHANGELOG Best Practices

- **Both flows are user-facing.** Short, plain descriptions of what changed for the
  person running the add-on. Length budget and exclusion list: see
  "LENGTH & PERSPECTIVE (MANDATORY)" under DEVELOP Step 4 — it applies to both flows.
- **Develop**: what changed and the PR/issue reference, kept brief
- **Productive**: user benefits, what to expect, when to enable features, testing guidance
- Mark EXPERIMENTAL features with clear warnings
- Provide actionable guidance (e.g., "Set X to true to enable")
- Link to relevant PRs/issues
- No emoji/icons in section headers or bullets (plain text only, e.g. `### NEW FEATURES & IMPROVEMENTS` not `### 🚀 NEW FEATURES & IMPROVEMENTS`)

### Version Management

- **Develop**: Version format X.X.X.XXX-develop (BUILD number increments with [AUTO] commits)
- **Productive**: Version format X.X.X (remove -develop suffix, represents stable release)

---

## applyTo: "**/eos_connect\* **"

### Mandatory confirmation step

- After showing the proposed commit message the agent MUST wait for the human to send the exact phrase `approve eos commit` before performing any `git commit` or `git push`.
- If the human responds with anything else, the agent must NOT commit and should instead ask for clarification or update the proposed commit message as requested.

### Staging behaviour

- The agent should list staged files and may stage changes, but MUST NOT commit/push without the exact confirmation phrase.

### Audit and reporting

- The agent must include the extracted version number and the list of non-[AUTO] commit messages used to populate `CHANGELOG.md` in the confirmation request.
- The agent must also report the contributor attribution check result in the confirmation request: the PR numbers in the wrapped range with their authors, and which of them received a "Thanks" credit (see CONTRIBUTOR ATTRIBUTION under DEVELOP Step 4).

## Important: Enforcement recommendation

- To help ensure these rules are respected by any automated agent, create a repository-level git hook or CI check which blocks commits unless an environment variable `ALLOW_BOT_COMMIT=true` is explicitly set by a human step. This instructions file defines the expected behaviour but cannot enforce it without repository hooks or CI.
