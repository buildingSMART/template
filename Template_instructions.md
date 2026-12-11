# Applying this template to existing repositories

Use this template to align an existing repository with buildingSMART's shared policies while retaining the repository's purpose, technical content, and established workflows. Apply changes through a pull request and review the diff before merging. Do not replace the whole repository or copy the entire template tree over it.

## Before starting

1. Read the target repository's README, AGENTS instructions, contribution guidance, and relevant technical documentation.
2. Identify its purpose, maintained versions, default and release branches, source directories, generated outputs, tooling, and publication process.
3. Compare existing files with the template. Look for policies stored at the root, in `docs/`, or in `.github/` so that the update does not leave conflicting copies.
4. Record the template commit used and select the target branch. Work on a dedicated branch without overwriting unrelated local changes.
5. Classify each proposed file using the groups below. Files not listed here, such as `CITATION.cff`, must be assessed separately rather than copied automatically.

Paths below are relative to the template repository root. Shared GitHub policy files belong in the target repository's `.github/` directory. README, LICENSE, and AGENTS belong at the repository root.

## Copy over as-is

Copy these files without repository-specific rewriting, preserving their names and contents:

| Template source and target path | Purpose |
| --- | --- |
| `.github/CODE_OF_CONDUCT.md` | Community conduct and expectations |
| `.github/CONTRIBUTING.md` | Contribution process, CLA, and AI-assisted contribution policy |
| `.github/FUNDING.yml` | Shared funding configuration |
| `.github/GitHub_intro.md` | Introduction to GitHub for contributors |
| `.github/SECURITY.md` | Security reporting policy |
| `.github/SUPPORT.md` | Support channels and guidance |

Review replacement diffs even for these shared files. If a target has additional local guidance, retain it in a suitable local document and link to it from the target README or another adapted file. Resolve obsolete duplicate policies explicitly in the pull request.

Check links and policy statements before merging. If a shared file contains a template-specific URL, placeholder, or statement that cannot apply to the target, flag it for correction in the central template rather than silently creating a local variant. For example, the current contribution guide references `BRANCHING.md`; ensure that a suitable `.github/BRANCHING.md` exists or resolve that dependency centrally before merging. “Copy as-is” does not mean accepting broken references.

## Carefully adapt

These files require a repository-specific edit. Preserve useful existing content and integrate the template's relevant sections; do not replace them through the shared-file sync action.

### README.md

- Describe the actual project, standard, service, or tooling and its scope.
- Replace template placeholders, draft-template notices, banners, directory examples, and unrelated links.
- Document the real repository structure, source and output locations, setup or usage instructions, and build process where relevant.
- Describe the actual branching and versioning scheme. Distinguish development builds from formal releases and link to the correct published outputs.
- Link to the policies in `.github/` and to the repository's license.
- Preserve useful examples, badges, installation instructions, and project-specific context from the existing README.

### LICENSE.md

- Review the mapping from content types to paths against the actual repository tree. For example, `schema/` and `schemas/` are different paths.
- Identify where specification text, schemas, documentation, examples, tests, software, scripts, metadata, and generated deliverables live. Remove irrelevant example paths and include applicable paths.
- Preserve existing copyright notices, third-party notices, and established licensing. Do not treat template adoption as permission to relicense existing material.
- Ensure referenced license texts exist in `LICENSES/`; bring in missing applicable texts when needed. Do not replace unrelated license texts or notices wholesale.
- Raise uncertain license assignments for maintainer review. The main adaptation is the path mapping, not an automatic change of license terms.

### AGENTS.md

- State the repository's precise purpose, supported series or versions, and technical scope.
- Describe the actual source layout, authoritative editable files, generated artifacts, and external tooling repositories.
- Provide applicable build and validation guidance grounded in the repository's current workflows. Do not invent commands, tests, or dependencies.
- Explain important local conventions, compatibility constraints, and review requirements for semantic or normative changes.
- Correct policy links, including `.github/CONTRIBUTING.md`, `.github/CODE_OF_CONDUCT.md`, and `.github/SECURITY.md`.
- Adapt versioning guidance to the project. For example, the monolithic IFC 4.3–4.x series uses split UML source files and may use four-part release numbers such as `IFC 4.3.2.0`; do not impose generic SemVer or rename schema identifiers.
- Retain useful existing agent instructions and follow the shared AI-assisted contribution policy.

## Optionally consider

Adopt these only when they fit the target repository, adapting them before use:

| Template path | What to consider |
| --- | --- |
| `.github/BRANCHING.md` | Match the actual default, development, maintenance, and release branches, tag conventions, backport process, and versioning scheme. Do not rename branches merely to match the template. Resolve references to this file in shared guidance. |
| `.github/GOVERNANCE.md` | Confirm maintainers, decision-making, escalation, and release authority. Standards, services, and auxiliary repositories may need different processes. Resolve draft sections before adoption. |
| `.github/release.yml` | Adapt generated release-note categories and label/author exclusions. This is release-note configuration, not a workflow that publishes releases. |
| `.github/.gitignore` | Select rules relevant to the project's languages, tools, caches, and generated outputs. Merge repository-wide rules into the target root `.gitignore`; a file inside `.github/` only applies within that subtree. Check that required sources and fixtures remain trackable. |
| `.github/ISSUE_TEMPLATE/` | Choose issue forms and templates that match the support and development needs. Adapt required fields, labels, links, and issue-template configuration. |
| `.github/assets/` | Copy only assets actually referenced by adopted content. Adapt branding and paths; preserve existing project assets. |
| `.github/workflows/` | Select useful action templates individually. Adapt triggers, branch and path filters, permissions, dependencies, secrets, environments, and publication destinations. Do not enable irrelevant automation. |
| `.github/PULL_REQUEST_TEMPLATE.md` | Consider whether its checklist and contribution requirements fit the target's review process. |

