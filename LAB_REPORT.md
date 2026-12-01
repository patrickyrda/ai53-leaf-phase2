# AI53 Phase 2 lab report

At each milestone, copy the observed results under **Checkpoint**, then answer the matching **Question** from the Lab Guide.

## Milestone 1 · Inspect the model handoff

### Checkpoint 1 · Evidence

- GitHub repository URL: https://github.com/patrickyrda/ai53-leaf-phase2
- Expected model version: phase1-reference-v1
- Three class labels: `angular_leaf_spot`, `bean_rust`, `healthy`
- First pushed commit SHA: bc050145f63308678bd69d76148cfe4430b86901

### Question 1 · Explanation

Answer: The model version identifies the trained model. It takes into account the specific weights, trained data, architecture. The git SHA identifies the exact snapshot of all of the repository: code, Dorcker, CI, data, model file, ...

## Milestone 2 · Serve predictions with FastAPI

### Checkpoint 2 · Evidence

- Final API test count after TODO 1:
.......                                                                                                          [100%]
7 passed in 1.05s
- Browser prediction JSON for `data/current/leaf-01.jpg` (`UNAVAILABLE` and the error shown if the page gives no prediction):{
  "label": "angular_leaf_spot",
  "confidence": 0.5016346573829651,
  "model_version": "phase1-reference-v1"
}

### Question 2 · Explanation

Answer: /health only checks that the API process is running and answering requests. /ready also checks that the model was loaded at startup and can make predictions. The model version is included in each prediction so every result can be traced back to the exact model that produced it. We can use it for example to keep results from different versions apart when monitoring or debugging.

## Milestone 3 · Run tests and build in GitHub Actions

### Checkpoint 3 · Evidence

- Local branch: main
- Local commit SHA: 5a8506fba15e47d963382ff4956b6383331166d0
- Local API test count:
.......                                                                                                          [100%]
7 passed in 1.12s
- Actions run source (`main`, `PULL REQUEST` or `UNAVAILABLE`): main
- Actions run URL: https://github.com/patrickyrda/ai53-leaf-phase2/actions/runs/46656430084/job/142674198057
- `tests` job status: PASS
- `docker-build` job status: PASS
- Container smoke result or first failed CI step: 
Downloading cpython-3.12.16-linux-x86_64-gnu (download) (33.1MiB)
 Downloaded cpython-3.12.16-linux-x86_64-gnu (download)
Using CPython 3.12.16
Creating virtual environment at: .venv
Installed 32 packages in 56ms
PASS GET /ready (model_version=phase1-reference-v1)
PASS GET /health
PASS POST /predict (label=angular_leaf_spot, model_version=phase1-reference-v1)
{
  "label": "angular_leaf_spot",
  "confidence": 0.5016346573829651,
  "model_version": "phase1-reference-v1"
}


For the two job statuses, use `PASS`, `FAIL`, `PENDING`, `SKIPPED`, `CANCELLED` or `UNAVAILABLE`. Use `SKIPPED` when Actions shows that a job was skipped. Use `UNAVAILABLE` for missing CI evidence.

### Question 3 · Explanation

Answer: needs: tests makes docker-build wait for the tests job and run only if it succeeds. If the tests fail, the image is never built or smoke-tested, so a broken version can't move on to packaging, saving CI resources and time. We check the run on main after merging because the pull request run only tested a preview of the merge. Merging creates a new commit with its own SHA, and main may have changed since that preview. The run on main tests that exact commit, which holds all the approved changes. It confirms the real release passes the tests and the container check.

## Milestone 4 · Verify a staging release

### Checkpoint 4 · Evidence

- Mode (`RENDER` or `LOCAL`): RENDER
- Target URL: https://ai53-leaf-phase2-patrick.onrender.com/
- Tested commit SHA: 5a8506f
- Expected model version from Checkpoint 1: phase1-reference-v1
- Observed model version from `/ready` (`UNAVAILABLE` if it returned none): phase1-reference-v1
- Smoke check result (`PASS` or `FAIL`): PASS
- First error, if any:
- Earlier Render attempt, if switching to local (URL if available and reason for switching):

### Question 4 · Explanation

Answer: No. A 200 from /health only shows the API process is running. It doesn't show which model is serving predictions. An unexpected model_version means the deployment isn't the release we tested and approved. I would first check the commit SHA that was the base of the deployement, against the expected SHA.

## Milestone 5 · Compare input distributions

### Checkpoint 5 · Evidence

Fill each row from its own `summary.json`. Use the file from the CURRENT report for the first row and the file from the SHIFTED report for the second. In both files, `current_mean` is the mean brightness of the batch you checked. Use the exact `score` (p-value) and `threshold` (cutoff). Enter `DRIFT` when `drift_detected` is true and `NO DRIFT` when it is false.

| Batch | Reference mean (`reference_mean`) | Batch mean (`current_mean`) | Method | Score | Threshold | Result (`DRIFT` or `NO DRIFT`) |
| --- | --- | --- | --- | --- | --- | --- |
| `CURRENT` | 0.4724440528104574 | 0.47574189751633994 | K-S p_value | 0.8079631540901643 | 0.05 | NO DRIFT |
| `SHIFTED` | 0.4724440528104574 | 0.16466240836601304 | K-S p_value | 1.6911233892144742e-17 | 0.05 | DRIFT |

- Final full test count: 9 passed

### Question 5 · Explanation

Answer: 

Drift results. A p-value at or below the 0.05 threshold means DRIFT, and a higher value means NO DRIFT.

- CURRENT: p = 0.808, which is above 0.05, so NO DRIFT. Its mean brightness (0.476) is almost the same as the reference (0.472).
- SHIFTED: p ≈ 1.7 × 10⁻¹⁷, which is far below 0.05, so DRIFT. Its mean brightness fell from 0.472 to 0.165 because the photos were darkened.

Real change. Photos taken in poor lighting, for example in the evening, in cloudy weather or in shade, or taken with a different camera.

Why labels are needed. Drift only compares the photos, not the predictions. It shows that the inputs changed, but not whether the model is wrong. To check accuracy we need the true label of each photo so we can compare it with the model's prediction.
