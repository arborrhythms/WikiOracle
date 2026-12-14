# Installation

## Requirements

| Requirement | Needed for | Notes |
|---|---|---|
| Git with submodule support | All workflows | Initialize on a fresh checkout |
| Python 3.12 and `make` | WikiOracle install/run | The tracked Makefile creates the shim venv with `python3.12` |
| `uv` | NanoChat environment | `make install` bootstraps it when absent |
| Pandoc + XeLaTeX | PDF documentation | Manual build also needs SVG conversion and the TeX template. Override `PD_TEMPLATE` if `/bits/projects/custom_template.tex` is absent |
| LibreOffice | MOC poster PDF export | Required by `make doc` only when the PPTX is newer than the checked-in PDF or the PDF is missing |
| AWS CLI | EC2 build host | Required only for `REMOTE_PROVIDER=ec2` workflows |
| Lambda Labs API key | Lambda build host | `./.lambda-api-key`, `LAMBDA_API_KEY_FILE`, or `LAMBDA_API_KEY` |
| SSH keys | Remote build/deploy | Lambda (`LAMBDA_KEY_FILE`), EC2 (`EC2_KEY_FILE`), and WikiOracle/Lightsail (`WO_KEY_FILE`) |
| Ignored `Makefile.local` | Private LAN/tunnel hooks | Holds machine-specific `up/down/sync/tunnel` targets |

## Local setup

Run these commands in a new checkout. `make install` **recreates** the shim’s `.venv` and syncs `nanochat/.venv`. Use `make install ARCH=gpu` for the GPU dependency set. BasicModel supplies the input guard even when a different provider answers.

```bash
git submodule update --init --recursive
make install
make run
```

Open `https://127.0.0.1:8888`. Check `/health` for Flask liveness. A working model requires a separate provider. The local TLS certificate may need to be trusted for development.

| Provider path | Prerequisite | Start |
|---|---|---|
| External | Choose a configured provider and supply its client key | Use Settings and the config editor |
| WikiOracle / NanoChat | Installed tokenizer and matching checkpoint, by default `sft` tag `d26` | `make nano_start`, then `make nano_status` |
| WikiOracle / BasicModel | [BasicModel environment and artifacts](../basicmodel/doc/Installation.md) | `make basic_start`, then `make basic_status` |
| NanoChat with online updates | Same checkpoint prerequisites and the [training configuration](Training.md) | Run the extension below on the free provider port |

To mount `/train`, run the extension in a separate terminal from the project root. Keep it on loopback. `make run_web` also invokes the extension but leaves host selection to the upstream parser, which defaults to all interfaces.

```bash
PYTHONPATH="$PWD/nanochat" NANOCHAT_BASE_DIR="$PWD/nanochat" \
  nanochat/.venv/bin/python bin/nanochat_ext.py --host 127.0.0.1 \
  --port 8000 --source sft --model-tag d26 --device-type cpu -d float32
```

For a stateless CLI smoke test with the local NanoChat provider, use a dedicated client file. The `-k` flag skips certificate verification for local testing.

```bash
.venv/bin/python bin/wo -k --file smoke.xml --provider WikiOracle --model nanochat \
  "Are dogs mammals?"
```

## Configuration and portability

The [baseline](../data/config.xml) selects stateless mode. Review the root override and [credential exposure](PrivacyAndSecurity.md) before serving. To keep server state, set `server.stateless` to false in the override, select a dedicated `WIKIORACLE_STATE_FILE` and restart without `--stateless`. Use a root `config.xml` so settings writes leave the shipped baseline intact. Match the CLI with `--stateful` and a separate `--file` for its XML copy. See [Config](Config.md) for precedence.

The CLI defaults to `state.xml` in its working directory in **both** modes. A stateless CLI replaces that file with the response state. Pointing it at a stateful server can replace a complete file with just a delta. Check `/server_info` before switching modes.

Server state path lookup prefers an explicit environment path, then an existing project-root `state.xml`, then `data/state.xml`. With neither file, the fallback is the project root. This matters when writing or importing because the shipped seed can otherwise become the target.

The following command merges **canonical** XML files into an existing local state file. Browser exports use a [different layout](State.md) and can lose data in this path. Back it up first. The one-shot CLI saves directly even when HTTP merge is disabled.

```bash
WIKIORACLE_STATE_FILE="$PWD/state.xml" .venv/bin/python bin/wikioracle.py merge \
  llm_*.xml
```

## Make targets

`make build` delegates to `train`. Local training delegates to BasicModel. `make all` runs installation, training and evaluation. For NanoChat alone, `make build_data` and `make build_tokenizer` prepare inputs.

### Training (`train_*`)

