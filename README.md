# Dipankar Chettri

I build AI and backend systems in Bangalore. I'm in the final year of my B.E. in AI and Data Science at Shridevi Institute of Engineering and Technology. I lead [Essential Engineers](https://github.com/Essential-Engineers) and contribute to [QuTiP](https://github.com/qutip/qutip/pulls?q=is%3Apr+is%3Amerged+author%3Adipankarchettri).

[Portfolio](https://dipankarchettri.github.io/) · [Résumé](https://dipankarchettri.github.io/Dipankar_Chettri_Resume.pdf) · [LinkedIn](https://www.linkedin.com/in/dipankarchettri/) · [Email](mailto:dipankarchettri12345@gmail.com)

## What I've been working on

**[KernelWitness](https://github.com/Essential-Engineers/kernelwitness)** checks AI-generated Triton kernels for correctness and speed. I designed the audit and added a static code policy that checks the source before execution. On our [96-kernel regression set](https://github.com/Essential-Engineers/kernelwitness/blob/main/docs/results.md), runtime tests alone accepted 21 of 67 faulty kernels. With the policy enabled, v4.4 rejected all 67 and accepted all 29 valid kernels.

**[Paaludar](https://paaludar.online)** lets members of women's self-help groups report production and vote on payouts over an ordinary phone call in Kannada or Hindi. We kept pricing and payout calculations in deterministic code. The [prototype](https://github.com/Essential-Engineers/paaludar) uses simulated orders and payments.

**[Multilingual Qwen](https://github.com/dipankarchettri/multilingual-if-qwen3.5-4b)** — I fine-tuned Qwen3.5-4B on 12 languages and evaluated it across 29 on Marco-Bench-MIF. The share of prompts where the model followed every instruction rose from 62.5% to 68.4% overall and from 68.4% to 72.7% across the 17 languages excluded from fine-tuning. [Model](https://huggingface.co/dadodido/Qwen3.5-4B-MIF-LoRA) · [Dataset](https://huggingface.co/datasets/dadodido/mif-verified-multilingual)

## Quantum computing

My team won the VTU Qiskit Fall Fest 2026 with [Nirikshak](https://github.com/Essential-Engineers/nirikshak). In tests on IBM quantum processors, it flagged all 77 attacked sessions and raised false alarms in 4 of 75 sessions without an attack.

My eight merged QuTiP pull requests include fixes for a [stochastic solver crash](https://github.com/qutip/qutip/pull/3096) and a [mismatched test seed](https://github.com/qutip/qutip/pull/3099), plus [HEOM solver documentation](https://github.com/qutip/qutip/pull/3105).

## Research

Building on [my dissertation](https://github.com/dipankarchettri/ECD-TSP), I developed a system for routing electric delivery vans and scheduling charging. In a 100-customer Bengaluru simulation, re-planning the affected van and its two nearest neighbours reduced mean costs by 1.3% compared with direct repair. Whole-fleet re-planning achieved similar savings with a larger search budget. [Benchmark results](https://github.com/dipankarchettri/ECD-TSP/blob/main/docs/10_results.md) I also work on [Kannada book OCR](https://dipankarchettri.github.io/#kannada-ocr) with Kannada Ganaka Parishat to prepare training text from scanned books.

I'm open to internships, full-time engineering roles and research collaborations. [Get in touch](mailto:dipankarchettri12345@gmail.com).
