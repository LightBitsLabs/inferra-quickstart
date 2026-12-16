# Inferra: a KV-cache tier for vLLM, beyond GPU memory

**KV cache running out of GPU memory?** Inferra adds a persistent cache tier behind your inference engine, so context the model has already processed is reloaded from fast storage and not computed again.

![Inferra: long-context inference without re-prefill](assets/inferra-gpu-stalls.gif)

## What it does

- Extends the KV cache beyond GPU memory (HBM) with a software plugin.
- Works with vLLM today; SGLang is in preview.
- No changes to your model or your application code.
- Deploys on an existing Kubernetes GPU cluster with one command.

## What Lightbits has measured

- More than **70x** faster time to first token on long-context LLM workloads.
- Up to **5x** token throughput.
- Up to **16x** concurrent sessions per node, with tenant isolation.

## How it works

1. When a request arrives, the engine asks the Inferra connector whether it has seen the start of the prompt before.
2. If it has, the saved KV-cache blocks are loaded from the Inferra tier, and the engine skips recomputing them. This is where the time-to-first-token saving comes from.
3. If it has not, the engine computes them as usual and Inferra stores the result for the next request.

## Try it: free for 45 days

1. [Request a trial](https://inferra.lightbitslabs.com/free-trial/?utm_source=organicsocial&utm_medium=github&utm_campaign=inferra-eval).
2. You receive a 45-day license and credentials for the software downloads.
3. Deploy on your GPU nodes with the install guide.
4. Run a benchmark and compare time to first token with and without Inferra.

**What the trial covers:** NVIDIA GPU clusters running vLLM or SGLang, up to 8 GPUs on one node, in a sandbox or staging environment. Not for production use.

## Good to know

Inferra is commercial software from Lightbits Labs. It is not open source. This repository holds the quickstart material only.

## Questions

Open an issue in this repository. A Lightbits engineer will answer.

[Start your free trial](https://inferra.lightbitslabs.com/free-trial/?utm_source=organicsocial&utm_medium=github&utm_campaign=inferra-eval)
