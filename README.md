# Evals 2.0 azd extension feed (unofficial)

An `azd` extension source that ships the **Foundry Evals 2.0** build of the
`azure.ai.evaluations` extension (`azd ai eval`).

> **Unofficial, internal use only. Not supported.** This is not an official
> Microsoft feed and is not affiliated with the default `azd` extension
> registry. Builds are prereleases for internal testing. The source repository
> is private; only release binaries are published here.

Owner/contact: April Kwong (aprilk-ms).

## Install (2 commands)

```
azd extension source add -n evals2 -t url -l https://raw.githubusercontent.com/aprilk-ms/evals2-azd-feed/main/registry.json
azd extension install azure.ai.evaluations --source evals2
```

Check it worked:

```
azd ai eval version
azd ai eval evaluator test --help   # shows --judge-model
```

Requires azd 1.37.0 or later.

## Upgrade

```
azd extension upgrade azure.ai.evaluations --source evals2
```

## Switching from the old `foundry-candidate-*` feeds

The old bug-bash feeds (`m7md7sien/azd-foundry-feed`, versions `1.0.NN-beta`)
use the same extension id, so uninstall first, then install from this feed:

```
azd extension uninstall azure.ai.evaluations
azd extension source add -n evals2 -t url -l https://raw.githubusercontent.com/aprilk-ms/evals2-azd-feed/main/registry.json
azd extension install azure.ai.evaluations --source evals2
```

Optionally remove the old source with `azd extension source remove <name>`
(see `azd extension source list`).

## Releases

Each build is a GitHub prerelease tagged
`azd-ext-azure-ai-evaluations_<version>` with per-platform archives
(windows/darwin/linux x amd64/arm64), `SHA256SUMS` and that build's
`registry.json`. The `registry.json` on `main` is the feed and lists every
published version.

| Version | Built from | Notes |
| --- | --- | --- |
| [`1.1.0-evals2.7`](https://github.com/aprilk-ms/evals2-azd-feed/releases/tag/azd-ext-azure-ai-evaluations_1.1.0-evals2.7) | `coreai/azure-dev-evals@4fc9ce3` (`aprilk/evals2-prototype`, consolidated pull request 9, unmerged) | `view` shows the trace, inputs and expected values recorded in a `grader test --agent --tasks -o json` file; help says `grader test` |
| [`1.1.0-evals2.6`](https://github.com/aprilk-ms/evals2-azd-feed/releases/tag/azd-ext-azure-ai-evaluations_1.1.0-evals2.6) | `coreai/azure-dev-evals@56a6f0b` (`aprilk/evals2-prototype`, consolidated pull request 9, unmerged) | New-user fixes: `dataset publish` keeps azure.eval.yaml comments, `run start` repeats the run ID at the end, `run list` lists Evals 2.0 runs, `${NAME}` env expansion in azure.eval.yaml |
| [`1.1.0-evals2.5`](https://github.com/aprilk-ms/evals2-azd-feed/releases/tag/azd-ext-azure-ai-evaluations_1.1.0-evals2.5) | `coreai/azure-dev-evals@edda1b8` (`aprilk/evals2-prototype`, consolidated pull request 9, unmerged) | Consolidated prototype: `grader` commands (`evaluator` kept as alias), viewer polish, and playground friction fixes (run ID lookup on Evals 2.0 first, `run upload` with trajectories and expected, gate summaries, `--agent-version`) |
| [`1.1.0-evals2.4`](https://github.com/aprilk-ms/evals2-azd-feed/releases/tag/azd-ext-azure-ai-evaluations_1.1.0-evals2.4) | `coreai/azure-dev-evals@588fcd3` (`aprilk/results-viewer`, pull request 8 on top of 6 and 5, unmerged) | Adds `azd ai eval view`: a local, read-only results viewer and compare page in the browser |
| [`1.1.0-evals2.3`](https://github.com/aprilk-ms/evals2-azd-feed/releases/tag/azd-ext-azure-ai-evaluations_1.1.0-evals2.3) | `coreai/azure-dev-evals@fa9723c` (`aprilk/cli-gaps`, pull request 6 on top of 5, unmerged) | Adds `run show`, `run output list/download`, `run upload`, `run wait`, `run start --timeout`, prompt-agent targets, `evaluator upload` and richer `evaluator test` output (`--verbose`) |
| [`1.1.0-evals2.2`](https://github.com/aprilk-ms/evals2-azd-feed/releases/tag/azd-ext-azure-ai-evaluations_1.1.0-evals2.2) | `coreai/azure-dev-evals@be024d0` (`aprilk/e2e-commands`, pull request 5, unmerged) | Adds `dataset publish` and `run start` on a `type: tasks` dataset against a hosted agent (set `target.version`) |
| [`1.1.0-evals2.1`](https://github.com/aprilk-ms/evals2-azd-feed/releases/tag/azd-ext-azure-ai-evaluations_1.1.0-evals2.1) | `coreai/azure-dev-evals@eb0ef7a` (`aprilk/use-case-support`) | First Evals 2.0 build |

## Publishing the next build (maintainers)

Version rule: `1.1.0-evals2.N`, incrementing `N` for each build. Keep id
`azure.ai.evaluations` and namespace `ai.eval`.

Prerequisites: Go, azd, the `microsoft.azd.extensions` developer kit
(`azd extension install microsoft.azd.extensions`), and `gh` logged in to
github.com with push access to this repo (unset `GH_HOST`).

1. In a worktree of the source repo at the commit to ship, go to
   `cli/azd/extensions/azure.ai.evaluations` and set the version in both
   `extension.yaml` and `version.txt` (local build change; do not push it).
2. Build and pack. `--skip-install` keeps the build out of your own azd
   install:

   ```
   azd x build --all --skip-install
   azd x pack -o ./artifacts
   ```

3. Create the prerelease (write release notes naming the source commit and
   what changed):

   ```
   azd x release --repo aprilk-ms/evals2-azd-feed --prerelease --version 1.1.0-evals2.N --title "azure.ai.evaluations 1.1.0-evals2.N (Evals 2.0)" -F notes.md --artifacts "./artifacts/*.zip,./artifacts/*.tar.gz" --confirm
   ```

4. Add the version to the feed, from a clone of this repo:

   ```
   azd x publish --repo aprilk-ms/evals2-azd-feed --version 1.1.0-evals2.N --registry <clone>/registry.json
   ```

   Check the new artifact URLs point at the new release tag, then commit and
   push `registry.json` to `main`.
5. Attach `registry.json` and a `SHA256SUMS` of the archives to the release
   (`gh release upload azd-ext-azure-ai-evaluations_1.1.0-evals2.N registry.json SHA256SUMS -R aprilk-ms/evals2-azd-feed`)
   and add a row to the table above.
6. Verify in a throwaway azd config (`$env:AZD_CONFIG_DIR` set to an empty
   folder): add the source, install, and run `azd ai eval --help`.

Do not publish source archives; the source repository is private.