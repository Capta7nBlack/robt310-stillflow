# Stillflow: interactive single-image animation

Paint a region, draw motion arrows, preview a loop, and export an animated GIF. The dense flow field, inverse warp, bilinear sampler, mask feathering, and temporal blending are implemented directly in NumPy. No trained model, GPU, or optical-flow library is needed.

![The Stillflow editor](results/figures/editor.png)

## Setup

```bash
python -m venv .venv
# Windows PowerShell:
.venv\Scripts\Activate.ps1
# macOS / Linux instead: source .venv/bin/activate
python -m pip install -r requirements.txt
python -m stillflow serve
```

Then open http://127.0.0.1:8000. Use `--port 8001` to change the port.

To render without the browser:

```bash
python -m stillflow render --example examples/river.json --output outputs/river.gif
python -m stillflow render --project my_image.stillflow.json --output outputs/my_image.gif
```

## Method

Arrows are turned into a dense displacement field by inverse-distance-weighted interpolation. Each frame is produced by backward warping with bilinear sampling. A two-phase cross-fade makes the loop continuous, and a feathered mask keeps pixels outside the painted region unchanged. Equations and implementation notes are in [docs/METHOD.md](docs/METHOD.md).

## Results

| River rapids | Cloud drift |
|---|---|
| ![River animation](results/gifs/river_full.gif) | ![Cloud animation](results/gifs/clouds_full.gif) |

Additional outputs: [waterfall](results/gifs/waterfall_full.gif), [procedural diagnostic](results/gifs/synthetic_full.gif), and [abrupt-reset river baseline](results/gifs/river_no_blend.gif).

| Case | Full render + encoding | Reset seam ratio | Blended seam ratio | Static max error |
|---|---:|---:|---:|---:|
| River | 4.41 s | 3.59 | 1.26 | 0 |
| Waterfall | 4.87 s | 7.88 | 0.96 | 0 |
| Clouds | 4.01 s | 9.55 | 0.72 | 0 |
| Synthetic | 2.40 s | 12.97 | 0.91 | 0 |

**42 numerical/API tests pass.** Measurements use the bundled 24-frame recipes. Full machine details and per-transition values are in [results/metrics.json](results/metrics.json).

![Loop comparison](results/figures/loop_comparison.png)

The seam ratio is last-to-first mean absolute difference divided by the median adjacent-frame difference, measured inside the painted region. It is a continuity diagnostic, **not a realism or perceptual-quality score**.

## Tests

```bash
python -m pip install -r requirements-dev.txt
python -m pytest
```

## Examples and image credits

The example photographs are **external public-domain photographs**; the procedural texture is original generated test data. Source credits and licensing are in [docs/example_sources.json](docs/example_sources.json).

## License

MIT. Photographs: public-domain NPS sources with individual credits in the source manifest.

## Acknowledgements

The prototype and documentation were developed with AI coding assistance. Team members should inspect, run, and understand the code and report their actual contributions. Commit timestamps describe the actual work; no fabricated week-long history or user-study results are included.
