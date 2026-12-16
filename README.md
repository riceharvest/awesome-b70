# Awesome Arc Pro B70

Everything a new **Intel Arc Pro B70** (32 GB, Battlemage G31, `8086:e223`) owner needs to run local LLMs on Linux,
in one place: setup checks, which engine to pick, the known driver and engine bugs with their workarounds, benchmarks,
and models that are tested on the card. Most of it also applies to the B60, B50, B580 and B570.

Last reviewed **2026-10-15**. The status badges in the bug table are live. Corrections and additions are welcome, see
[Contributing](#contributing).

**Contents:** [Start here](#start-here) · [Pick an engine](#pick-an-engine) ·
[Known problems and workarounds](#known-problems-and-workarounds) · [Tools](#tools) · [Guides and recipes](#guides-and-recipes) ·
[Models tested on a B70](#models-tested-on-a-b70) · [Benchmarks](#benchmarks) · [Upstream trackers](#upstream-trackers)

## Start here

1. **Check the setup.** Run [b70-doctor](https://github.com/riceharvest/b70-doctor), a read-only script. It checks that
   the `xe` driver is bound, the firmware versions, the real PCIe slot link, Resizable BAR, render-node permissions,
   past GPU hangs in the kernel log, and the compute-runtime and Mesa versions. For each problem it prints the fix:
   ```bash
   curl -fsSL https://raw.githubusercontent.com/riceharvest/b70-doctor/main/b70-doctor.sh | bash
   ```
   SergiioB's cookbook has its own [`doctor.py`](https://github.com/SergiioB/intel-arc-pro-b70-inference-cookbook/blob/master/scripts/doctor.py),
   which adds dual-card oneCCL hints for vLLM TP2.
2. **Turn on Resizable BAR** in the BIOS ("Above 4G Decoding" + "Re-Size BAR Support", CSM off). The doctor tells you if it's off.
3. **Pick an engine** from the table below. If you just want to chat, use Ollama or LM Studio. **Check your Mesa
   version first** (`b70-doctor` prints it): on **Mesa 25.x**, llama.cpp SYCL decodes about 1.7× faster than the Vulkan
   path that Ollama and LM Studio use, so use SYCL for speed. On **Mesa 26.2.5**, Vulkan catches up on decode (MoE
   35B-A3B: 86 vs SYCL 98 tok/s; dense 27B: 22.9 vs 21.9) and is faster on short prompts. SYCL still handles long prompts
   much faster (up to 8× on Mesa 25; not re-measured on 26) ([measured below](#measured-sycl-vs-vulkan-on-a-b70)). Skip the hour-long
   build: [b70-llama-builds](https://github.com/riceharvest/b70-llama-builds) has prebuilt llama.cpp SYCL for the B70
   (compiled ahead of time for the card, oneAPI runtime bundled) and Vulkan with the B70 fixes. To serve many users
   or long context, use vLLM.
4. **For numbers** (which engine, Mesa version and flags are fastest for which model), see the [performance guide](performance.md).
5. **Skim the [known problems](#known-problems-and-workarounds)** before you lose an evening to one of them.

## Pick an engine

| engine | backend on a B70 | good for | notes |
|---|---|---|---|
| [Ollama](https://github.com/ollama/ollama) | Vulkan (on by default when the backend is installed) | easiest start | Needs Mesa's Intel Vulkan driver. The `ollama` user needs access to `/dev/dri/renderD*` (the render group; Ollama's docs mention this for AMD, and it's the same permission). `sudo setcap cap_perfmon+ep /usr/local/bin/ollama` lets it see free VRAM ([docs](https://github.com/ollama/ollama/blob/main/docs/gpu.mdx)). SYCL support is only a [proposal](https://github.com/ollama/ollama/issues/16930). |
| [LM Studio](https://lmstudio.ai) | Vulkan llama.cpp runtime | GUI, model browser | Same Vulkan caveats as llama.cpp Vulkan. |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) SYCL | Level Zero / oneAPI | best llama.cpp speed, long context | Build with `-DGGML_SYCL_F16=ON`: it is off by default and gives about 3.7× prefill ([tuning log](https://github.com/ggml-org/llama.cpp/discussions/27593)). Don't set `GGML_SYCL_ENABLE_OPT=0`; the same log measured it costing about 68% of generation speed. Docker: `ghcr.io/ggml-org/llama.cpp:server-intel`. Prebuilt for the B70 (AOT `bmg-g31`, no oneAPI install): [b70-llama-builds](https://github.com/riceharvest/b70-llama-builds). |
| llama.cpp Vulkan | Mesa ANV | no oneAPI needed | **Mesa version decides the speed.** On a B70, Mesa 26.2.5 more than doubled decode on a 35B-A3B MoE vs 25.3.6 (39 → 86 tok/s, SYCL 98) and took a dense 27B from 13.2 to 22.9 (SYCL 21.9), at about 10% slower short prompts ([measured](#measured-sycl-vs-vulkan-on-a-b70)). On Mesa 25.x it is about 1.7× slower than SYCL. Long context is still slower than SYCL (scalar flash attention); see the bug table. |
| [vLLM](https://github.com/vllm-project/vllm) XPU | PyTorch XPU + vllm-xpu-kernels | many users, MTP, 262K context | Official image `vllm/vllm-openai-xpu`. [Qwen3.8-27B cookbook](https://github.com/riceharvest/b70-qwen38-cookbook) + prebuilt image `ghcr.io/riceharvest/b70-vllm`. |
| [Intel LLM Scaler](https://github.com/intel/llm-scaler) | Intel's vLLM / ComfyUI builds for B60/B70 | Intel-supported serving and image/video gen | `intel/llm-scaler-vllm` images. 0.26.0-b2 fixes prefix caching with MTP. `intel/llm-scaler-omni` for ComfyUI. |
| OpenVINO | OpenVINO GenAI | an alternative to vLLM | Measured on a B70 in [SergiioB's cookbook](https://github.com/SergiioB/intel-arc-pro-b70-inference-cookbook/blob/master/docs/qwen38-27b/OPENVINO-B70-TUNING.md). |
| [Strata](https://github.com/Niko1221/Strata) | SYCL (experimental, `sycl/`) | Qwen3.8-Flash-Next (180B MoE) on one card + RAM/NVMe | Streams cold experts from the GGUF into VRAM and keeps the 29 GB N-gram table on SSD ([Intel Arc guide](https://github.com/Niko1221/Strata/blob/main/docs/INTEL_ARC.md)). Maintainer-tested on a B70: Flash-Next IQ3_S (11.5k/24.6k experts resident) at 30–41 tok/s decode, ~980–1,000 tok/s prompt; Coder IQ1_M at 70–78 tok/s. |

### Measured: SYCL vs Vulkan on a B70

llama.cpp master `a0e6dc738` (2026-10-14), both backends built from the same commit, one Arc Pro B70, Fedora 43,
kernel 7.1.8, Mesa 25.3.6, oneAPI 2025.3. `llama-bench -ngl 99 -sm none -fa 1 -p 512 -n 128 -r 3`, tokens/s.

| model | test | Vulkan (Ollama, LM Studio) | SYCL | SYCL is |
|---|---|---|---|---|
| Qwen3.8-27B UD-Q4_K_XL | decode | 13.2 | 21.9 | 1.7× faster |
| Qwen3.8-27B UD-Q4_K_XL | decode after 32K context | 11.1 | 16.3 | 1.5× faster |
| Qwen3.8-27B UD-Q4_K_XL | prompt (512 tokens) | 684 | 868 | 1.3× faster |
| Qwen3.8-27B UD-Q4_K_XL | prompt after 8K context | 336 | 809 | 2.4× faster |
| Qwen3.8-27B UD-Q4_K_XL | prompt after 32K context | 86 | 720 | 8.4× faster |
| a 1.7B dense model, Q8_0 | decode | 71.5 | 191 | 2.7× faster |
| a 1.7B dense model, Q8_0 | prompt (512 tokens) | 5291 | 12477 | 2.4× faster |

SYCL build: `-DGGML_SYCL=ON -DGGML_SYCL_F16=ON -DGGML_SYCL_DEVICE_ARCH=bmg-g31-a0` (AOT for the B70, which also turns on
the XMX path), oneDNN on. The Vulkan gaps come from known slow paths on Xe2 + Mesa: scalar flash attention (see the bug
table) and slow mat-vec for some quant types (Q8_0, Q6_K, Q3_K, Q5_0). These numbers are from Mesa 25.3.6 (the newest
in Fedora 43). Newer Mesa narrows the gap: [one report](https://jonathanmann.tech/blog/intel-arc-b70-llama-cpp-benchmarks/)
has Vulkan level with SYCL on Qwen3.6-35B-A3B with Mesa 26.1. One machine, so treat these as a guide and
[add your numbers](https://github.com/riceharvest/b70-bench).

**Mesa 26.2.5 vs 25.3.6** (same machine and builds, Mesa 26 built into a local prefix and selected with
`VK_DRIVER_FILES`; short context only, d=0, r=3, tokens/s, 2026-10-15):

| model | test | Vulkan master, Mesa 25 | Vulkan master, Mesa 26 | with the fixes below, Mesa 26 | SYCL master |
|---|---|---|---|---|---|
| Qwen3.6-35B-A3B UD-Q4_K_M (MoE) | decode | 39.0 | **86.1** | **87.3** | 97.7 |
| Qwen3.6-35B-A3B UD-Q4_K_M (MoE) | prompt (512 tokens) | 1854 | 1637 | 1737 | 1301 |
| Qwen3.8-27B UD-Q4_K_XL | decode | 13.2 | **22.9** | **25.3** | 21.9 |

Mesa 26 fixes most of the Vulkan decode gap by itself: on the MoE, Vulkan master reaches 88% of SYCL, and on the dense
27B it passes SYCL. It costs about 10-12% on short prompts. The fork's fixes still add 10% on the 27B with Mesa 26.
Correctness on Mesa 26 with the fixes: test-backend-ops MUL_MAT 2279/2279, FLASH_ATTN_EXT 5321/5321. Long-context
prompts were not re-measured on Mesa 26. Fedora 43 ships 25.3.6; `b70-doctor` shows how to run a newer Mesa from a
local prefix for LLM apps only.

**Speculative decoding with the model's MTP head** (`llama-server --spec-type draft-mtp --spec-draft-n-max N`,
Qwen3.6-35B-A3B **MTP** UD-Q4_K_M, `-fa on -c 8192 -np 1`, three prompts of 256 tokens, greedy, Mesa 25.3.6,
mean tok/s):

| backend | no MTP | MTP n=1 | n=2 | n=3 | output vs no MTP |
|---|---|---|---|---|---|
| Vulkan, [`vk-b70-stack`](https://github.com/riceharvest/llama.cpp/tree/vk-b70-stack) | 70.7 | 91.3 | 100.8 | **108.5** | byte-identical (all 9 runs) |
| SYCL master `a0e6dc738` | 86.7 | 69.0 | 77.0 | 80.9 | differs (all 9 runs) |

On Vulkan, MTP n=3 gave +53% with draft acceptance of 62-93% and exactly the same greedy text. On SYCL it was slower than
no MTP and changed the greedy output in this test; the likely cause is that SYCL scores a multi-token batch with
different kernels than a single token. Not confirmed yet. Until that's resolved, use MTP with Vulkan, not SYCL.

**Experimental Vulkan fixes** (branches on a llama.cpp fork, not merged upstream, same machine and model):

| test (Qwen3.8-27B) | Vulkan master | with fixes | SYCL master | fix |
|---|---|---|---|---|
| decode | 13.2 | **22.7** | 21.9 | [mat-vec loads](https://github.com/riceharvest/llama.cpp/blob/b70-docs/branches/vk-mmvq-u32-loads.md) |
| decode after 32K context | 11.1 | **17.5**, **19.0** with the FA split | 16.3 | + [decode FA split](https://github.com/riceharvest/llama.cpp/tree/vk-xe-fa-decode-split) |
| prompt (512 tokens) | 684 | **711** | 868 | [matmul split-k](https://github.com/riceharvest/llama.cpp/tree/vk-xe2-matmul-splitk) |

On a 1.7B Q8_0 model the same fixes take decode from 71.5 to 154 tok/s and prompts from 5464 to 6091. Prompts at long
context are still far behind SYCL (Intel's prefill kernel in [#29357](https://github.com/ggml-org/llama.cpp/pull/29357)
doubles them on a B70: 128 → 259 tok/s after 32K). All branches together: [`vk-b70-stack`](https://github.com/riceharvest/llama.cpp/tree/vk-b70-stack); how to build and reproduce each one: [branch docs](https://github.com/riceharvest/llama.cpp/blob/b70-docs/README.md).

For speed comparisons between backends on this card, see [Benchmarks](#benchmarks).

## Known problems and workarounds

Each row links the upstream issue, and the badge shows its live state. "Workaround" means what reporters found to help;
most of these are mitigations, not fixes.

### Setup

| symptom | cause / workaround | upstream |
|---|---|---|
| Card not used, `i915` bound, or no driver | Battlemage needs the `xe` driver and a kernel that knows the G31 IDs. 7.0 (Ubuntu 26.04) and 7.1 (Fedora 43) work. [b70-doctor](https://github.com/riceharvest/b70-doctor) shows which case you're in. | — |
| Slow model loads, odd memory errors | Resizable BAR off: enable "Above 4G Decoding" + "Re-Size BAR" in the BIOS. | — |
| `lspci` / sysfs shows the GPU at "2.5 GT/s x1" | Normal: those are the card's own internal PCIe switch ports. The real slot link is on the upstream port; b70-doctor reads that one. | — |
| You want to try a newer Mesa or compute runtime without touching the system | Unpack the packages into a folder and point one process at it. Mesa: `dpkg-deb -x mesa-vulkan-drivers_*.deb ~/mesa-rt/X`, copy `intel_icd.json` with an absolute `library_path`, run with `VK_ICD_FILENAMES=<that json>`; with only the Intel ICD loaded an AMD iGPU drops out of the Vulkan device list, so device numbers shift. Compute runtime + IGC: `dpkg-deb -x` the debs listed in llama.cpp's `.devops/intel.Dockerfile`, source `setvars.sh`, then prepend `<dir>/usr/lib/x86_64-linux-gnu:<dir>/usr/local/lib` to `LD_LIBRARY_PATH`; check `/proc/<pid>/maps` to see which `libze_intel_gpu.so` loaded. | — |
| llama.cpp SYCL aborts: `failed to get device memory size` | Fixed in llama.cpp [#28227](https://github.com/ggml-org/llama.cpp/pull/28227) (2026-09-13). Update, or install the Level Zero dev package. | [![](https://img.shields.io/github/issues/detail/state/ggml-org/llama.cpp/28515)](https://github.com/ggml-org/llama.cpp/issues/28515) |

### GPU hangs and resets

| symptom | cause / workaround | upstream |
|---|---|---|
| `xe ... Engine reset: engine_class=ccs`, then `UR_RESULT_ERROR_DEVICE_LOST` under sustained load (llama.cpp SYCL, vLLM) | Driver-level; it tracks the compute-runtime release line. Reported mitigations:<br>• Opting out of Level Zero v2: `SYCL_UR_USE_LEVEL_ZERO_V2=0` gave no resets in a 20-min soak on 26.27 ([#27595](https://github.com/ggml-org/llama.cpp/issues/27595)); `UR_LOADER_USE_LEVEL_ZERO_V2=0` stopped a launch crash ([#27198](https://github.com/ggml-org/llama.cpp/issues/27198)).<br>• Driver versions are mixed: 25.48.36300.8 lowered the reset rate for one llama.cpp reporter, but failed a plain 24 GB allocate-and-memset probe that 26.35 passed, and 26.35 still died under vLLM load (#944). Test before you pin a version.<br>• Intel's maintainer suggests setting PCIe to Gen4 in the BIOS and using a ≥1000 W PSU (the card draws up to 290 W). | [![](https://img.shields.io/github/issues/detail/state/intel/compute-runtime/944)](https://github.com/intel/compute-runtime/issues/944) [![](https://img.shields.io/github/issues/detail/state/ggml-org/llama.cpp/25692)](https://github.com/ggml-org/llama.cpp/issues/25692) [![](https://img.shields.io/github/issues/detail/state/ggml-org/llama.cpp/27595)](https://github.com/ggml-org/llama.cpp/issues/27595) |
| Device **wedged** (`Xe has declared device ... as wedged`); nothing runs until reboot | Seen when a job runs close to the 32 GB limit: the driver's own copy jobs time out. Leave a few GB of VRAM headroom. If the B70 also drives your display, the desktop goes down with it. | [drm/xe#7893](https://gitlab.freedesktop.org/drm/xe/kernel/-/issues/7893) |
| `Engine memory CAT error [18]: class=bcs` + copy-engine reset while loading weights (vLLM start never becomes ready) | Open; seen with vLLM and with plain PyTorch weight copies. Retry the start; report details upstream. | [![](https://img.shields.io/github/issues/detail/state/vllm-project/vllm/61300)](https://github.com/vllm-project/vllm/issues/61300) |
| `Engine memory CAT error` resets only on the second card, which sits in a chipset PCIe slot (4.0 x4) | One report: the SYCL F16 path above faulted the chipset-slot card about 1 run in 3, while the same binary on the CPU-slot card was clean 8 of 8; Vulkan and vLLM on the chipset card had no faults. Splitting one model across both cards (`-sm tensor`) over that link ran at 5.7 tok/s. Keep the chipset-slot card on one-model-per-card work. | [issue #1](https://github.com/riceharvest/awesome-b70/issues/1) |
| You want more headroom before the driver kills a long kernel | `job_timeout_ms` (default 5000) can be raised to 10000 per engine in `/sys/class/drm/cardN/device/tile0/gt0/engines/ccs/`, as root, until reboot. It doesn't fix real hangs. | — |

### llama.cpp

| symptom | cause / workaround | upstream |
|---|---|---|
| Vulkan: decode collapses about 8× at 64K context; prompt processing gets quadratically slower; sometimes device loss | Flash attention falls back to a scalar shader on Xe2: the driver advertises only an 8×16×16 coopmat shape. Use SYCL for long context, or try `-fa off` (it doesn't work for every model). An Intel FA prefill kernel is in review ([#29357](https://github.com/ggml-org/llama.cpp/pull/29357)). | [![](https://img.shields.io/github/issues/detail/state/ggml-org/llama.cpp/28721)](https://github.com/ggml-org/llama.cpp/issues/28721) [![](https://img.shields.io/github/issues/detail/state/ggml-org/llama.cpp/27638)](https://github.com/ggml-org/llama.cpp/issues/27638) [![](https://img.shields.io/github/issues/detail/state/ggml-org/llama.cpp/30503)](https://github.com/ggml-org/llama.cpp/issues/30503) |
| SYCL dual B70 `--split-mode tensor`: crash in `dev2dev_memcpy` (DEVICE_LOST), slow, or hangs with quantized KV | `GGML_SYCL_DEV2DEV_MEMCPY=2` (host-staged copies, slower but stable). For the hang, `GGML_SYCL_ENABLE_VMM=0` also helps. Or use `--split-mode layer`. | [![](https://img.shields.io/github/issues/detail/state/ggml-org/llama.cpp/27198)](https://github.com/ggml-org/llama.cpp/issues/27198) [![](https://img.shields.io/github/issues/detail/state/ggml-org/llama.cpp/26409)](https://github.com/ggml-org/llama.cpp/issues/26409) |
| SYCL built with `-DGGML_SYCL_F16=ON`: one odd token, then `!!!!...` on dense K-quant models (Qwen3.8-27B Q4_K_M), at any prompt length, no error | Bisected to llama.cpp [#29107](https://github.com/ggml-org/llama.cpp/pull/29107) ("sycl: IQ3 code reorder", b11636); b11635 is fine. `GGML_SYCL_XMX_GATHER_TYPES=0` turns off only the XMX fused dequant-GEMM and gives correct output: prompt ~540-700 tok/s, versus ~270 with F16 off. Reported on one B70 (Ubuntu 26.04, b11755). | [![](https://img.shields.io/github/issues/detail/state/ggml-org/llama.cpp/30892)](https://github.com/ggml-org/llama.cpp/issues/30892) |
| SYCL with `GGML_SYCL_SPARSE_FA=1`: corrupt output (`////...`) past ~40–60K context on Qwen3.8-Flash-Next | Unordered async `memset` in the SYCL sparse flash-attention path. Leave `GGML_SYCL_SPARSE_FA` unset (or `0`) until the kernel-ordered zeroing fix lands upstream. | [![](https://img.shields.io/github/issues/detail/state/ggml-org/llama.cpp/30624)](https://github.com/ggml-org/llama.cpp/issues/30624) |
| CPU backend (`--device none`): repetition loops on Qwen3.5/3.8 hybrid GDN models (Qwen3.8-27B, Holo4-27B) in b11756 | The same GGUF serves cleanly on `--device Vulkan0` (`-ngl 99 -fa on`). Keep GDN layers on the GPU rather than CPU-only. | [![](https://img.shields.io/github/issues/detail/state/ggml-org/llama.cpp/30906)](https://github.com/ggml-org/llama.cpp/issues/30906) |
| SYCL: empty or gibberish output on hybrid models (Qwen3.5/3.6/3.8, qwen3next) | Regression reported on B60/B70; [#28227](https://github.com/ggml-org/llama.cpp/pull/28227) fixed the related Qwen3.6-35B case for one maintainer. Update to current master; if it persists, add your data to the issue. | [![](https://img.shields.io/github/issues/detail/state/ggml-org/llama.cpp/24168)](https://github.com/ggml-org/llama.cpp/issues/24168) [![](https://img.shields.io/github/issues/detail/state/ggml-org/llama.cpp/28728)](https://github.com/ggml-org/llama.cpp/issues/28728) |
| Nemotron 3.5 Bolt GGUF: `tensor ... has wrong shape` at load (llama.cpp, Ollama) | Bolt's MoE layers have different expert counts; llama.cpp loads that only since [#30520](https://github.com/ggml-org/llama.cpp/pull/30520), first release **b11669** (2026-10-15). Ollama 0.40.4 and older bundle b11521 and fail; [0.40.5](https://github.com/ollama/ollama/releases/tag/v0.40.5) bundles b11669 ([ollama#19032](https://github.com/ollama/ollama/pull/19032), not tested here yet). `ollama run hf.co/<repo>:<quant>` fails with HTTP 400 on split GGUFs (`-00001-of-0000N`): download and `ollama create`, or use a repo with single files. On a B70 use upstream b11669+ (Vulkan on Mesa 26); the [b70-llama-builds](https://github.com/riceharvest/b70-llama-builds) release moves to it once its Bolt update is verified. | — |
| SYCL: Nemotron 3.5 Bolt with the LiLiCorr drafter aborts (`outprod.cpp: GGML_ASSERT(ggml_is_contiguous(src0))`) | The drafter passes a strided view to OUT_PROD, which the SYCL backend rejects (CUDA handles it). Use Vulkan for the drafter, or drop `--spec-*` on SYCL. A fix is being tested on a [fork branch](https://github.com/riceharvest/llama.cpp/tree/sycl-outprod-noncont). | — |
| Converting Nemotron 3.5 Bolt's BF16 checkpoint: `KeyError: 'block_configs'` in convert_hf_to_gguf.py | Master's converter handles NVIDIA's GGUF-ready checkpoints, not the BF16 Omni wrapper (per-block expert counts, nested config). Use the published GGUFs (NVIDIA's 2-bit, or [our 3- to 8-bit ladder](https://huggingface.co/darioooooo0o/NVIDIA-Nemotron-3.5-Bolt-74B-A9B-GGUF)), or the converter on [this fork branch](https://github.com/riceharvest/llama.cpp/tree/bolt-convert) (Python-only change) with transformers ≥ 5. | — |
| SYCL: high CPU use with large models | Caused by the host-pinned memory path for large allocations. No workaround yet; a maintainer suggested host-pinned memory should be off when USM is used. | [![](https://img.shields.io/github/issues/detail/state/ggml-org/llama.cpp/27038)](https://github.com/ggml-org/llama.cpp/issues/27038) |

### vLLM XPU

| symptom | cause / workaround | upstream |
|---|---|---|
| EngineCore hangs in `torch.xpu.graphs.replay()` under concurrent load | Open. Disabling MTP makes it rarer but doesn't stop it. | [![](https://img.shields.io/github/issues/detail/state/vllm-project/vllm/54698)](https://github.com/vllm-project/vllm/issues/54698) |
| Corrupt output with prefix caching + MTP on Qwen3.5/3.8 (hybrid GDN) | Use `intel/llm-scaler-vllm:0.26.0-b2` or later (fixes it), or the [cookbook](https://github.com/riceharvest/b70-qwen38-cookbook)'s patches, or turn off prefix caching. | [![](https://img.shields.io/github/issues/detail/state/vllm-project/vllm/53912)](https://github.com/vllm-project/vllm/issues/53912) |
| `!!!!!!` output with FP8 MoE at TP 4 | Bug in the block-FP8 GEMM. Fixed in vllm-xpu-kernels 0.1.16 ([#611](https://github.com/vllm-project/vllm-xpu-kernels/pull/611)); until then use TP 2. | [![](https://img.shields.io/github/issues/detail/state/vllm-project/vllm/59415)](https://github.com/vllm-project/vllm/issues/59415) |
| Qwen3.5/3.6/3.8 (GDN): few requests run at once, long queues with many users, especially with MTP | The linear-attention state is fp32 by default (from the model config, 60 MiB per request on Qwen3.6-35B-A3B), and speculative decoding keeps k+1 copies per request. On one B70 at util 0.82: no MTP fit 61 of 64 requests; MTP k=4 (with the bf16 copies of the fp8 linears kept) only 4. `--mamba-ssm-cache-dtype float16` halves the state; we [measured](results/vllm-64-users.md) decode quality at the fp32 floor and 64 of 64 running, 1511 tok/s. With MTP also use a small k. Upstream work to keep one state per request under MTP: RecoverSSM PRs (#58863, #61309, XPU #59982), and #61434. | [![](https://img.shields.io/github/pulls/detail/state/vllm-project/vllm/61309)](https://github.com/vllm-project/vllm/pull/61309) |
| Qwen3.5/3.6/3.8 / Holo4-27B long-context needle recall drops to 0/9 with `--mamba-ssm-cache-dtype float16` | With an fp16 recurrent-state cache, the unnormalized GDN state saturates fp16's 65504 range across 4K–37K+ prompt chunks. Use `--mamba-ssm-cache-dtype float16` only for high-concurrency short/medium-context batching (`c=64`); keep the default fp32 state for 1–8 long-context streams (and use vLLM v0.30.0+ / `b70-vllm:v0.32.0-b70.7`, which includes the Xe2 GDN chunk prefill fixes from vllm-xpu-kernels #602/#605). | [![](https://img.shields.io/github/issues/detail/state/vllm-project/vllm/62781)](https://github.com/vllm-project/vllm/issues/62781) |
| vLLM XPU in rootless podman: torch sees 0 XPU devices, or `--shm-size` and `--ipc host` clash | Use **crun**: runc drops the `render` group. podman doesn't accept `--shm-size` together with `--ipc host`. Images whose presets pass `--language-model-only` lose vision: start the container with its custom preset and your own serve args to keep it. One report: one B70, TP=1, MTP 1 ahead, Qwen3.8-27B int4 AutoRound at 38-40 tok/s (30.5 without MTP) under a 14 GB container cap; TP=2 ran a 32 GB host out of memory while loading. | [issue #1](https://github.com/riceharvest/awesome-b70/issues/1) |
| `UR OUT_OF_DEVICE_MEMORY` in docker with host-offloaded weights | Pass `-e ZE_AFFINITY_MASK=0` (pick the card explicitly). | — |
| `Unsupported quantization config: bits=4, sym=False` | Stock vLLM rejects asymmetric GPTQ. The [cookbook](https://github.com/riceharvest/b70-qwen38-cookbook) has a loader patch; an upstream fix is being tested. | — |

### Strata

| symptom | cause / workaround | upstream |
|---|---|---|
| SYCL `--stream-experts` decode drops from ~43 to ~27 tok/s across restarts on the same boot | `sycl::malloc_host` pins the ~26 GiB expert mirror at startup; when host RAM is fragmented (`/proc/buddyinfo` has few 2–4 MiB blocks), the mirror gets scattered 4 KiB pages and PCIe zero-copy read bandwidth drops from 24 to 10–15 GB/s under IOMMU translation. Run `sync && echo 3 \| sudo tee /proc/sys/vm/drop_caches && echo 1 \| sudo tee /proc/sys/vm/compact_memory` before starting the engine ([b70-doctor](https://github.com/riceharvest/b70-doctor) checks `/proc/buddyinfo` for this). | [![](https://img.shields.io/github/issues/detail/state/Niko1221/Strata/3681)](https://github.com/Niko1221/Strata/issues/3681) |

## Tools

- [b70-doctor](https://github.com/riceharvest/b70-doctor): read-only setup check that prints fixes (including the exact Mesa 26 update for your distro, outdated B70 images, and the fp16 GDN state flag for vLLM batch serving); `--report` gives a bug-report environment block.
- [b70-llama-builds](https://github.com/riceharvest/b70-llama-builds): prebuilt llama.cpp for the B70 from GitHub-hosted CI, with checksums. SYCL compiled ahead of time for `bmg-g31` with the oneAPI runtime bundled, and Vulkan with the [B70 fixes](https://github.com/riceharvest/llama.cpp/blob/b70-docs/README.md). Also as a [Docker image](https://github.com/riceharvest/b70-llama-builds#docker-image) with both builds and its own Mesa 26 + compute-runtime, so Vulkan gets the Mesa 26 speed on any host distro.
- [b70-bench](https://github.com/riceharvest/b70-bench): one standard llama.cpp benchmark (SYCL vs Vulkan, 7B/27B/MoE, 32K-depth decode) with a shared [results table](https://github.com/riceharvest/b70-bench/blob/main/RESULTS.md). No build needed: `--prebuilt` downloads the B70 builds, `--docker` runs them from the b70-llama image (any distro, Mesa 26 inside).
- [b70-launcher](https://github.com/SergiioB/b70-launcher): desktop launcher for B70 inference recipes.
- [turboquant-xpu](https://github.com/bryanvine/turboquant-xpu): TurboQuant KV-cache quantization ported to XPU.
- [proxmox-intel-b70-sriov](https://github.com/CraftComputing/proxmox-intel-b70-sriov): SR-IOV on the B70 in Proxmox, to split the card between VMs.

## Guides and recipes

- [Intel Arc Pro B70 Inference Cookbook](https://github.com/SergiioB/intel-arc-pro-b70-inference-cookbook) (SergiioB): the largest
  collection of measured recipes. vLLM XPU, EXL3, llama.cpp SYCL, OpenVINO, dual B70, Windows.
- [b70-qwen38-cookbook](https://github.com/riceharvest/b70-qwen38-cookbook): Qwen3.8-27B on one B70 with vLLM, at 262K
  context with vision. Asymmetric GPTQ int4, B70 attention kernels, prebuilt image.
- [Squeezing every token/s from the B70](https://github.com/ggml-org/llama.cpp/discussions/27593): llama.cpp SYCL flags and env vars, measured one at a time.
- [Unofficial Intel XPU Optimization Lab](https://github.com/steveseguin/b70-optimization-lab) (steveseguin): setup notes, repros and patches across many model lanes.
- [intel-arc-pro-b70-qwen38-vllm](https://github.com/MikeCaldera/intel-arc-pro-b70-qwen38-vllm): reproducible Qwen3.8-27B GPTQ + MTP on vLLM XPU.
- [arc-pro-b70-ubuntu-gpu-speedup-bugfixes](https://github.com/Hal9000AIML/arc-pro-b70-ubuntu-gpu-speedup-bugfixes) and
  [arc-pro-b70-inference-setup-ubuntu-server](https://github.com/Hal9000AIML/arc-pro-b70-inference-setup-ubuntu-server):
  Ubuntu Server setup, llama.cpp cherry-picks, and a SYCL-vs-Vulkan selection guide.
- [b70-setup](https://github.com/jeffgrover/b70-setup): B70 as a USB4 eGPU, llama.cpp SYCL + llama-swap.
- [gemma4-intelb70-archsetup](https://github.com/ChrisTitusTech/gemma4-intelb70-archsetup): Arch Linux + Ollama build.
- [qwen38-flash-next-b70-offload](https://github.com/sybil-solutions/qwen38-flash-next-b70-offload) (archived): a 180B MoE on one B70 with experts on NVMe.
- [arc-b70-qwen-recipe](https://github.com/mike1sa/arc-b70-qwen-recipe) (mike1sa): measured xe-serve tuning recipe for Qwen4-35B-A3B at 262K on one B70 — engine flags, benchmark variants, and reproducible reports (+20% single-stream, +39% multi-stream decode).

## Models tested on a B70

| model | format | what's measured on the card |
|---|---|---|
| [Qwen3.8-27B-GPTQ-Int4-asym](https://huggingface.co/darioooooo0o/Qwen3.8-27B-GPTQ-Int4-asym) | vLLM, GPTQ int4 asym | KL 0.039 vs BF16, 262K context + vision on 32 GB, 64–128 tok/s decode |
| [Qwen3.8-27B-Uncensored-GPTQ-Int4-asym](https://huggingface.co/darioooooo0o/Qwen3.8-27B-Uncensored-GPTQ-Int4-asym) | vLLM | same recipe on the OrcaRouter finetune |
| [JEV-27B-VL-GPTQ-Int4-asym](https://huggingface.co/darioooooo0o/JEV-27B-VL-GPTQ-Int4-asym) | vLLM + LoRA | an 80 GB-card model on one B70; PubMedQA matches BF16 |
| [Lightning-4step-Qwen-Image-2.1](https://huggingface.co/darioooooo0o/Lightning-4step-Qwen-Image-2.1-Diffusers) ([GGUF](https://huggingface.co/darioooooo0o/Lightning-4step-Qwen-Image-2.1-GGUF), [ComfyUI](https://huggingface.co/darioooooo0o/Lightning-4step-Qwen-Image-2.1-ComfyUI)) | image generation | VRAM measured on a B70 (about 21.7 GB peak at 1024²) |
| [NVIDIA Nemotron 3.5 Bolt 74B-A9B 24 GB GGUF](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Bolt-74B-A9B-24GB-GGUF) | llama.cpp (Vulkan, Mesa 26) | 43 tok/s decode, 54 on code with NVIDIA's LiLiCorr drafter, vision ([numbers](results/bolt-24gb-b70.md)) |
| [NVIDIA Nemotron 3.5 Bolt 74B-A9B GGUF, 3- to 8-bit from BF16](https://huggingface.co/darioooooo0o/NVIDIA-Nemotron-3.5-Bolt-74B-A9B-GGUF) | llama.cpp b11669+, experts partly in system RAM | Q4_K_M on the Hub (IQ3_XXS to Q8_0 coming): PPL 4.56 vs 5.28 and KL 0.015 vs 0.169 for NVIDIA's 2-bit file; ~28 GiB VRAM + ~18 GiB RAM on a 32 GB card (computed); B70 speed pending ([numbers](results/bolt-gguf-ladder.md)) |
| [Qwen3.8-Flash-Next](https://huggingface.co/Qwen/Qwen3.8-Flash-Next) (180B / 6B active + 51B N-gram table) | [Strata](https://github.com/Niko1221/Strata) SYCL (`sycl/`) | IQ3_S on one B70 + host RAM/SSD: 30–41 tok/s decode, ~980–1,000 tok/s prompt (4K); 2× B70 `--layer-split` IQ3_XXS: 66 tok/s decode ([Strata INTEL_ARC.md](https://github.com/Niko1221/Strata/blob/main/docs/INTEL_ARC.md)) |
| any GGUF | llama.cpp / Ollama / LM Studio | 32 GB fits a 27B dense model at Q4–Q6 with long context, or a 35B-A3B MoE at Q4. [b70-bench](https://github.com/riceharvest/b70-bench/blob/main/RESULTS.md) collects comparable speeds (first results pending). |

Intel's [llm-scaler](https://github.com/intel/llm-scaler) release notes list the models Intel validates on B60/B70.

## Benchmarks

- **[B70 performance guide](performance.md)**: everything we measured on one B70 (Mesa 25 vs 26, SYCL vs Vulkan, MTP in llama.cpp and vLLM, decode fusions, fp8 lm_head, MoE GEMV), each number linked to its test notes, plus which engine to use for which model.
- [B70 leaderboard](leaderboard.md): the fastest submitted B70 runs from localmaxxing.com (model, engine, quant, tok/s, flags, repro links), rebuilt daily, with how to reproduce the top runs.
- [b70-bench results](https://github.com/riceharvest/b70-bench/blob/main/RESULTS.md) (collecting first results): SYCL and Vulkan side by side, 27B and MoE, decode after 8K/32K context, with driver and firmware per row. Run it and add yours.
- [PMZFX/intel-arc-pro-b70-benchmarks](https://github.com/PMZFX/intel-arc-pro-b70-benchmarks): many llama.cpp SYCL measurements, dual-GPU scaling, video generation.
- llama.cpp scoreboards: [Vulkan](https://github.com/ggml-org/llama.cpp/discussions/10879) and [SYCL](https://github.com/ggml-org/llama.cpp/discussions/23313) (Llama-2-7B, compare across GPUs).

## Upstream trackers

- [intel/compute-runtime](https://github.com/intel/compute-runtime/issues): Level Zero / OpenCL driver ([releases](https://github.com/intel/compute-runtime/releases))
- [drm/xe kernel issues](https://gitlab.freedesktop.org/drm/xe/kernel/-/issues): kernel driver, hangs, wedges
- [llama.cpp SYCL issues](https://github.com/ggml-org/llama.cpp/issues?q=is%3Aissue+is%3Aopen+SYCL) and the [SYCL long-term tracker](https://github.com/ggml-org/llama.cpp/discussions/5277)
- [vllm-project/vllm-xpu-kernels](https://github.com/vllm-project/vllm-xpu-kernels): vLLM's XPU kernels
- [intel/llm-scaler](https://github.com/intel/llm-scaler/issues): Intel's B60/B70 serving stack

## Contributing

Send a PR or open an issue: a guide we missed, a workaround that helped you, or a row that's wrong or out of date.
Please link the source (issue, discussion, or your own measurement). Links are checked weekly.

Maintained by [@imdariotoo](https://x.com/imdariotoo) ([riceharvest](https://github.com/riceharvest) on GitHub,
[darioooooo0o](https://huggingface.co/darioooooo0o) on Hugging Face). Content is [CC0](LICENSE).
