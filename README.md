# HiggsfieldAPI-CLI

HiggsfieldAPI-CLI is a compact, SDK-backed command-line client for generating and managing Higgsfield image and video requests. It supports local media uploads, request polling, cancellation, optional cost estimates, preset discovery, safe output downloads, and JSON output for shell scripts and coding agents.

Version `v0.2.1` supports the following models in both the CLI and MCP server.

- Images: Marketing Studio, Grok Imagine 2, Soul 2, Ideogram 4, Muse Image 2.0, and Kling Image 4.0.
- Video: Seedance 2.0, Seedance 2.5, Cinema Studio 4.0, Kling 3.0 Standard, Muse Video 2.0, Happy Wan, and Kling 4.0.

The exact workflow-specific options are listed in the command help and described in the model sections below.

`HiggsfieldAPI-CLI-sdk.py` is a single-file, Python 3.11+ command-line client for selected Higgsfield image and video APIs. It uses the official `higgsfield-client` package and is designed for terminals, shell scripts, and coding agents. The project is developed and tested with Python 3.14; the filename retains the historical `-sdk` suffix for compatibility.

The repository also includes a standalone Python 3.12+ MCP server in `HiggsfieldAPI-MCP.py`. It reuses the CLI's validated request builders and SDK adapter, and supports Streamable HTTP for LiteLLM MCP Gateway or other MCP clients, plus stdio for local clients. See the [MCP quick start](#mcp-server) and the [complete MCP guide](docs/MCP.md).

Copyright (c) 2026 Richard Knuchel. Licensed under the BSD 2-Clause License; see [LICENSE](LICENSE).

## Requirements and credentials

Use Python 3.11 or newer on Windows, macOS, or Linux. The test matrix covers Python 3.11 through 3.14. Install the official package:

```sh
python -m pip install -r requirements-sdk.txt
```

The requirement pins the supported SDK series (`higgsfield-client>=0.2,<0.3`). The examples use `py` on Windows and `python3` elsewhere; use `python` if that is your local command.

Higgsfield provides the API key as one value in the form `ID:SECRET`. Split that value at the separator: put the part before `:` in `HF_API_KEY_ID` and the part after `:` in `HF_API_KEY_SECRET`. Do not search for a separate ID or put the complete `ID:SECRET` value into either variable.

Set the two credential parts with process environment variables:

```sh
export HF_API_KEY_ID="your-key-id"
export HF_API_KEY_SECRET="your-key-secret"
```

PowerShell:

```powershell
$env:HF_API_KEY_ID = "your-key-id"
$env:HF_API_KEY_SECRET = "your-key-secret"
```

Alternatively copy `.env.example` to `.env` (`cp .env.example .env`, or `Copy-Item .env.example .env`) and edit it. By default the CLI resolves this `.env` next to `HiggsfieldAPI-CLI-sdk.py`, independent of the current working directory; use `--env-file PATH` for an intentional alternate file. An explicit path must point to an existing regular file, even when process variables supply the credentials; otherwise credential loading fails with a configuration error (exit code `2`). The default `.env` is optional when process variables supply the credentials. Process variables override the selected `.env`. `.env` contains secrets and is ignored by Git; `.env.example` has placeholders only. Do not put secrets in scripts unless you understand their exposure risk.

The CLI reads a deliberately small `.env` subset: blank lines, full-line `#` comments, and `NAME=value` assignments. Values may use matching single or double quotes. `export NAME=value` is not recognized and inline comments are not stripped; malformed lines abort the command with a validation error. See `parse_env_file()` in `HiggsfieldAPI-CLI-sdk.py` for the exact parser behavior.

## CLI usage

Start with `py HiggsfieldAPI-CLI-sdk.py -h` (or `python HiggsfieldAPI-CLI-sdk.py -h`). Common options may be placed before the command, after `image`/`video`, or on a workflow leaf: `--env-file FILE`, `--json`, `--no-wait`, `--timeout`, `--poll-interval`, `--http-timeout`, `--download-timeout`, `--max-download-size`, `--max-input-file-size`, `--estimate-only`, `--no-download`, `--output-dir DIR`, `--overwrite`, `--params-json FILE`, and `--debug`. Explicit workflow fields take precedence over imported JSON fields.

