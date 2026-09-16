# FrameFlow — Vision Pipeline Lab

An interactive computer-vision pipeline simulator exploring frame skipping, asynchronous processing, worker latency, and scheduling trade-offs.

**By Solanki Om Narendra · [SOLANKYYY](https://github.com/SOLANKYYY)**

[Original repository](https://github.com/SOLANKYYY/VisionEdge-Multimodal-Analytics-for-Smart-Classrooms) · [Dataset notes](DATASET.md) · [Deployment](DEPLOYMENT.md) · [Repository settings](REPOSITORY-DETAILS.md)

## Explore the website

Open `OPEN-FrameFlow.html` for the self-contained main page, or serve the complete website:

```powershell
python -m http.server 8000
```

Visit http://localhost:8000/docs/ . The exported model is bundled; Python training is not needed to view the site. No npm installation, API key, database or backend is required.

## What you can do

- A deterministic scheduling simulation, not a device benchmark. Tune the controls to see which requests are accepted.
- Inspect dataset facts, evidence and limitations.
- Follow the method from input to output.
- Read the source snapshots and reproduce supported experiments.

## Evidence and evaluation

No dataset benchmark is claimed. All timings are simulation assumptions, not measured device performance.

New evaluations use scikit-learn 1.8.0. Full metrics and model conditions, where applicable, are recorded in `research/evaluation.json`. New runs are distinct from historical notebook outputs.

## Tools and architecture

Original: Python, OpenCV, DeepFace and threading. Showcase: a JavaScript scheduling simulation; no DeepFace runtime or camera access.

Website: semantic HTML, responsive CSS, vanilla JavaScript and inline SVG. Inference and calculations run inside the browser. User inputs are not stored or uploaded by this code. The hosting provider may retain ordinary access logs.

## Reproduce

The site uses deterministic JavaScript calculations. No model installation or API key is required.

Optional verification (Node.js required):

```powershell
node tests/test.cjs .
```

After editing HTML, CSS, JavaScript or model data, regenerate the one-file preview with `python scripts/build_standalone.py`.

## Project structure

| Path | Purpose |
| --- | --- |
| `docs/` | Deployable website |
| `docs/logic.js` | Pure calculation functions |
| `docs/data.js` | Exported model/data or empty configuration |
| `scripts/` | Reproduction and standalone-page builder |
| `research/original/` | Original code/data snapshots |
| `research/` | Provenance and evaluation notes |
| `tests/` | Numeric parity and interaction checks |
| `OPEN-FrameFlow.html` | Self-contained main-page preview |

Original root-level code in your GitHub repository is preserved when this kit is copied over it. The supplied source snapshots are in `research/original/`. Run historical code only with its original dependencies; the showcase requirements cover the new exporters.

## Interpretation and limitations

### Are these measured FPS or latency results?

No. All timing values are simulation inputs. The original repository contains no recorded latency measurements or benchmark dataset.

### What does the original project contain?

An OpenCV capture loop, a background thread and a pretrained DeepFace call. This showcase explains the scheduling architecture; it does not run facial analysis.

### Why is there no engagement score?

Facial expressions do not establish student engagement. This interface focuses on observable system behavior and makes no inferences about students or their emotions.

## Deploy and present

Deploy `docs` as a static site. Follow [DEPLOYMENT.md](DEPLOYMENT.md), then place the actual deployed URL in the GitHub About panel. Suggested repository name: `frameflow-vision-lab`. The name is a suggestion, not a completed rename.

## Attribution and licensing

Original project: SOLANKYYY. Existing code and dataset licenses, where present, continue to apply. This kit does not assign a new license to third-party data or imply that undocumented data is unrestricted. Review upstream provenance before redistributing data independently.
