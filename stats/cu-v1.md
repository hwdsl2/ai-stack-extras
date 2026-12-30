# Component Usage Counts

Last updated: `2026-12-30T09:21:29Z`

Counts are approximate GitHub release asset download counts, not unique users or active installs.
The `cpu`/`cuda` dimension is the Docker image variant, not measured runtime hardware use.
The CUDA-capable image variant table excludes CPU-only components: embeddings, litellm, and mcp.

## Totals

| Metric | Count |
|---|---:|
| all | 24108 |
| deploy | 17068 |
| upgrade | 7040 |

## By Component

| Name | Count |
|---|---:|
| docling | 1840 |
| embeddings | 669 |
| kokoro | 3147 |
| litellm | 604 |
| mcp | 820 |
| ollama | 663 |
| whisper | 15346 |
| whisperlive | 1019 |

## By Image Variant

| Name | Count |
|---|---:|
| cpu | 19377 |
| cuda | 4731 |

## By Image Variant (CUDA-Capable Components Only)

| Name | Count |
|---|---:|
| cpu | 17284 |
| cuda | 4731 |

## By Architecture

| Name | Count |
|---|---:|
| amd64 | 21716 |
| arm64 | 2340 |
| other | 52 |

## Raw Counters

| Asset | Count |
|---|---:|
| `cu-v1-whisper-deploy-cpu-amd64` | 7709 |
| `cu-v1-whisper-deploy-cpu-arm64` | 1321 |
| `cu-v1-whisper-deploy-cpu-other` | 2 |
| `cu-v1-whisper-deploy-cuda-amd64` | 1701 |
| `cu-v1-whisper-deploy-cuda-arm64` | 2 |
| `cu-v1-whisper-deploy-cuda-other` | 2 |
| `cu-v1-whisper-upgrade-cpu-amd64` | 2836 |
| `cu-v1-whisper-upgrade-cpu-arm64` | 376 |
| `cu-v1-whisper-upgrade-cpu-other` | 2 |
| `cu-v1-whisper-upgrade-cuda-amd64` | 1391 |
| `cu-v1-whisper-upgrade-cuda-arm64` | 2 |
| `cu-v1-whisper-upgrade-cuda-other` | 2 |
| `cu-v1-kokoro-deploy-cpu-amd64` | 1824 |
| `cu-v1-kokoro-deploy-cpu-arm64` | 51 |
| `cu-v1-kokoro-deploy-cpu-other` | 2 |
| `cu-v1-kokoro-deploy-cuda-amd64` | 451 |
| `cu-v1-kokoro-deploy-cuda-arm64` | 2 |
| `cu-v1-kokoro-deploy-cuda-other` | 2 |
| `cu-v1-kokoro-upgrade-cpu-amd64` | 547 |
| `cu-v1-kokoro-upgrade-cpu-arm64` | 25 |
| `cu-v1-kokoro-upgrade-cpu-other` | 2 |
| `cu-v1-kokoro-upgrade-cuda-amd64` | 237 |
| `cu-v1-kokoro-upgrade-cuda-arm64` | 2 |
| `cu-v1-kokoro-upgrade-cuda-other` | 2 |
| `cu-v1-docling-deploy-cpu-amd64` | 1047 |
| `cu-v1-docling-deploy-cpu-arm64` | 188 |
| `cu-v1-docling-deploy-cpu-other` | 2 |
| `cu-v1-docling-deploy-cuda-amd64` | 208 |
| `cu-v1-docling-deploy-cuda-arm64` | 2 |
| `cu-v1-docling-deploy-cuda-other` | 2 |
| `cu-v1-docling-upgrade-cpu-amd64` | 257 |
| `cu-v1-docling-upgrade-cpu-arm64` | 25 |
| `cu-v1-docling-upgrade-cpu-other` | 2 |
| `cu-v1-docling-upgrade-cuda-amd64` | 103 |
| `cu-v1-docling-upgrade-cuda-arm64` | 2 |
| `cu-v1-docling-upgrade-cuda-other` | 2 |
| `cu-v1-mcp-deploy-cpu-amd64` | 532 |
| `cu-v1-mcp-deploy-cpu-arm64` | 47 |
| `cu-v1-mcp-deploy-cpu-other` | 2 |
| `cu-v1-mcp-upgrade-cpu-amd64` | 214 |
| `cu-v1-mcp-upgrade-cpu-arm64` | 23 |
| `cu-v1-mcp-upgrade-cpu-other` | 2 |
| `cu-v1-embeddings-deploy-cpu-amd64` | 349 |
| `cu-v1-embeddings-deploy-cpu-arm64` | 92 |
| `cu-v1-embeddings-deploy-cpu-other` | 2 |
| `cu-v1-embeddings-upgrade-cpu-amd64` | 206 |
| `cu-v1-embeddings-upgrade-cpu-arm64` | 18 |
| `cu-v1-embeddings-upgrade-cpu-other` | 2 |
| `cu-v1-litellm-deploy-cpu-amd64` | 347 |
| `cu-v1-litellm-deploy-cpu-arm64` | 51 |
| `cu-v1-litellm-deploy-cpu-other` | 2 |
| `cu-v1-litellm-upgrade-cpu-amd64` | 182 |
| `cu-v1-litellm-upgrade-cpu-arm64` | 20 |
| `cu-v1-litellm-upgrade-cpu-other` | 2 |
| `cu-v1-ollama-deploy-cpu-amd64` | 256 |
| `cu-v1-ollama-deploy-cpu-arm64` | 30 |
| `cu-v1-ollama-deploy-cpu-other` | 2 |
| `cu-v1-ollama-deploy-cuda-amd64` | 125 |
| `cu-v1-ollama-deploy-cuda-arm64` | 2 |
| `cu-v1-ollama-deploy-cuda-other` | 2 |
| `cu-v1-ollama-upgrade-cpu-amd64` | 112 |
| `cu-v1-ollama-upgrade-cpu-arm64` | 7 |
| `cu-v1-ollama-upgrade-cpu-other` | 2 |
| `cu-v1-ollama-upgrade-cuda-amd64` | 121 |
| `cu-v1-ollama-upgrade-cuda-arm64` | 2 |
| `cu-v1-ollama-upgrade-cuda-other` | 2 |
| `cu-v1-whisperlive-deploy-cpu-amd64` | 480 |
| `cu-v1-whisperlive-deploy-cpu-arm64` | 31 |
| `cu-v1-whisperlive-deploy-cpu-other` | 2 |
| `cu-v1-whisperlive-deploy-cuda-amd64` | 192 |
| `cu-v1-whisperlive-deploy-cuda-arm64` | 2 |
| `cu-v1-whisperlive-deploy-cuda-other` | 2 |
| `cu-v1-whisperlive-upgrade-cpu-amd64` | 127 |
| `cu-v1-whisperlive-upgrade-cpu-arm64` | 15 |
| `cu-v1-whisperlive-upgrade-cpu-other` | 2 |
| `cu-v1-whisperlive-upgrade-cuda-amd64` | 162 |
| `cu-v1-whisperlive-upgrade-cuda-arm64` | 2 |
| `cu-v1-whisperlive-upgrade-cuda-other` | 2 |