Print the current release version with `py HiggsfieldAPI-CLI-sdk.py --version` (or `python HiggsfieldAPI-CLI-sdk.py --version`).

`--http-timeout` controls SDK API calls and uploads (default: 90 seconds). `--download-timeout` controls output downloads separately (default: 300 seconds), so large artifacts have a more practical read-time allowance. Downloads stream to disk and are capped at 2 GiB by default; use `--max-download-size 0` to disable the cap or set another byte limit. All values are configurable per invocation.

Human-readable generation output includes `Request ID: ...`, including for `--no-wait`, so the request can be resumed with the `status` command. `--debug` adds only the unexpected exception class to catch-all diagnostics; it does not print raw exception details or credentials.

```sh
py HiggsfieldAPI-CLI-sdk.py image grok-image-2 --prompt-file prompt.txt --quality medium --resolution 2k --aspect-ratio 16:9
```

The CLI joins `HF_API_KEY_ID` and `HF_API_KEY_SECRET` back into the official SDK's `api_key="key-id:key-secret"` constructor argument. It does not print or persist credentials.

By default, requests use `https://api.higgsfield.ai`. An optional `HF_API_BASE_URL` override is read only from the trusted process environment, not from `.env`; it must be an HTTPS URL with a host and no embedded credentials, query, or fragment. When it differs from the default, the CLI warns that the SDK will send the API key to that endpoint. Set it only for a deliberately trusted compatible service.

### Image workflows

```sh
py HiggsfieldAPI-CLI-sdk.py image marketing-studio --prompt "Product on marble" --resolution 2k
py HiggsfieldAPI-CLI-sdk.py image marketing-studio --prompt "Campaign image" --enhance-prompt --preset-id PRESET_UUID --image ./product.png
py HiggsfieldAPI-CLI-sdk.py image grok-image-2 --prompt "Refine this product" --image ./product.png --quality medium --resolution 2k
py HiggsfieldAPI-CLI-sdk.py image soul2 --prompt "Fashion editorial portrait" --resolution 1080p --batch-size 4
py HiggsfieldAPI-CLI-sdk.py image ideogram4 --prompt "A precise product label" --rendering-speed QUALITY --aspect-ratio 3:2
```

Marketing Studio supports `quality` (`low|medium|high`), `moderation` (`auto|low`), `resolution` (`1k|2k|4k`), all documented aspect ratios, up to 16 editing images, and enhanced mode with one or two images plus `preset_id`. Grok supports `quality` (`low|medium`), `resolution` (`1k|2k`), all documented aspect ratios, and optional repeated `--image` inputs. Soul 2 supports optional `seed`, `style_id`, `batch_size` (`1|4`), `resolution` (`720p|1080p`), aspect ratio, and prompt enhancement. Ideogram 4.0 supports one optional input image, image influence (`1–100`), rendering speed (`TURBO|DEFAULT|QUALITY`), and its documented aspect ratios.

### Seedance workflows

Seedance 2.0:

```sh
py HiggsfieldAPI-CLI-sdk.py video seedance-2 text --prompt "A coastal tracking shot" --duration 5 --resolution 720p
py HiggsfieldAPI-CLI-sdk.py video seedance-2 image --image ./start.jpg --end-image ./end.jpg --prompt "Animate gently"
py HiggsfieldAPI-CLI-sdk.py video seedance-2 reference --prompt "A cinematic transformation" --image-ref a.jpg --video-ref motion.mp4 --audio-ref sound.wav
```

Seedance 2.5:

```sh
py HiggsfieldAPI-CLI-sdk.py video seedance-2.5 text --prompt "A coastal tracking shot" --duration 10 --output-format mp4
py HiggsfieldAPI-CLI-sdk.py video seedance-2.5 image --image ./start.jpg --end-image ./end.jpg
py HiggsfieldAPI-CLI-sdk.py video seedance-2.5 reference --image-ref character.jpg --video-ref motion.mp4
py HiggsfieldAPI-CLI-sdk.py video seedance-2.5 edit --video ./source.mp4 --prompt "Change the lighting"
py HiggsfieldAPI-CLI-sdk.py video seedance-2.5 extend --video ./source.mp4 --prompt "Continue the camera move" --duration 5
```