| Target                | Purpose                                               |
| --------------------- | ----------------------------------------------------- |
| `make train HOST=local` | BasicModel training pipeline                        |
| `make train HOST=build` | Launch remote GPU instance, copy repo, start training |
| `make nano_train`     | Full NanoChat pipeline: data + tokenizer + SFT model  |
| `make train_pretrain` | Pretrain base model (`ARCH=cpu\|gpu`)                 |
| `make train_finetune` | Supervised fine-tuning (`ARCH=cpu\|gpu`)              |
| `make train_deploy HOST=build`   | Launch remote instance, train, then deploy to WikiOracle |
| `make train_retrieve HOST=build` | Pull artifacts from build instance, terminate it         |
| `make train_ssh HOST=build`      | SSH into running build instance                           |
| `make train_status HOST=build`   | Check build instance state                                |
| `make train_logs HOST=build`     | Tail training log on build instance                       |

### Test / Evaluation (`test_*`)

| Target           | Purpose                          |
| ---------------- | -------------------------------- |
| `make test HOST=local`      | Run WikiOracle + BasicModel tests          |
| `make test_all HOST=local`  | Run WikiOracle + BasicModel `test_all` target |
| `make test_unit HOST=local` | Run unit tests                             |
| `make test_basicmodel HOST=local` | Run BasicModel tests                 |
| `make test_eval HOST=local` | Evaluate model (`ARCH=cpu\|gpu`)           |

### Run / Inference (`run_*`)

| Target            | Purpose                                  |
| ----------------- | ---------------------------------------- |
| `make run HOST=local`       | Start WikiOracle local shim (foreground) |
| `make run_debug HOST=local` | Start WikiOracle local shim (debug mode) |
| `make run_init HOST=local`  | Deletes root `state.xml` and `llm.xml`     |
| `make run_cli HOST=local`   | Chat with NanoChat directly (CLI)        |
| `make run_web HOST=local`   | Run the NanoChat web extension           |

### Sync (`sync_*`)

| Target                       | Purpose                                          |
| ---------------------------- | ------------------------------------------------ |
| `make sync HOST=local`       | Optional private sync hook from `Makefile.local` |
| `make sync HOST=remote`      | Sync app + checkpoints to/from production server |
| `make sync HOST=build`       | Deploy active remote training artifacts to WikiOracle |
| `make sync_checkpoint_pull`  | Pull fine-tuning weights from production         |
| `make sync_checkpoint_push`  | Push fine-tuning weights to production            |

### Service control (`nano_*`, `wo_*`, `basic_*`)

NanoChat, WikiOracle, and BasicModel support local (PID file + background process) and remote (`systemctl`) service control through `HOST=local|remote`. The `sync` target additionally accepts `HOST=build` to deploy artifacts from an active training host. Training uses `HOST=local|build`, while run/test entry points are local-only. BasicModel's OpenAI-compatible inference service runs on port 8001 by default.

Private LAN orchestration, developer-machine sync, and local service tunnel setup are intentionally excluded from the tracked Makefile. Put those workflows in an ignored `Makefile.local`; the public Makefile includes it automatically when present and otherwise emits clear stub messages for private hooks.

| Target                                           | Purpose                          |
| ------------------------------------------------ | -------------------------------- |
| `make nano_start` / `nano_stop` / `nano_restart` | Manage local or remote NanoChat  |
| `make nano_status` / `nano_logs`                 | Check NanoChat PID/service state |
| `make wo_start` / `wo_stop` / `wo_restart`       | Manage local or remote WikiOracle |
| `make wo_status` / `wo_logs`                     | Check WikiOracle PID/service state |
| `make basic_start` / `basic_stop` / `basic_restart` | Manage local or remote BasicModel |
| `make basic_status` / `basic_logs`               | Check BasicModel service/embeddings and logs |

### Other targets

| Target                          | Purpose                              |
| ------------------------------- | ------------------------------------ |
| `make openclaw_setup`, `make openclaw_run`, `make openclaw_test` | OpenClaw extension management     |
| `make WikiOracle.pdf`           | Rebuild the assembled WikiOracle manual only |
| `make doc`                      | Rebuild WikiOracle/BasicModel docs, the NanoChat report, and the MOC poster PDF when stale |
| `make clean`      | Remove NanoChat caches and files under `output/` |

### Key overridable variables

| Variable    | Default | Purpose                                                 |
| ----------- | ------- | ------------------------------------------------------- |
| `ARCH`      | `cpu`   | Target architecture (`cpu` or `gpu`)                    |
| `HOST`      | `local` | Target host for `up`/`down`/`nano_*`/`wo_*`             |
| `NANO_MODEL_TAG` | `d26` | NanoChat checkpoint tag used by `nano_start` / `nano_restart` |
| `NANO_SOURCE` | `sft` | NanoChat input family passed to `scripts.chat_web`      |
| `NANO_DTYPE` | `float32` | NanoChat inference dtype                              |
| `NANO_DEVICE_TYPE` | `cpu` | NanoChat device type (`cpu` or `cuda`)             |
| `NANO_PORT` | `8000`  | NanoChat server port                                    |
| `WO_BIND_HOST` | `127.0.0.1` | WikiOracle bind host                             |
| `WO_PORT`   | `8888`  | WikiOracle server port                                  |
| `NPROC`     | `1`     | GPUs per node for torchrun                              |
