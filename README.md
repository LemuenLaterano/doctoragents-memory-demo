# DoctorAgents · EUPA-01 memory comparison

A read-only, interactive snapshot of two completed Temporal workflows. The original Temporal UI Server v2.56.4 runtime renders the Timeline, Event History, and actual node inputs/outputs. A small static fetch adapter supplies the saved API responses. No Temporal server, model endpoint, credentials, build system, or database is required for the deployed site.

## Open the comparison

After deployment, use the repository's GitHub Pages address with `?workflow=old` or `?workflow=new`. The banner also switches between both workflows. Click a time bar to expand its events. Actual model messages and final answers are in the completed event's `Result.actual_input` and `Result.final_output`. The scheduled `Input` is the workflow orchestration envelope.

`404.html` bootstraps the native app on deep links and refreshes under a GitHub Pages project subpath. A direct deep-link HTTP response is 404 by GitHub Pages design; the supplied page then renders the requested saved workflow. Open the repository homepage URL when a link preview service requires an HTTP 200 document.

## What the comparison demonstrates

Both paths start from the same candidate, with the same 84-patient development set, seed 2026, and 3 repeats of 4-fold patient CV. The score is the mean of fold AUROCs within repeats, then across repeats:

| Candidate | Selection AUROC |
|---|---:|
| Common incumbent | 0.6386363636363637 |
| Old one-step path | 0.525 |
| New recorded path | 0.6333333333333334 |

This is a process comparison, not a causal memory-only ablation. Prompts, controlled edit policy, and call budgets also differ. The new candidate still trails the common incumbent. One case cannot establish an AUROC improvement.

The old successful execution restores a NoteBook already generated before an infrastructure formatting failure. The original 23-event execution is retained in `site/snapshot/old_notebook-history.json` and the snapshot bundle. The new workflow replays a genuine saved 9-call trajectory, including the rejected first reflection, correction, and contested evidence status. Its millisecond Timeline duration is replay latency, not model inference latency. This is experiment optimization memory, not an implemented patient diagnosis memory system. Reflections remain tentative inferences.

## Public data boundary

The deployment contains one pseudonymized real clinical case with exact measurements and predictions, actual model prompts/final answers, experiment memory, aggregate cohort statistics, and model configurations. Patient identifier fields, local paths, usernames, worker identities, and private model deliberation were removed. Full raw cohort CSVs, labels tables, sealed test data, source run folders, runtime directories, and credentials are excluded.

The user explicitly authorized this public demonstration deployment on 2026-12-01. A private repository does not by itself make its Pages website private.

## Deploy on GitHub Pages

1. Create or select the approved repository. Upload site.zip and README.md to the root; place deploy.yml at .github/workflows/deploy.yml. The workflow extracts site.zip before deployment. Use branch `main`.
2. In repository Settings → Pages, set Build and deployment → Source to **GitHub Actions**. Do not place data in an unrelated existing repository without reviewing its current contents and access.
3. Push the package to `main`, or run the included workflow manually.
4. Wait for the `github-pages` deployment to succeed. Open the URL reported by the deployment, test both banner links, click a node, and refresh a deep link.

The workflow uses official GitHub actions pinned to commits. It uploads only `site/`. Routine updates use the same workflow and retain the same Pages address as long as the account and repository names stay the same. This site does not offer live execution, reset, model calls, or ongoing experiment monitoring.

## Local preview

The separately retained source package contains the exact native assets, static adapter, and a Python preview server. The site.zip archive in this repository contains every file deployed by GitHub Actions. Inspect or serve it after extraction. No original experiment directories are needed.

## Source and license

The upstream runtime is from [Temporal UI Server v2.56.4](https://github.com/temporalio/ui-server/tree/v2.56.4), revision `08ef7c2468a87b1435e6bcf1818dc8bb9287b625`. Its compiled JS/CSS/image assets are unchanged; only the HTML entry and static snapshot adapter are supplied here. The upstream MIT license is in `site/TEMPORAL-LICENSE.txt`.

References: [Temporal Server](https://github.com/temporalio/temporal), [GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages), [custom deployment workflows](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages), [Pages visibility](https://docs.github.com/en/enterprise-cloud@latest/pages/getting-started-with-github-pages/changing-the-visibility-of-your-github-pages-site).
