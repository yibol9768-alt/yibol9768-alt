### Yibo Liu

Systems and ML engineer focused on **LLM inference**, **GPU/TPU kernels**, and **agent evaluation**. I contribute CUDA/CuTe, Rust, C, and Python work to upstream inference engines and developer tools, and build reproducible benchmarks for AI agents.

B.Sc. in Information and Computing Science at **Beijing University of Posts and Telecommunications (BUPT)** (’27; admitted to BUPT School of Computer Science M.S. ’27). Open to remote internships in LLM inference, systems, or AI research.

<p>
  <samp>
    <a href="https://www.linkedin.com/in/yibo-liu-aa327a44b/">linkedin</a> ·
    <a href="https://arxiv.org/abs/2611.18642">arxiv</a> ·
    <a href="https://ratchet-bench.pages.dev">ratchet</a> ·
    <a href="https://deepresearcharena.com">deep-research-arena</a> ·
    <a href="https://llm-arcade.pages.dev/">llm-arcade</a>
  </samp>
</p>

<table><tr><td valign="top" width="52%">

### Selected upstream work

- **[FlashInfer](https://github.com/flashinfer-ai/flashinfer)** — SM120 CuTe C++ MLA decode & prefill pipelines ([`#10115`](https://github.com/flashinfer-ai/flashinfer/pull/10115)); FP4 autotune buffer reduction ([`#7006`](https://github.com/flashinfer-ai/flashinfer/pull/7006))
- **[vLLM](https://github.com/vllm-project/vllm)** — H20 block-FP8 MoE tuning, up to 2.0× on Qwen3.5-397B ([`#62148`](https://github.com/vllm-project/vllm/pull/62148)); Rust `vllm-rs` `RLIMIT_NOFILE` ([`#68223`](https://github.com/vllm-project/vllm/pull/68223)); multimodal & warmup fixes ([4 PRs](https://github.com/pulls?q=is%3Apr+is%3Amerged+author%3Ayibol9768-alt+repo%3Avllm-project%2Fvllm))
- **[SGLang](https://github.com/sgl-project/sglang)** — Streaming tool-call parser fixes & chunk-boundary tests ([`#50615`](https://github.com/sgl-project/sglang/pull/50615), [`#50609`](https://github.com/sgl-project/sglang/pull/50609)); SM12x FP8 deterministic invariance ([`#44861`](https://github.com/sgl-project/sglang/pull/44861))
- **[OpenXLA Tokamax](https://github.com/openxla/tokamax)** — TPU v5e `gmm_v2` tile sizing for large weight tiles ([`#2136`](https://github.com/openxla/tokamax/pull/2136))
- **[curl](https://github.com/curl/curl)** — Preserve URL userinfo on same-origin redirects ([`#24455`](https://github.com/curl/curl/pull/24455) / [`d8e5ae3e`](https://github.com/curl/curl/commit/d8e5ae3e785907b489d721ef0e0ec003230541a0))
- **[Nushell](https://github.com/nushell/nushell)** — Streaming `ByteStream` input in `bytes`/`str` commands in Rust ([`#19845`](https://github.com/nushell/nushell/pull/19845), [`#19808`](https://github.com/nushell/nushell/pull/19808))

</td><td valign="top" width="48%">

### Research & benchmarks

- **[RATCHET](https://github.com/yibol9768-alt/ratchet-bench)** ([paper](https://arxiv.org/abs/2611.18642) · [live](https://ratchet-bench.pages.dev)) — Interactive benchmark of what agents lose across 300-character handoffs (56 hidden-rule worlds, 25k+ evaluated lives)
- **[Deep Research Arena](https://github.com/yibol9768-alt/deep-research-arena)** ([live](https://deepresearcharena.com)) — Controlled web-sandbox benchmark for deep-research agents with citation grounding & Bradley–Terry / Elo rankings
- **[LLM Arcade](https://github.com/yibol9768-alt/llm-arcade)** ([live](https://llm-arcade.pages.dev/)) — Playable benchmark and blind A/B arena for models and coding harnesses
- **[ScholarMind](https://github.com/yibol9768-alt/ScholarMind)** — Nine-module traceable research workflow with live progress and human review (FastAPI, React/TS)
- **[HybridAttn](https://github.com/yibol9768-alt/HybridAttn)** — Hybrid linear/softmax attention and state-cache probing experiments

</td></tr></table>

### Upstream PR log

<!-- MERGED-PRS:START -->
**24 merged PRs · 13 upstream repositories** · <a href="https://github.com/pulls?q=is%3Apr+author%3Ayibol9768-alt+is%3Amerged+is%3Apublic+-user%3Ayibol9768-alt">view on GitHub</a>

<a href="https://github.com/pulls?q=is%3Apr+is%3Amerged+author%3Ayibol9768-alt+repo%3Avllm-project%2Fvllm">vllm</a> (6) · <a href="https://github.com/pulls?q=is%3Apr+is%3Amerged+author%3Ayibol9768-alt+repo%3Asgl-project%2Fsglang">sglang</a> (3) · <a href="https://github.com/pulls?q=is%3Apr+is%3Amerged+author%3Ayibol9768-alt+repo%3Aflashinfer-ai%2Fflashinfer">flashinfer</a> (2) · <a href="https://github.com/pulls?q=is%3Apr+is%3Amerged+author%3Ayibol9768-alt+repo%3Anushell%2Fnushell">nushell</a> (2) · <a href="https://github.com/pulls?q=is%3Apr+is%3Amerged+author%3Ayibol9768-alt+repo%3Adeepset-ai%2Fhaystack-core-integrations">haystack-core-integrations</a> (2) · <a href="https://github.com/pulls?q=is%3Apr+is%3Amerged+author%3Ayibol9768-alt+repo%3Ahuggingface%2Ftransformers">transformers</a> (2) · <a href="https://github.com/curl/curl/commits?author=yibol9768-alt">curl</a> (1) · <a href="https://github.com/pulls?q=is%3Apr+is%3Amerged+author%3Ayibol9768-alt+repo%3Aopenxla%2Ftokamax">tokamax</a> (1) · <a href="https://github.com/pulls?q=is%3Apr+is%3Amerged+author%3Ayibol9768-alt+repo%3ALMCache%2FLMCache">LMCache</a> (1) · <a href="https://github.com/pulls?q=is%3Apr+is%3Amerged+author%3Ayibol9768-alt+repo%3Avllm-project%2Fhumming">humming</a> (1) · <a href="https://github.com/pulls?q=is%3Apr+is%3Amerged+author%3Ayibol9768-alt+repo%3Avllm-project%2Fsemantic-router">semantic-router</a> (1) · <a href="https://github.com/pulls?q=is%3Apr+is%3Amerged+author%3Ayibol9768-alt+repo%3Alivekit%2Fagents">livekit/agents</a> (1) · <a href="https://github.com/pulls?q=is%3Apr+is%3Amerged+author%3Ayibol9768-alt+repo%3Aag2ai%2Fag2">ag2ai/ag2</a> (1)

<details>
<summary>Full PR list (24 PRs across 13 repos)</summary>

<table width="100%">
  <thead>
    <tr>
      <th width="320" align="left" scope="col">Repository</th>
      <th width="80" align="center" scope="col">PRs</th>
      <th width="460" align="left" scope="col">Merged</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong><a href="https://github.com/flashinfer-ai/flashinfer">flashinfer-ai/flashinfer</a></strong></td>
      <td align="center"><a href="https://github.com/pulls?q=is%3Apr+is%3Amerged+author%3Ayibol9768-alt+repo%3Aflashinfer-ai%2Fflashinfer">2</a></td>
      <td><a href="https://github.com/flashinfer-ai/flashinfer/pull/7006">#7006</a> · <a href="https://github.com/flashinfer-ai/flashinfer/pull/10115">#10115</a></td>
    </tr>
    <tr>
      <td><strong><a href="https://github.com/curl/curl">curl/curl</a></strong></td>
      <td align="center"><a href="https://github.com/curl/curl/commits?author=yibol9768-alt">1</a></td>
      <td><a href="https://github.com/curl/curl/pull/24455">#24455</a> (<a href="https://github.com/curl/curl/commit/d8e5ae3e785907b489d721ef0e0ec003230541a0">commit</a>)</td>
    </tr>
    <tr>
      <td><strong><a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></strong></td>
      <td align="center"><a href="https://github.com/pulls?q=is%3Apr+is%3Amerged+author%3Ayibol9768-alt+repo%3Avllm-project%2Fvllm">6</a></td>
      <td><a href="https://github.com/vllm-project/vllm/pull/62148">#62148</a> · <a href="https://github.com/vllm-project/vllm/pull/68223">#68223</a> · <a href="https://github.com/vllm-project/vllm/pull/68055">#68055</a> · <a href="https://github.com/vllm-project/vllm/pull/67904">#67904</a> · <a href="https://github.com/vllm-project/vllm/pull/67813">#67813</a> · <a href="https://github.com/vllm-project/vllm/pull/67469">#67469</a></td>
    </tr>
    <tr>
      <td><strong><a href="https://github.com/nushell/nushell">nushell/nushell</a></strong></td>
      <td align="center"><a href="https://github.com/pulls?q=is%3Apr+is%3Amerged+author%3Ayibol9768-alt+repo%3Anushell%2Fnushell">2</a></td>
      <td><a href="https://github.com/nushell/nushell/pull/19845">#19845</a> · <a href="https://github.com/nushell/nushell/pull/19808">#19808</a></td>
    </tr>
    <tr>
      <td><strong><a href="https://github.com/openxla/tokamax">openxla/tokamax</a></strong></td>
      <td align="center"><a href="https://github.com/pulls?q=is%3Apr+is%3Amerged+author%3Ayibol9768-alt+repo%3Aopenxla%2Ftokamax">1</a></td>
      <td><a href="https://github.com/openxla/tokamax/pull/2136">#2136</a></td>
    </tr>
    <tr>
      <td><strong><a href="https://github.com/deepset-ai/haystack-core-integrations">deepset-ai/haystack-core-integrations</a></strong></td>
      <td align="center"><a href="https://github.com/pulls?q=is%3Apr+is%3Amerged+author%3Ayibol9768-alt+repo%3Adeepset-ai%2Fhaystack-core-integrations">2</a></td>
      <td><a href="https://github.com/deepset-ai/haystack-core-integrations/pull/4280">#4280</a> · <a href="https://github.com/deepset-ai/haystack-core-integrations/pull/4268">#4268</a></td>
    </tr>
    <tr>
      <td><strong><a href="https://github.com/LMCache/LMCache">LMCache/LMCache</a></strong></td>
      <td align="center"><a href="https://github.com/pulls?q=is%3Apr+is%3Amerged+author%3Ayibol9768-alt+repo%3ALMCache%2FLMCache">1</a></td>
      <td><a href="https://github.com/LMCache/LMCache/pull/6937">#6937</a></td>
    </tr>
    <tr>
      <td><strong><a href="https://github.com/vllm-project/humming">vllm-project/humming</a></strong></td>
      <td align="center"><a href="https://github.com/pulls?q=is%3Apr+is%3Amerged+author%3Ayibol9768-alt+repo%3Avllm-project%2Fhumming">1</a></td>
      <td><a href="https://github.com/vllm-project/humming/pull/240">#240</a></td>
    </tr>
    <tr>
      <td><strong><a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></strong></td>
      <td align="center"><a href="https://github.com/pulls?q=is%3Apr+is%3Amerged+author%3Ayibol9768-alt+repo%3Asgl-project%2Fsglang">3</a></td>
      <td><a href="https://github.com/sgl-project/sglang/pull/50615">#50615</a> · <a href="https://github.com/sgl-project/sglang/pull/50609">#50609</a> · <a href="https://github.com/sgl-project/sglang/pull/44861">#44861</a></td>
    </tr>
    <tr>
      <td><strong><a href="https://github.com/vllm-project/semantic-router">vllm-project/semantic-router</a></strong></td>
      <td align="center"><a href="https://github.com/pulls?q=is%3Apr+is%3Amerged+author%3Ayibol9768-alt+repo%3Avllm-project%2Fsemantic-router">1</a></td>
      <td><a href="https://github.com/vllm-project/semantic-router/pull/7204">#7204</a></td>
    </tr>
    <tr>
      <td><strong><a href="https://github.com/livekit/agents">livekit/agents</a></strong></td>
      <td align="center"><a href="https://github.com/pulls?q=is%3Apr+is%3Amerged+author%3Ayibol9768-alt+repo%3Alivekit%2Fagents">1</a></td>
      <td><a href="https://github.com/livekit/agents/pull/8571">#8571</a></td>
    </tr>
    <tr>
      <td><strong><a href="https://github.com/ag2ai/ag2">ag2ai/ag2</a></strong></td>
      <td align="center"><a href="https://github.com/pulls?q=is%3Apr+is%3Amerged+author%3Ayibol9768-alt+repo%3Aag2ai%2Fag2">1</a></td>
      <td><a href="https://github.com/ag2ai/ag2/pull/3684">#3684</a></td>
    </tr>
    <tr>
      <td><strong><a href="https://github.com/huggingface/transformers">huggingface/transformers</a></strong></td>
      <td align="center"><a href="https://github.com/pulls?q=is%3Apr+is%3Amerged+author%3Ayibol9768-alt+repo%3Ahuggingface%2Ftransformers">2</a></td>
      <td><a href="https://github.com/huggingface/transformers/pull/50758">#50758</a> · <a href="https://github.com/huggingface/transformers/pull/50763">#50763</a></td>
    </tr>
  </tbody>
</table>

<sub>Auto-updated every 30 min. Includes CLI-merged PRs landed on upstream default branches.</sub>
</details>
<!-- MERGED-PRS:END -->

<sub><strong>Stack:</strong> Python · C++ / CUDA / CuTe / Triton · Rust · PyTorch · JAX · FastAPI · TypeScript</sub>
