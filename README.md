## 백지명 (Jimyeong Baek)

**AI Infrastructure Engineer** — GPU serving on Kubernetes, LLM inference runtimes, and MLPerf Inference benchmarking.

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

Most of my day job lives in private repositories, so this page tracks what I have been able to contribute upstream.

### Upstream contributions

**7 merged · 10 in review** — NVIDIA (TensorRT-LLM · DeepOps · GPU Operator) · Kubeflow (Trainer · Katib) · MLCommons Inference · vLLM · Triton Inference Server

**Merged**

| | | |
|---|---|---|
| [kubeflow/trainer#4159](https://github.com/kubeflow/trainer/pull/4159) | Do not panic on a nil `numProcPerNode` in the Flux runtime plugin | |
| [NVIDIA/TensorRT-LLM#18865](https://github.com/NVIDIA/TensorRT-LLM/pull/18865) | Warn when a tool parser detects markup but extracts no tool calls | a silently dropped tool call now leaves a diagnostic naming the configured parser |
| [NVIDIA/TensorRT-LLM#18856](https://github.com/NVIDIA/TensorRT-LLM/pull/18856) | Cover `/v1/responses` in per-request perf metrics tests | closed the regression gap left by an earlier fix |
| [NVIDIA/deepops#1397](https://github.com/NVIDIA/deepops/pull/1397) | Run `nvidia-smi` tasks outside the ssh cgroup | GPU tasks no longer die with the login session that started them |
| [NVIDIA/deepops#1394](https://github.com/NVIDIA/deepops/pull/1394) | Do not replace the DCGM that DGX OS already ships | |
| [NVIDIA/deepops#1390](https://github.com/NVIDIA/deepops/pull/1390) | Prefer in-tree `nvidia_peermem` over legacy `nv_peer_mem` | |
| [NVIDIA/deepops#1389](https://github.com/NVIDIA/deepops/pull/1389) | Use `ssh.service` on Debian-family when hiding GPUs from login shells | |

**In review**

| | | |
|---|---|---|
| [triton-inference-server/server#8995](https://github.com/triton-inference-server/server/pull/8995) | Fix `avg_time_queue_us` under-reporting queue time in the k8s-onprem autoscaling rule | |
| [vllm-project/vllm#56582](https://github.com/vllm-project/vllm/pull/56582) | Keep a plain CUDA arch requested alongside its `a`/`f` variant | `sm_100a`-only kernels failed to load on B300 (CC 10.3) |
| [NVIDIA/gpu-operator#2870](https://github.com/NVIDIA/gpu-operator/pull/2870) | Configurable ServiceAccount for the DCGM Exporter | lets IRSA / Workload Identity bind to the operator-managed exporter |
| [mlcommons/inference#2668](https://github.com/mlcommons/inference/pull/2668) | Bound and pre-load the DeepSeek-R1 LiveCodeBench grader workers | a grader that OOM-died was scoring its own failure as a wrong answer |
| [mlcommons/inference#2669](https://github.com/mlcommons/inference/pull/2669) | Pin `anthropic<1.0` in the DeepSeek-R1 evaluation requirements | |
| [mlcommons/inference#2670](https://github.com/mlcommons/inference/pull/2670) | Fix the llama3.1-8b Offline vLLM SUT on current vLLM | |
| [mlcommons/inference#2671](https://github.com/mlcommons/inference/pull/2671) | Make the llama3.1-8b run scripts and README accuracy flow runnable | |
| [mlcommons/inference#2672](https://github.com/mlcommons/inference/pull/2672) | Default `--audit-conf` to `audit.config` in the reference entry points | |
| [kubeflow/trainer#4045](https://github.com/kubeflow/trainer/pull/4045) | Do not allocate a worker when `runLauncherAsNode` is set | |
| [kubeflow/katib#2720](https://github.com/kubeflow/katib/pull/2720) | Keep the skopt suggestion service from stalling and OOMing | |

### What I work on

- **GPU serving on Kubernetes** — operators, autoscaling (KEDA), multi-instance GPU, DCGM metrics
- **LLM inference runtimes** — TensorRT-LLM and vLLM, quantization (FP8 / NVFP4), disaggregated serving
- **MLPerf Inference** — benchmarking and submission pipelines on NVIDIA B300
