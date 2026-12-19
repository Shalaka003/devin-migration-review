# Migration review · Cognition

**Give Devin the next batch of imports.** A maintainer can split a migration by change type before assigning more tickets. Review time and regressions travel with every recommendation.

[Open the interactive concept](https://shalaka003.github.io/devin-migration-review/) · [One-page proposal](brief.pdf) · [Product reference](https://docs.devin.ai/use-cases/index)

![Interactive preview of Migration review](preview.png)

## Try both paths

Start in **platform / upgrade-18**. These examples use simulated records.

| Choose | Expected behavior |
| --- | --- |
| Queue 2 import pairs | Scope saved for maintainer review. The adapter regression stays open. |
| Reproduce regression | A failing adapter gets a test fixture before another batch. No changes merge. |

Open **Explore the model** to inspect the underlying scenarios. You can change inputs and replay the decision without affecting a real account.

## Design rationale

Devin’s guide favors repeatable work with clear tests. I’d ask the platform lead to name a release owner, then pair similar tickets within each repository. Give the engineer a test fixture and a sandbox branch. Keep merges with maintainers.

## Pilot and rollback

**Primary measure** · Human minutes per ticket after seven days

Randomize within repo and complexity for two weeks. Track total human minutes per assigned ticket, including abandoned work. Wait seven days after merge for defects. Require ≥25% savings and zero regressions to extend the trial. Pause on any regression and return the batch to maintainers. Check reviewer queues separately.

## Run locally

Download the repository and open `index.html` in a browser. The preview and `sandbox.html` work without dependencies, accounts, API keys or a build step. Open the proposal from the preview to inspect the experiment design. Reload to reset local state.

## Scope

Independent product exploration by [Shalaka Deshpande](https://github.com/Shalaka003). The examples illustrate a hypothesis. They do not report company performance or imply an affiliation with Cognition. No production connections, transactions or live writes.
