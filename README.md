## 백지명 (Jimyeong Baek)

**AI Infrastructure Engineer** · Kubernetes, GPU clusters, and LLM inference

I run inference workloads on NVIDIA B300 GPUs and benchmark them with MLPerf Inference. Many of my open source contributions start with a failed deployment, a stalled job, or a benchmark score that doesn't add up.

<p>
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white" alt="Kubernetes">
  <img src="https://img.shields.io/badge/Go-00ADD8?style=flat&logo=go&logoColor=white" alt="Go">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/CUDA-76B900?style=flat&logo=nvidia&logoColor=white" alt="CUDA">
  <img src="https://img.shields.io/badge/TensorRT--LLM-76B900?style=flat" alt="TensorRT-LLM">
  <img src="https://img.shields.io/badge/vLLM-4A6FA5?style=flat" alt="vLLM">
  <img src="https://img.shields.io/badge/Slurm-2A6DB0?style=flat" alt="Slurm">
  <img src="https://img.shields.io/badge/Ansible-EE0000?style=flat&logo=ansible&logoColor=white" alt="Ansible">
</p>

### Upstream contributions

**9 merged PRs · 1 co-authored contribution · 14 open PRs**

#### Merged

| Project | What changed |
| --- | --- |
| **HAMi-DRA** | Fixed [GPU usage reporting](https://github.com/Project-HAMi/HAMi-DRA/pull/292) so node and pod metrics distinguish GPUs that share a device name across different resource pools. |
| **Kubeflow Trainer** | Stopped MPI from launching an [extra worker](https://github.com/kubeflow/trainer/pull/4045) when `numNodes: 1` includes the launcher. Made Flux [default to one task per node](https://github.com/kubeflow/trainer/pull/4159) when the setting is missing. |
| **NVIDIA TensorRT-LLM** | Added a [warning for unparsed tool calls](https://github.com/NVIDIA/TensorRT-LLM/pull/18865) and [regression tests for request metrics](https://github.com/NVIDIA/TensorRT-LLM/pull/18856) on streaming and non-streaming `/v1/responses` requests. |
| **NVIDIA DeepOps · Slurm** | Fixed Slurm setup so [login restrictions](https://github.com/NVIDIA/deepops/pull/1397) no longer block GPU checks. Corrected [SSH service selection](https://github.com/NVIDIA/deepops/pull/1389) on Debian and Ubuntu. |
| **NVIDIA DeepOps · DGX** | Prevented [DCGM downgrades](https://github.com/NVIDIA/deepops/pull/1394) on DGX OS and made installation prefer the [peer memory module bundled with the driver](https://github.com/NVIDIA/deepops/pull/1390). |

**vLLM · Co-author** — My [CUDA build tests](https://github.com/vllm-project/vllm/pull/56582) were merged as part of [#66095](https://github.com/vllm-project/vllm/pull/66095). They catch cases where requesting `10.0a` or `10.0f` alongside `10.0` drops the plain target from the build.

#### Open pull requests

| Project | Proposed changes |
| --- | --- |
| **NVIDIA DeepOps · Ansible** | [Check installed Galaxy roles and collections](https://github.com/NVIDIA/deepops/pull/1511) against pinned versions during preflight and CI. [Verify offline collection archives](https://github.com/NVIDIA/deepops/pull/1512) against trusted SHA-256 checksums before installation. |
| **NVIDIA GPU Operator** | Let the DCGM Exporter [use an existing Kubernetes ServiceAccount](https://github.com/NVIDIA/gpu-operator/pull/2870) while leaving its ownership and lifecycle with the user. |
| **Kubeflow Katib** | [Limit CPU threads and adjust memory limits](https://github.com/kubeflow/katib/pull/2720) to keep Bayesian optimization trials running on many-core hosts. |
| **Triton Inference Server** | [Calculate average queue time across requests](https://github.com/triton-inference-server/server/pull/8995) so idle models don't dilute the autoscaling signal. |
| **MLPerf Inference · DeepSeek-R1** | [Bound grader concurrency and surface evaluation failures](https://github.com/mlcommons/inference/pull/2668) so they don't count as wrong answers. [Pin a compatible SDK](https://github.com/mlcommons/inference/pull/2669) for LiveCodeBench. |
| **MLPerf Inference · Llama 3.1 8B** | [Update vLLM inputs and stop on worker failure](https://github.com/mlcommons/inference/pull/2670). Fix [run scripts and accuracy evaluation instructions](https://github.com/mlcommons/inference/pull/2671). |
| **MLPerf Inference · Compliance** | Align the [default audit filename](https://github.com/mlcommons/inference/pull/2672) with the documented procedure so LoadGen picks up the audit settings. |
| **MLPerf Inference v6.1 · NVIDIA harness** | Handle [concurrent audit cleanup](https://github.com/mlcommons/inference_results_v6.1/pull/6), select [LoadGen rules for the installed round](https://github.com/mlcommons/inference_results_v6.1/pull/7), respect the [configured tokenizer path](https://github.com/mlcommons/inference_results_v6.1/pull/8), and [wait for pending requests to cancel at shutdown](https://github.com/mlcommons/inference_results_v6.1/pull/9). |

### What I work on

- **GPU serving on Kubernetes** — operators, KEDA autoscaling, GPU partitioning with MIG, and DCGM metrics
- **LLM inference** — TensorRT-LLM, vLLM, FP8 and NVFP4 quantization, and disaggregated serving
- **MLPerf Inference** — benchmarking and submission pipelines on NVIDIA B300
