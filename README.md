# Video Frame Sampling and Scheduling

The simulator shows what happens when a camera produces frames faster than a worker can process them. Adjust the capture rate, sampling interval and processing delay to see which frames are accepted and which arrive while the worker is busy.

**By Solanki Om Narendra · [SOLANKYYY](https://github.com/SOLANKYYY)**

**[Open Frame Sampling and run the scheduling simulator](https://frameflow-vision-lab.vercel.app/)** · [Dataset notes](DATASET.md) · [Validation](VALIDATION.md) · [Source history](research/SOURCE.md)

## Try the experiment

1. Set the simulated camera to 30 frames per second and sample every tenth frame.
2. Try a 100 ms processing time, then increase it to 400 ms.
3. Compare accepted and dropped frames with the [scheduling tests](tests/test.cjs).

## Run locally

Open `OPEN-video-frame-sampling-and-scheduling.html` for a self-contained version. To browse the full site, run the following command from the repository root and open [the local website](http://localhost:8000/docs/).

```sh
python -m http.server 8000
```

## Evidence and evaluation

No dataset benchmark is claimed. All timings are simulation assumptions, not measured device performance.

The [browser tests](tests/test.cjs) check the calculation using known inputs and expected outputs.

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
| `docs/data.js` | Static configuration for the page |
| `scripts/` | Reproduction and standalone-page builder |
| `research/original/` | Original code/data snapshots |
| `research/` | Provenance and evaluation notes |
| `tests/` | Numeric parity and interaction checks |
| `OPEN-video-frame-sampling-and-scheduling.html` | Self-contained main-page preview |

The [original capture loop](main.py) provides the project context. The [browser logic](docs/logic.js) and [test cases](tests/test.cjs) contain the deterministic scheduling experiment.

## Interpretation and limitations

### Are these measured FPS or latency results?

No. All timing values are simulation inputs. The original repository contains no recorded latency measurements or benchmark dataset.

### What does the original project contain?

An OpenCV capture loop, a background thread and a pretrained DeepFace call. This showcase explains the scheduling architecture; it does not run facial analysis.

### Why is there no engagement score?

Facial expressions do not establish student engagement. This interface focuses on observable system behavior and makes no inferences about students or their emotions.

## Hosting

The hosted site serves the static files in [docs](docs/). The [deployment guide](DEPLOYMENT.md) explains how to publish your own copy.

## Attribution and licensing

Original project: SOLANKYYY. Existing code and dataset licenses, where present, continue to apply. This kit does not assign a new license to third-party data or imply that undocumented data is unrestricted. Review upstream provenance before redistributing data independently.
