# Moment2Action

Moment2Action is an edge-AI inference framework. It chains streaming stages
(object detection, image classification, LLM and VLM reasoning) into pipelines
and measures end-to-end latency and accuracy across CPU, GPU and NPU backends,
with Qualcomm QCS6490 as the main on-device target. The `m2a` CLI manages
models, the model cache and the Qualcomm QAIRT SDK. Target applications are
described in [docs/applications.md](docs/applications.md).

## Install

Requirements: Linux x86_64 (the lockfile resolves for Linux only), and
[uv](https://docs.astral.sh/uv/). uv installs Python 3.10 from `.python-version`.

```bash
git clone https://github.com/kpatherya/moment-to-action.git
cd moment-to-action
uv sync --frozen
```

This installs the locked dependencies plus the `host` and `yolo-export` extras
and the dev tools (369 packages; the environment is about 9 GB because of
PyTorch, TensorFlow and the QAIRT tooling). `detectron2` is built from a pinned
Git commit.

Optional: `just setup` runs the same sync and installs the pre-commit hooks.
It needs [`just`](https://just.systems) (for example `cargo install just`).

## Minimal run

```bash
uv run m2a --help          # lists the cache, config, model, qairt and read-power commands
uv run m2a model list      # model registry and download status
uv run pytest -m unit      # 1492 passed in about 30 s on a 4-core CPU
uv run pytest -m integration   # 1 passed (draws detections onto a test image)
```

Running a model on one image:

```bash
uv run m2a model run mobilenet_v2 images/happy.jpg --backend cpu
uv run m2a model run yolo_v8 images/pedestrian.jpg --backend cpu --format image --output out.jpg
```

These commands download weights on first use (from the Hugging Face repo
`llamas-lab/m2a-models`, or from Ultralytics for `yolo_v8`) into
`~/.cache/MomentToAction`. They were not verified in the reproducibility audit
because the test machine could not reach Hugging Face.

## Reproducing benchmarks

The benchmark scripts are in `bench/`:

| Script | What it measures | Needs |
| --- | --- | --- |
| `bench/benchmark_detectors.py` | detectors on a COCO val2017 subset (AP50, latency) | downloads COCO val2017 images and models; NPU needs `QAI_HUB_API_TOKEN` |
| `bench/benchmark_llms.py` | LLM decision latency and accuracy on synthetic scenes | GGUF models, `llama-server` |
| `bench/benchmark_vlms.py` | VLMs on the same scenes | GGUF models, `llama-server` |
| `bench/benchmark_real.py` | detector + LLM and VLM pipelines on the clips in `bench/data/videos` | GGUF models, `llama-server` |
| `bench/merge_results.py` | merges result files | |

Run any of them with `uv run python bench/<script>.py --help` for options.

- LLM and VLM stages call a llama.cpp `llama-server` binary. Set its path with
  `uv run m2a config llama_server_path /path/to/llama-server` (default
  `/opt/llm/llama-server`). `scripts/build_opencl_llamacpp.sh` builds an
  OpenCL version for the device.
- NPU and DLC variants (`--variant qcs6490`) need a QCS6490 device and the
  QAIRT SDK (`uv run m2a qairt install`). `m2a model convert-aihub` needs a
  Qualcomm AI Hub account.
- Pass `--seed` to `m2a` to fix the random seed; otherwise one is drawn and logged.
- Not verified in the audit: every benchmark, model downloads, and anything
  on NPU or GPU.

Earlier results are in `docs/presentations/`.

## Repository layout

```
src/moment_to_action/
  app/          Moment2Action entry point and pipeline builder (see docs/app.md)
  stages/       image, audio, LLM and VLM pipeline stages
  models/       model registry, downloads and model wrappers
  hardware/     Platform and compute backends (CPU, GPU, NPU, QCS6490)
  qairt/        QAIRT SDK install and environment
  sensors/      camera and file inputs
  prompting/    prompt templates and grammars
  metrics/      timing and resource metrics
  paths/        cache, data and log locations (see docs/paths.md)
  _cli/         the m2a command
bench/          benchmark scripts and annotated test clips
scripts/        model export and conversion helpers
trace_viz/      browser viewer for metrics_report.json
tests/          unit and integration tests
```

## Contributing

1. Branch off `main` as `<your_name>/<feature_name>` (for example `nikola/add-logging`).
2. Include tests. The project keeps 100% coverage of `src/`.
3. Run `just lint` and `just test`, then open a PR to `main` using the template.
4. Merge with a squash commit once CI passes and the PR is approved.

## License

No license file is included yet.