Seedance 2.0 accepts 4–15 seconds, 480p/720p/1080p/4k, and image/video/audio reference limits of 9/3/3. Seedance 2.5 accepts 4–30 seconds, 480p/720p, `mp4|mov`, and reference limits of 30 images, 10 videos, and 10 audio files. Edit omits duration; extend includes it. Local media is uploaded through the documented presigned URL flow; HTTPS URLs are used directly. Supported local types are JPEG/JPG, PNG, WebP, GIF, MP4, and WAV.

Cinema Studio 4.0 and Kling 3.0 Standard:

```sh
py HiggsfieldAPI-CLI-sdk.py video cinema-studio-4.0 text --prompt "A cinematic tracking shot" --duration 10 --resolution 720p
py HiggsfieldAPI-CLI-sdk.py video cinema-studio-4.0 reference --prompt "A character enters the room" --image-ref ./character.jpg --duration 8
py HiggsfieldAPI-CLI-sdk.py video kling-3.0-standard text --prompt "A coastal tracking shot" --duration 5 --aspect-ratio 16:9
py HiggsfieldAPI-CLI-sdk.py video kling-3.0-standard image --image ./start.jpg --duration 5 --no-generate-audio
```

Cinema Studio 4.0 supports 480p/720p, 16:9, native audio, and `--duration` from 4–30 seconds with up to 30 image/video references. Kling 3.0 Standard supports text-to-video and image-to-video, `--duration` from 3–15 seconds, aspect ratios `16:9|9:16|1:1` for text-to-video, optional sound, CFG scale, multi-shot mode, and an optional last image for image-to-video. The `--duration` help text shows each model's range in seconds.

### Muse, Happy Wan, and Kling 4 workflows

| Model command | Workflows | Controls and limits |
| --- | --- | --- |
| `image muse-image-2.0` | `text`, `edit` | 1K or 2K, aspect ratio, up to 10 input images for edits |
| `image kling-image-4.0` | `text`, `edit`, `text-series`, `edit-series` | 2K, 4K, or 8K, aspect ratio, up to 10 images for edits, 2–10 outputs for series |
| `video muse-video-2.0` | `text`, `reference`, `edit`, `extend` | 720p, 4–30 seconds, aspect ratio. Reference and extend accept up to 20 images, 5 videos, and 5 audio clips. Edit accepts image references. |
| `video happy-wan` | `text`, `image`, `reference`, `edit`, `extend` | 480p–1080p, 2–45 seconds, optional generated audio. Image accepts either or both keyframes. Reference accepts up to 50 images, 10 videos, and 10 audio clips. Edit follows the source duration and accepts image and audio references. |
| `video kling-4.0` | `text`, `image`, `reference`, `edit` | 720p, 1080p, or 4K, 3–30 seconds, explicit 1080p or 4K for HDR. Image accepts up to eight middle keyframes. Reference and edit accept image and video references, frame inputs, and saved element IDs. |

Use `--help` on a workflow for its available flags. Media options accept URLs or local files. For a series, describe the sequence in the prompt and specify `--series-amount`.

```bash
py HiggsfieldAPI-CLI-sdk.py image muse-image-2.0 edit --image ./input.jpg --prompt "Turn the lantern into stained glass"
py HiggsfieldAPI-CLI-sdk.py image kling-image-4.0 text-series --series-amount 4 --prompt "Four views of a seaside cafe"
py HiggsfieldAPI-CLI-sdk.py video muse-video-2.0 extend --video ./source.mp4 --duration 8 --prompt "Follow the boat downstream"
py HiggsfieldAPI-CLI-sdk.py video happy-wan image --end-image ./end.jpg --prompt "Reveal the coastline" --no-generate-audio
py HiggsfieldAPI-CLI-sdk.py video kling-4.0 image --image ./start.jpg --middle-image ./mid.jpg --end-image ./end.jpg --resolution 1080p
```

