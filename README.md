# Generating 5G Base-Station Code with NVIDIA NIM — an OpenAirInterface Integration Guide

> A practical, reproducible walkthrough of using a **local LLM served by [NVIDIA NIM](https://www.nvidia.com/en-us/ai/inference-microservices/)** (Nemotron-Nano-9B-v2) to **generate, build, and deploy MAC-layer scheduler code into a live [OpenAirInterface](https://openairinterface.org/) 5G base station**, validated end-to-end on a real 5G testbed.

This is an experience report + how-to. It documents *what worked*, *why NIM made it practical*, and the *exact pipeline* so others can reproduce the approach on their own RAN testbeds. Contributions, questions, and issues are welcome.

![Architecture](docs/architecture.png)

---

## 1. Why we did this

Modern Open RAN lets you change how a base station behaves by editing software (e.g. the MAC scheduler that decides how radio resources are shared across users). But writing and integrating that code is slow and expert-heavy.

We asked a simple question: **can a local LLM read the base-station source + docs and produce scheduler code that actually compiles and runs on a real gNB?** The short answer is **yes** — and the part that made it *practical* rather than a research toy was serving the model with **NVIDIA NIM**.

This guide is the recipe.

---

## 2. Why NVIDIA NIM (and not a raw model server)

We compared three ways of running the *same* local model under an identical prompt. NIM was the fastest by a wide margin:

| Serving method | Time-to-first-token | Generation speed |
|---|---:|---:|
| 🤗 Transformers (PyTorch) | 13.94 s | 8.1 tok/s |
| vLLM | 5.12 s | 22.3 tok/s |
| **NVIDIA NIM** | **2.68 s** | **42.4 tok/s** |

Beyond raw speed, NIM removed almost all of the operational friction that usually kills this kind of project:

- **Drop-in REST API.** NIM exposes an OpenAI-compatible endpoint. Our build pipeline calls it with a few lines — no custom serving stack to babysit.
- **GPU-optimized out of the box.** The inference runtime is pre-tuned for NVIDIA GPUs, so we got reproducible, production-grade throughput without hand-tuning a server.
- **Swap the model, keep the code.** Because the API stays the same across models, we could change the underlying LLM without touching the integration — useful as better models ship.
- **Clean Kubernetes deployment.** NIM ships as a container/pod, which fit naturally next to the rest of our cloud-native RAN.
- **LoRA adapter support.** NIM officially supports LoRA adapters, so a domain-tuned model (e.g. telecom-specialized) can be hot-swapped onto the same pod later.

For an iterative *generate → build → test* loop, "fast first token + fast tokens + a stable API" is exactly what you want. NIM gave us all three.

---

## 3. Testbed at a glance

End-to-end 5G stack, all software-defined and reproducible:

- **Core network:** OpenAirInterface 5G Core (3GPP Rel-16 SBA) — AMF, SMF, UPF, UDM/AUSF/NRF, MySQL subscriber DB
- **Base station:** OpenAirInterface gNB (RRC/SDAP · PDCP · RLC · MAC · PHY)
- **RIC:** FlexRIC (O-RAN near-RT RIC) connected over the **E2** interface, with a monitoring xApp
- **Radio/UE:** real 5G dongle (single-UE validation)
- **AI infra:** NVIDIA NIM pod on **Sionna Research Kit / DGX Spark**, scheduled by **Kubernetes + NVIDIA GPU Operator** (device-plugin, container-toolkit, feature-discovery, DCGM-exporter)

---

## 4. The pipeline

```
 ┌── Input Prompt ──────────────┐      ┌── NVIDIA NIM Pod ──┐      ┌── Generated code ──┐      ┌── Build & Deploy ──┐
 │ • OAI MAC scheduler source   │ ───▶ │ Nemotron-Nano-9B-v2│ ───▶ │ gNB MAC scheduler  │ ───▶ │ Dockerfile.gNB.RR  │
 │ • OAI mac-usage doc          │      │ (REST API)         │      │ (.c)               │      │ → image → container│
 │ • reference paper / template │      └────────────────────┘      └────────────────────┘      └─────────┬──────────┘
 └──────────────────────────────┘                                                                        │
                ▲                                                                          deploy into gNB MAC
                └──────────────────────── performance logs (CN · gNB · xApp) ◀──────────────────────────┘
```

### Step 1 — Serve the model with NIM

Deploy the NIM container/pod (Kubernetes + GPU Operator handles GPU scheduling). Once up, you have an OpenAI-compatible endpoint, e.g. `http://<nim-host>:8000/v1/chat/completions`.

> Tip: verify the GPU is visible to the pod (`nvidia-smi` inside the container, DCGM-exporter metrics) before sending any prompt.

### Step 2 — Build the prompt

Feed the model the three things it needs to stay on-spec:

1. The **OAI DL MAC scheduler source** (the file/class it must mirror),
2. The official **`mac-usage` documentation**, and
3. A **format constraint**: emit *only* a code block, keep the file name / class name / method names exactly matching the template, and skip prose.

Constraining the output format mattered a lot — it minimized tokens and made the result directly buildable.

### Step 3 — Generate

Call the NIM endpoint. The model returns a single scheduler source file. We added a tiny check that the file name, class name, and method signatures match the expected template *before* accepting the output.

### Step 4 — Build

Drop the generated file into the gNB source tree and build a gNB image:

```bash
# illustrative
docker build -f Dockerfile.gNB.RR -t oai-gnb:rr-generated .
```

### Step 5 — Deploy & verify

Run the new gNB container so the LLM-generated scheduler executes in the **real MAC layer**. Bring up the core, attach the UE (5G dongle), and watch the logs:

- **CN container log** — UE registration / PDU session
- **gNB container log** — scheduler running, RB allocation
- **monitor xApp log** (over E2) — live KPIs from the RIC

---

## 5. Results

- **It compiled and ran.** The scheduler code generated by Nemotron-via-NIM was built into the gNB image *as-is* and executed in the live MAC layer — confirmed across CN, gNB, and xApp logs with a real UE attached.
- **The loop was fast.** Thanks to NIM's low time-to-first-token and high token rate, the *generate → build → test* cycle stayed tight enough to iterate on different scheduler variants in one sitting.
- **The integration was stable.** The same REST call worked unchanged as we swapped schedulers and rebuilt images.

> Scope/limitation: validation was done with a **single UE**, so this demonstrates *functional* correctness of generated code, not a quantitative multi-UE performance comparison. That's the natural next step.

---

## 6. What this buys you for network operation

- **Lower the bar to changing RAN behavior.** An operator/engineer can describe intent and get buildable base-station code, instead of hand-writing low-level logic.
- **Reproducible, on-prem, private.** The whole loop runs on local GPUs via NIM — no source code or operational data leaves the cluster.
- **Future-proof.** Swap in a stronger or LoRA-tuned model later without re-plumbing the pipeline (e.g. a city-tuned vs. rural-tuned adapter on the same NIM pod).

---

## 7. Reproduce / extend

If you're trying this on your own testbed and get stuck, **open an issue** — the failure modes (GPU not visible to the pod, image build mismatches, E2 setup) are exactly the things worth documenting together.

## 8. References

- NVIDIA NIM — https://www.nvidia.com/en-us/ai/inference-microservices/
- OpenAirInterface — https://openairinterface.org/ · MAC usage doc: `doc/MAC/mac-usage.md`
- FlexRIC (O-RAN near-RT RIC) — https://gitlab.eurecom.fr/mosaic5g/flexric
- NVIDIA GPU Operator — https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/
- NVIDIA Sionna Research Kit — https://github.com/NVlabs/sionna

---

*This guide documents an integration approach for research/educational use. Code snippets are illustrative; adapt paths, image names, and OAI branch to your environment.*
