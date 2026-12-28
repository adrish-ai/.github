<p align="center">
  <a href="https://adrish.app">
    <img src="https://adrish.app/brand/adrish-app-icon-glossy.png" alt="Adrish AI" width="80" />
  </a>
</p>

<h1 align="center">Adrish AI</h1>

<p align="center">
  <strong>Open-source developer tools for architecture design reviews, low-latency streaming STT benchmarking, and technical interview mastery.</strong>
</p>

<p align="center">
  <a href="https://adrish.app"><strong>adrish.app</strong></a> ·
  <a href="https://adrish.app/compare"><strong>Tool Comparison</strong></a> ·
  <a href="https://www.youtube.com/@Adrish-ai"><strong>YouTube (@Adrish-ai)</strong></a>
</p>

---

### Flagship Open-Source Tools

| Repository | What It Does | Install / Run |
|---|---|---|
| **[`design-doc-lint`](https://github.com/adrish-ai/design-doc-lint)** | Linter & GitHub Action for Architecture RFCs / ADRs (SARIF 2.1.0, Mermaid validation, unquantified scale claims, QPS x payload math check) | `pipx install git+https://github.com/adrish-ai/design-doc-lint.git` |
| **[`local-stt-bench`](https://github.com/adrish-ai/local-stt-bench)** | Reproducible streaming Speech-to-Text latency (`TTFT`, `p99`, `RTF`) & technical-jargon WER benchmark harness (`whisper.cpp`, `faster-whisper`, `mlx-whisper`) | `pipx install git+https://github.com/adrish-ai/local-stt-bench.git` |
| **[`system-design-capacity-estimator`](https://github.com/adrish-ai/system-design-capacity-estimator)** | Spec-driven `capest` CLI with 10 real workload specs, AWS vs. R2 cloud SKU cost mapping, p99 fan-out tail latency, and Mermaid RFC export | `pipx install git+https://github.com/adrish-ai/system-design-capacity-estimator.git` |
| **[`interview-wpm-pacing-cli`](https://github.com/adrish-ai/interview-wpm-pacing-cli)** | `speech-pace` CLI for SRT/VTT/Whisper-JSON per-segment WPM drift, ASCII sparklines, and 16-bit PCM WAV dead-air pause detection | `pipx install git+https://github.com/adrish-ai/interview-wpm-pacing-cli.git` |
| **[`star-story-bank-cli`](https://github.com/adrish-ai/star-story-bank-cli)** | Local-first Markdown + YAML brag-doc & STAR manager (`starbank`) with Okapi BM25 search, Staff-level rubric linter & promo-packet export | `pipx install git+https://github.com/adrish-ai/star-story-bank-cli.git` |
| **[`coding-interview-patterns-checklist`](https://github.com/adrish-ai/coding-interview-patterns-checklist)** | Runnable reference implementations + `pattern-drill` CLI stub generator for all 16 core algorithmic patterns | `pipx install git+https://github.com/adrish-ai/coding-interview-patterns-checklist.git` |
| **[`awesome-system-design-star-interviews`](https://github.com/adrish-ai/awesome-system-design-star-interviews)** | Machine-validated primary-source latency numbers & engineering postmortems JSON dataset (`validate_dataset.py` CI) | `python3 scripts/validate_dataset.py` |

---

<p align="center">
  Built by the team behind <a href="https://adrish.app">Adrish AI</a> · <a href="mailto:support@adrish.app">support@adrish.app</a>
</p>