Higgsfield lists the available workflows in its model catalog. [Muse Image 2.0](https://open.higgsfield.ai/models/meta/muse-image-2.0/text-to-image/playground) · [Kling Image 4.0](https://open.higgsfield.ai/models/kling-image/v4.0/text-to-image/playground) · [Muse Video 2.0](https://open.higgsfield.ai/models/meta/muse-video-2.0/text-to-video/playground) · [Happy Wan](https://open.higgsfield.ai/models/alibaba/happy-wan/text-to-video/playground) · [Kling 4.0](https://open.higgsfield.ai/models/kling-video/v4.0/reference-to-video/playground)

Prompts can come from `--prompt`, `--prompt-file prompt.txt`, or `--prompt -` for stdin. Conflicting prompt sources are rejected.

`--prompt-file` and `--params-json` intentionally allow arbitrary local paths, including absolute paths and agent-created temporary files, and send their contents to Higgsfield as part of the request. Review those paths carefully when an agent supplies them; do not point them at credentials, private documents, or other sensitive files. Text inputs are limited to 1 MiB by default; use `--max-input-file-size BYTES` or `0` for a deliberate override. `--prompt-file -` reads from stdin and is not a filesystem path.

## Repository layout and maintenance

```text
HiggsfieldAPI-CLI-sdk.py              Supported single-file CLI
HiggsfieldAPI-MCP.py                  Standalone MCP server and LiteLLM callback
test_higgsfield_cli_sdk.py            Deterministic mocked CLI tests
test_higgsfield_mcp.py                Deterministic mocked MCP tests
test_offline_suite.py                 Network-blocked combined acceptance runner
requirements-sdk.txt                  Runtime dependency declaration
requirements-mcp.txt                  MCP SDK dependency plus SDK requirements
docs/MCP.md                           MCP installation, tools, security, and LiteLLM guide
.codex/.claude/.cline/skills/         Synchronized asset-generation guidance
AGENTS.md                             Repository and contribution conventions
CLAUDE.md                             Claude Code repository pointer
```

Clone and verify the project with:

```sh
git clone <REPOSITORY_URL> HiggsfieldAPI-CLI
cd HiggsfieldAPI-CLI
python -m pip install -r requirements-dev.txt
python -m py_compile HiggsfieldAPI-CLI-sdk.py HiggsfieldAPI-MCP.py
python test_offline_suite.py
```

The repository is maintained as a compact SDK-backed CLI. Changes should preserve JSON stdout purity, keep paid API calls out of tests, update the relevant skill copies together, and include focused tests and documentation for user-visible behavior. See [AGENTS.md](AGENTS.md) before changing the CLI or agent integrations.

### Troubleshooting

- Credentials rejected: confirm the exact `HF_API_KEY_ID` and `HF_API_KEY_SECRET` names, check for whitespace or malformed `.env` lines, and remember that process variables override `.env`. Never print the secret while debugging.
- Estimate returns 404/405: the optional estimate route is unavailable for that model/account. Normal generation warns and continues without an estimate; `--estimate-only` returns `error.type: "estimate_unavailable"` with exit code `12`.
- A request times out locally: do not submit it again. Keep the returned `request_id` and resume with `status REQUEST_ID --watch`.

## Requests, costs, outputs, and agents

Accepted generations return a `request_id`. The CLI polls from two seconds up to ten seconds with jitter until `completed`, `failed`, `nsfw`, or `canceled`. Use `--no-wait`, `status REQUEST_ID`, `status REQUEST_ID --watch`, or `cancel REQUEST_ID` for lifecycle control. Completed output is downloaded by default to the current directory with collision-safe names; use `--no-download`, `--output-dir`, or `--overwrite` to change this.

The CLI tries the estimate route (`/estimate` plus the model endpoint) before submission. If that optional route is unavailable, normal generation continues with a warning. `--estimate-only` requests an estimate without submitting generation and reports an error if the estimate is unavailable. The CLI reports estimates in `estimated_cost` and uses the provider's authoritative `charged_cost` field when present. Check the terminal request status after asking to cancel.

The client uses the official SDK's submit/status/cancel/upload operations. Because the public SDK does not expose a dedicated estimate method, estimate support uses the SDK's authenticated transport when available and otherwise reports the estimate as unavailable without submitting generation. The CLI currently supports the pinned `higgsfield-client>=0.2,<0.3` series and fails early with an actionable configuration error if an incompatible SDK is installed or its private transport is unavailable.

For agents, add `--json`: stdout contains exactly one JSON object and diagnostics go to stderr. The per-command success shapes are:

| Command/result | Stable JSON fields |
| --- | --- |
| `image ...`, `video ...` completed | `ok`, `model`, `workflow`, `request_id`, `status`, `estimated_cost`, `charged_cost`, `remaining_credits`, `outputs` |
| `image ...`, `video ... --no-wait` | `ok`, `model`, `workflow`, `request_id`, `status`, `estimated_cost`, `charged_cost`, `remaining_credits` |
| `image ...`, `video ... --estimate-only` | `ok`, `model`, `workflow`, `status: "estimate_only"`, `request_id: null`, `estimated_cost`, `charged_cost: null`, `remaining_credits` |
| `status [--watch]` | `ok`, `request_id`, `status`, `estimated_cost`, `charged_cost`, `remaining_credits`, `outputs` |
| `cancel` | `ok`, `request_id`, `status: "canceled"`, `remaining_credits` |
| `presets` | `ok`, `items`, `total`, `cursor`, `remaining_credits` |
| `credits` | `ok`, `supported`, `remaining_credits`, `message` |
| Any failed command | `ok: false`, `error.type`, `error.message`; API failures may also include `http_status`, `request_id`, and `correlation_id` |

`remaining_credits` is always `null`; the public API does not document an authenticated account-balance endpoint. `presets` supports `--search`, `--size`, `--cursor`, and `--all`.

Exit codes: `0` success, `2` CLI/input validation or configuration, `3` authentication, `4` insufficient credits, `5` API/unavailable service, `6` generation failure, `7` moderation, `8` polling timeout, `9` network failure, `10` canceled request, `11` concurrency limit, `12` estimate unavailable during `--estimate-only`, `130` interrupted by the user.

Error types are `validation`, `configuration`, `authentication`, `credits`, `api`, `concurrency`, `generation`, `moderation`, `timeout`, `network`, `canceled`, `interrupted`, and `estimate_unavailable`. HTTP 400 responses mentioning concurrency are classified as `concurrency`; HTTP 403 responses are classified as credits only when their detail mentions credit, balance, or quota. Unavailable estimates use `estimate_unavailable`/12 and are distinct from genuine API failures/5; normal generation continues without an estimate.

### Generation failure versus timeout

`Generation failed` means Higgsfield has accepted the request and later returned the terminal API status `failed`. The CLI reports this as `error.type: "generation"` with exit code `6`; the API's `error` detail is preserved when available.

A local wait timeout is different. If the request remains `queued` or `in_progress` longer than `--timeout` (default: 1800 seconds), the CLI stops polling and reports `error.type: "timeout"` with exit code `8`. A network transport timeout is also reported as a timeout, while the server-side generation failure is never caused by the CLI polling deadline. Use `--no-wait` to return the `request_id` immediately, then continue later with `status REQUEST_ID --watch --timeout 3600`. HTTP request timeouts are controlled independently by `--http-timeout` and `--download-timeout`. Pressing Ctrl-C during polling reports `interrupted` with exit code `130` and includes the known request ID.

### CLI workflow for coding agents

The most reliable agent interface is `--json` plus a dedicated output directory. Agents should keep credentials in `.env` or the process environment, put long prompts in a UTF-8 file, and read `outputs[].file` from the JSON result instead of parsing human progress text.

For a short direct prompt:

```powershell
py .\HiggsfieldAPI-CLI-sdk.py image grok-image-2 `
  --prompt "Photorealistic panoramic sunset landscape over alpine mountains, warm cinematic light" `
  --quality medium --resolution 2k --aspect-ratio 16:9 `
  --output-dir .\output --json
```

For a longer prompt, write the prompt file and pass it to the CLI:

```powershell
@'
Photorealistic panoramic sunset landscape over alpine mountains,
golden-hour light, realistic atmospheric haze, natural colors,
wide cinematic composition, no text, no watermark.
'@ | Set-Content -Encoding utf8 .\prompt.txt

py .\HiggsfieldAPI-CLI-sdk.py image grok-image-2 `
  --prompt-file .\prompt.txt --quality medium --resolution 2k `
  --aspect-ratio 16:9 --output-dir .\output --json
```

For long-running video generation, submit without waiting, capture the JSON `request_id`, and ask the agent to resume polling:

```powershell
$job = py .\HiggsfieldAPI-CLI-sdk.py video seedance-2.5 text `
  --prompt-file .\video-prompt.txt --duration 10 --output-format mp4 `
  --output-dir .\output --no-wait --json | ConvertFrom-Json

py .\HiggsfieldAPI-CLI-sdk.py status $job.request_id `
  --watch --timeout 3600 --output-dir .\output --json
```

For one image per request, use the `text` workflow for Muse Image 2.0 or Kling Image 4.0. To keep each source prompt with its image, put `prompt.txt` in the chosen output directory and point `--prompt-file` and `--output-dir` there.

### Reuse the Higgsfield skills in another project

Codex, Claude Code, and Cline each have copies of two skills. Copy the relevant skill folders into the destination agent's skills directory and keep the three copies of each skill identical.

- **`higgsfield-asset-generation`** uses the CLI. Make `HiggsfieldAPI-CLI-sdk.py` and its SDK dependency available to the agent. The default `.env` resolves beside the script.
- **`higgsfield-mcp-asset-generation`** uses a configured MCP connection. Copy it into the same agent skills directory and select it for requests that specify MCP. The agent can discover tools and schemas on the connected server. [MCP setup and tool reference](docs/MCP.md)

| Agent | Project skills directory | Repository instructions |
| --- | --- | --- |
| Codex | `.codex/skills/` | [AGENTS.md.example](AGENTS.md.example) |
| Claude Code | `.claude/skills/` | [CLAUDE.md](CLAUDE.md) |
| Cline | `.cline/skills/` | Optional pointer in `.clinerules/higgsfield.md` |

For each selected skill, preserve the `<skill-name>/SKILL.md` structure under that directory. Use the CLI skill for ordinary Higgsfield asset requests and the MCP skill when the request specifies MCP. Keep credentials and generated media out of version control.

## Testing and safety

After installing `requirements-dev.txt`, run the mocked CLI and MCP suites with external networking blocked:

```sh
python test_offline_suite.py
python -m py_compile HiggsfieldAPI-CLI-sdk.py HiggsfieldAPI-MCP.py
```

The test suite uses mocked provider operations and temporary files. It requires no account, credentials, or credits.

## Provider compatibility

The command help shows what the local CLI accepts. For Kling 4.0, Higgsfield's Playground describes 4K, HDR, and saved elements, while the reference-to-video API parameter table lists 720p and 1080p and calls for an image or video reference. Provider support for the additional combinations is unverified. The public API does not document a remaining-credit endpoint. [Kling 4.0 Playground](https://open.higgsfield.ai/models/kling-video/v4.0/reference-to-video/playground) · [Reference-to-video API](https://open.higgsfield.ai/models/kling-video/v4.0/reference-to-video/api-reference)

Supported workflows cover base Happy Wan and Kling 4.0. Happy Wan Prime and Kling 4.0 Flash have separate endpoints outside the current model catalog. The Muse workflows omit the Higgsfield web app's output-count controls and Muse Video Recreate Presets. [Happy Wan catalog](https://open.higgsfield.ai/models/alibaba/happy-wan/text-to-video/playground) · [Kling 4.0 catalog](https://open.higgsfield.ai/models/kling-video/v4.0/reference-to-video/playground) · [Muse web features](https://higgsfield.ai/creator-hub/help-center/ai-models/how-do-i-use-muse)

## MCP server

The standalone `HiggsfieldAPI-MCP.py` server exposes the CLI's Higgsfield workflows as typed MCP tools. It uses Streamable HTTP at `http://127.0.0.1:8765/mcp` by default, supports stdio for local MCP clients, submits paid generations asynchronously, and reuses the CLI's request validation and SDK integration. Full workflow and tool details are in [docs/MCP.md](docs/MCP.md).

Install on FreeBSD or Linux with Python 3.12+:

```sh
python3 -m pip install -r requirements-mcp.txt
python3 HiggsfieldAPI-MCP.py --transport http --host 127.0.0.1 --port 8765
```

For a supervised FreeBSD service, see the [FreeBSD rc.d setup](contrib/freebsd/README.md).

On Windows PowerShell:

```powershell
py -m pip install -r requirements-mcp.txt
py .\HiggsfieldAPI-MCP.py --transport http --host 127.0.0.1 --port 8765
```

For stdio clients, use `python3 HiggsfieldAPI-MCP.py --transport stdio` (or `py .\HiggsfieldAPI-MCP.py --transport stdio` on Windows). Set `HF_API_KEY_ID` and `HF_API_KEY_SECRET` in the server process environment or use the same trusted `.env` behavior as the CLI. The HTTP bearer variable `HIGGSFIELD_MCP_BEARER_TOKEN` must be set in the process environment and is not loaded from `.env`. HTTP binds to loopback by default. Configure one or more `--input-dir` roots to permit local file uploads; with no roots, local input paths are rejected. Prompt files and media uploads use the 1 MiB default input size cap (`--max-input-file-size`, configurable up to 2 GiB). Downloads go to `outputs/mcp` by default and are reported as server-local paths.

The server exposes generation workflows and matching estimate tools, plus status, wait, result retrieval, cancellation, presets, credits capability, and local media upload. Preset page size is limited to 1–1000. Every model and workflow is listed in [docs/MCP.md](docs/MCP.md).

LiteLLM MCP Gateway quick setup uses two separate processes. The MCP server and `requirements-mcp.txt` run in the Python environment with MCP SDK 1.x. The LiteLLM gateway remains in its own supported environment and MCP SDK dependency set; do not install `requirements-mcp.txt` into that environment or downgrade its MCP package. Put both `HiggsfieldAPI-MCP.py` and `HiggsfieldAPI-CLI-sdk.py` next to the LiteLLM YAML config so the callback can load the same server source file:

```yaml
mcp_servers:
  higgsfield:
    url: "http://127.0.0.1:8765/mcp"
    transport: "http"
    auth_type: "bearer_token"
    auth_value: os.environ/HIGGSFIELD_MCP_BEARER_TOKEN
    description: "Higgsfield generation and request management"

litellm_settings:
  callbacks:
    - HiggsfieldAPI-MCP.higgsfield_cost_tracker
```

Run the MCP server with optional accounting enabled:

```sh
python3 HiggsfieldAPI-MCP.py --transport http --litellm-costs
```

Then start LiteLLM from its existing environment:

```sh
litellm --config litellm.yaml --num_workers 1
```

Set `HF_MCP_LITELLM_SERVER=higgsfield` to match the LiteLLM server alias. Set `HF_MCP_ACCOUNTING_DB` to a durable SQLite path shared by LiteLLM gateway workers; the MCP service does not write the ledger. By default it is `outputs/mcp/higgsfield-mcp-accounting.sqlite3` beside the server source. Only the originating LiteLLM key hash can claim a generation's charge. If the submission callback has no key context, accounting is skipped. A crash after ledger claim but before the gateway persists spend can lose a booking; this is not exactly-once accounting. Scalar actual charges retain unknown currency and are never billed as USD; credits-only charges remain credits, with no USD conversion. Estimates are never booked as actual charges.

Use this only on a trusted private network or behind an authenticated TLS reverse proxy. For public-facing deployments, apply network access control, authentication, and outbound firewall policy. The server rejects private IP literal media URLs, but DNS rebinding and provider-side URL fetches still require egress controls at the network boundary. Keep reverse proxy buffering disabled for Streamable HTTP and allow long-lived requests. FreeBSD dependency wheels may require a compiler toolchain; FreeBSD runtime verification has not been claimed.

Final verification ran 65 tests (34 CLI and 31 MCP) with no skips on Windows using Python 3.14. Automated offline verification blocks outbound DNS and sockets:

```sh
python test_offline_suite.py
python -m py_compile HiggsfieldAPI-CLI-sdk.py HiggsfieldAPI-MCP.py
```

MCP installation, tools, input/output controls, cost lifecycle, LiteLLM limitations, and a reverse-proxy configuration example are documented in [docs/MCP.md](docs/MCP.md).
