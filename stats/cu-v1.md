# Component Usage Counts

Last updated: `2026-12-04T03:12:24Z`

Counts are approximate GitHub release asset download counts, not unique users or active installs.
The `cpu`/`cuda` dimension is the Docker image variant, not measured runtime hardware use.
The CUDA-capable image variant table excludes CPU-only components: embeddings, litellm, and mcp.

## Totals

| Metric | Count |
|---|---:|
| all | 22089 |
| deploy | 15801 |
| upgrade | 6288 |

## By Component

| Name | Count |
|---|---:|
| docling | 1742 |
| embeddings | 632 |
| kokoro | 2857 |
| litellm | 573 |
| mcp | 769 |
| ollama | 620 |
| whisper | 13945 |
| whisperlive | 951 |

## By Image Variant

| Name | Count |
|---|---:|
| cpu | 17720 |
| cuda | 4369 |

## By Image Variant (CUDA-Capable Components Only)

| Name | Count |
|---|---:|
| cpu | 15746 |
| cuda | 4369 |

## By Architecture

| Name | Count |
|---|---:|
| amd64 | 19938 |
| arm64 | 2099 |
| other | 52 |

## Raw Counters

| Asset | Count |
|---|---:|
| `cu-v1-whisper-deploy-cpu-amd64` | 7090 |
| `cu-v1-whisper-deploy-cpu-arm64` | 1190 |
| `cu-v1-whisper-deploy-cpu-other` | 2 |
| `cu-v1-whisper-deploy-cuda-amd64` | 1571 |
| `cu-v1-whisper-deploy-cuda-arm64` | 2 |
| `cu-v1-whisper-deploy-cuda-other` | 2 |
| `cu-v1-whisper-upgrade-cpu-amd64` | 2521 |
| `cu-v1-whisper-upgrade-cpu-arm64` | 313 |
| `cu-v1-whisper-upgrade-cpu-other` | 2 |
| `cu-v1-whisper-upgrade-cuda-amd64` | 1248 |
| `cu-v1-whisper-upgrade-cuda-arm64` | 2 |
| `cu-v1-whisper-upgrade-cuda-other` | 2 |
| `cu-v1-kokoro-deploy-cpu-amd64` | 1655 |
| `cu-v1-kokoro-deploy-cpu-arm64` | 42 |
| `cu-v1-kokoro-deploy-cpu-other` | 2 |
| `cu-v1-kokoro-deploy-cuda-amd64` | 443 |
| `cu-v1-kokoro-deploy-cuda-arm64` | 2 |
| `cu-v1-kokoro-deploy-cuda-other` | 2 |
| `cu-v1-kokoro-upgrade-cpu-amd64` | 488 |
| `cu-v1-kokoro-upgrade-cpu-arm64` | 23 |
| `cu-v1-kokoro-upgrade-cpu-other` | 2 |
| `cu-v1-kokoro-upgrade-cuda-amd64` | 194 |
| `cu-v1-kokoro-upgrade-cuda-arm64` | 2 |
| `cu-v1-kokoro-upgrade-cuda-other` | 2 |
| `cu-v1-docling-deploy-cpu-amd64` | 1001 |
| `cu-v1-docling-deploy-cpu-arm64` | 180 |
| `cu-v1-docling-deploy-cpu-other` | 2 |
| `cu-v1-docling-deploy-cuda-amd64` | 205 |
| `cu-v1-docling-deploy-cuda-arm64` | 2 |
| `cu-v1-docling-deploy-cuda-other` | 2 |
| `cu-v1-docling-upgrade-cpu-amd64` | 222 |
| `cu-v1-docling-upgrade-cpu-arm64` | 24 |
| `cu-v1-docling-upgrade-cpu-other` | 2 |
| `cu-v1-docling-upgrade-cuda-amd64` | 98 |
| `cu-v1-docling-upgrade-cuda-arm64` | 2 |
| `cu-v1-docling-upgrade-cuda-other` | 2 |
| `cu-v1-mcp-deploy-cpu-amd64` | 504 |
| `cu-v1-mcp-deploy-cpu-arm64` | 46 |
| `cu-v1-mcp-deploy-cpu-other` | 2 |
| `cu-v1-mcp-upgrade-cpu-amd64` | 198 |
| `cu-v1-mcp-upgrade-cpu-arm64` | 17 |
| `cu-v1-mcp-upgrade-cpu-other` | 2 |
| `cu-v1-embeddings-deploy-cpu-amd64` | 333 |
| `cu-v1-embeddings-deploy-cpu-arm64` | 81 |
| `cu-v1-embeddings-deploy-cpu-other` | 2 |
| `cu-v1-embeddings-upgrade-cpu-amd64` | 196 |
| `cu-v1-embeddings-upgrade-cpu-arm64` | 18 |
| `cu-v1-embeddings-upgrade-cpu-other` | 2 |
| `cu-v1-litellm-deploy-cpu-amd64` | 330 |
| `cu-v1-litellm-deploy-cpu-arm64` | 51 |
| `cu-v1-litellm-deploy-cpu-other` | 2 |
| `cu-v1-litellm-upgrade-cpu-amd64` | 170 |
| `cu-v1-litellm-upgrade-cpu-arm64` | 18 |
| `cu-v1-litellm-upgrade-cpu-other` | 2 |
| `cu-v1-ollama-deploy-cpu-amd64` | 229 |
| `cu-v1-ollama-deploy-cpu-arm64` | 30 |
| `cu-v1-ollama-deploy-cpu-other` | 2 |
| `cu-v1-ollama-deploy-cuda-amd64` | 123 |
| `cu-v1-ollama-deploy-cuda-arm64` | 2 |
| `cu-v1-ollama-deploy-cuda-other` | 2 |
| `cu-v1-ollama-upgrade-cpu-amd64` | 105 |
| `cu-v1-ollama-upgrade-cpu-arm64` | 7 |
| `cu-v1-ollama-upgrade-cpu-other` | 2 |
| `cu-v1-ollama-upgrade-cuda-amd64` | 114 |
| `cu-v1-ollama-upgrade-cuda-arm64` | 2 |
| `cu-v1-ollama-upgrade-cuda-other` | 2 |
| `cu-v1-whisperlive-deploy-cpu-amd64` | 455 |
| `cu-v1-whisperlive-deploy-cpu-arm64` | 24 |
| `cu-v1-whisperlive-deploy-cpu-other` | 2 |
| `cu-v1-whisperlive-deploy-cuda-amd64` | 182 |
| `cu-v1-whisperlive-deploy-cuda-arm64` | 2 |
| `cu-v1-whisperlive-deploy-cuda-other` | 2 |
| `cu-v1-whisperlive-upgrade-cpu-amd64` | 112 |
| `cu-v1-whisperlive-upgrade-cpu-arm64` | 15 |
| `cu-v1-whisperlive-upgrade-cpu-other` | 2 |
| `cu-v1-whisperlive-upgrade-cuda-amd64` | 151 |
| `cu-v1-whisperlive-upgrade-cuda-arm64` | 2 |
| `cu-v1-whisperlive-upgrade-cuda-other` | 2 |