## Automatic propagation using GitHub Actions

The template includes [Synchronise shared files](./.github/workflows/Synchronise_shared_files.yml). It is manually triggered with `workflow_dispatch` and creates or updates pull requests in selected repositories. Use it for the six unchanged shared files; perform README, LICENSE, AGENTS, and optional-file adaptations separately.

### Prepare the existing action

Before running it, update the workflow configuration in the template repository:

1. **Restrict the file selection.** The current implementation discovers all tracked files and excludes only a few paths. It therefore includes files that require adaptation. Replace the file-discovery block (`FILES=()`, `EXCLUDE`, and the `git ls-files` selection loop) with this explicit allowlist, retaining the subsequent source-file validation and copy loop:

   ```bash
   FILES=(
     ".github/CODE_OF_CONDUCT.md"
     ".github/CONTRIBUTING.md"
     ".github/FUNDING.yml"
     ".github/GitHub_intro.md"
     ".github/SECURITY.md"
     ".github/SUPPORT.md"
   )
   ```

   Do not include `README.md`, `LICENSE.md`, `AGENTS.md`, this instruction document, or optional files in the routine shared-file sync.

2. **Select target repositories.** Edit `jobs.sync.strategy.matrix.include`. Each `repository` is a repository name under the template repository owner's organization. The action discovers its default branch automatically. Start with one pilot repository, then expand the matrix after reviewing its pull request. Commented entries are inactive; inspect all active entries before each run.

   ```yaml
   matrix:
     include:
       - repository: YOUR_REPOSITORY
         extra_branches: ""
   ```

   Set `extra_branches` to a space-separated list of existing maintenance branches only when those branches also need the update. The default branch is always included. Selecting repositories in another organization requires adapting the workflow's `ORGANIZATION`/target configuration.

3. **Use one sync branch per target base branch.** The current script sets `SYNC_BRANCH="sync-from-template"` inside the branch loop. Reusing that branch for multiple bases can replace the content of an earlier pull request. Before enabling additional branches, replace that assignment with a deterministic branch name derived from the full base name, for example:

   ```bash
   BRANCH_KEY=$(printf '%s' "$BRANCH" | sha256sum | cut -c1-16)
   SYNC_BRANCH="sync-from-template/$BRANCH_KEY"
   ```

   Use the resulting `SYNC_BRANCH` consistently for checkout, push, and pull-request lookup/creation, as the existing script does. If old sync pull requests exist, review and retire them explicitly when changing this naming scheme.

4. **Configure authentication.** The action reads the Actions secret `SYNC_TOKEN` from the template repository. Use a fine-grained personal access token restricted to the selected target repositories, with repository Contents and Pull requests read/write permissions and any required organization approval. Store it under **Settings → Secrets and variables → Actions**, never in the workflow file. A GitHub App installation token is an alternative if the workflow is adapted to generate it. The built-in `GITHUB_TOKEN` is scoped to the workflow's repository and is not sufficient for writing to these other repositories. See [GitHub's token documentation](https://docs.github.com/en/actions/concepts/security/github_token).

5. **Record provenance.** Include the source template commit (`GITHUB_SHA`), copied-file list, and target base branch in the generated pull-request description so reviewers can identify the update. Keep adaptation tasks explicit in the pull-request description or a separate linked issue.

These are preparation instructions: this guide does not itself modify or run the workflow.

### Run and review

1. Merge the reviewed workflow configuration into the template repository's default branch. GitHub requires a manually dispatched workflow to exist on that branch; see [events that trigger workflows](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#workflow_dispatch).
2. In the template repository, open **Actions → Synchronise shared files → Run workflow** and select the reviewed source branch. The current workflow has no repository-selection inputs: it uses the matrix and file list in the selected workflow revision.
3. Inspect each matrix job's logs and selected-file list. The action clones the target, starts its sync branch from the target base, copies the selected files, and commits differences. If there are no differences, it skips the push and pull-request creation for that base.
4. Review the resulting pull request in every target repository. Confirm only intended files changed, links resolve, and applicable checks pass. Complete any repository-specific adaptations through a separately maintained branch or pull request.
5. Merge through the target's normal review and protection rules. The sync action does not merge pull requests.

The script recreates and force-updates its managed sync branch using `--force-with-lease`. Reruns can replace edits made directly on that branch. Keep hand-written adaptations off the managed branch. It copies selected files but does not remove obsolete policy files elsewhere, resolve conflicting local policies, configure repository settings, install a CLA integration, or adapt content automatically. Those tasks require explicit follow-up.

## Final review for each target repository

- Confirm the six shared files match the selected template revision exactly.
- Check README, LICENSE path mappings, and AGENTS against the actual repository.
- Verify relative links, images, license-text references, and any branching-policy dependency.
- Resolve template placeholders and incorrect project, version, branch, or publication references.
- Inspect optional configuration and workflows before enabling them; preserve existing automation and project-specific files.
- Run the relevant documentation, configuration, or build checks and report checks that could not be performed.
- In the pull request, state the template revision, files copied unchanged, files adapted, optional files adopted or omitted, and unresolved decisions. Disclose substantial AI assistance as required by the contribution policy.
