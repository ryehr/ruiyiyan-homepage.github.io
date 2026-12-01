---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>

I am a Ph.D. student at the [Language Media Processing Lab](https://nlp.ist.i.kyoto-u.ac.jp/EN/), Graduate School of Informatics, Kyoto University, advised by Associate Professor Yugo Murawaki.

My earlier work is on the security of text that language models generate — **linguistic steganography and watermarking**, where I looked at how provable guarantees hold up once a message has to survive a real channel, and at what the tokenizer quietly breaks along the way. I also [surveyed that field](https://arxiv.org/abs/2608.29077).

My current focus is **memory in large language models and the agents built on them**, and my work covers all three forms that memory takes:

- **Latent memory**, kept as per-layer hidden states: [MemDefrag](https://arxiv.org/abs/2607.05969) finds that a few middle layers consistently concentrate their attention on the memory fragment a query needs, and uses this built-in tracing signal to rank, reorder and filter stored memories and to forget the least informative ones. Without any training, it keeps 43.0% knowledge retention after 50 memory updates, against 17.4% and 17.6% for MemoryLLM and M+.
- **Token memory**, the text a model reads in its context: attention-based rerankers query their retrieval heads with the question alone, which says little about where the evidence is. [Re³Rank](https://arxiv.org/abs/2611.02550) lets the model reason first and uses its reasoning trace as the attention query, training the generator and the scorer jointly through a straight-through estimator. Across 9 benchmarks, the 4B model beats the strongest of 11 baseline rerankers by 3.11 NDCG@10, and even the 0.6B model outperforms rerankers of up to 32B parameters.
- **Parametric memory**, written into the model's weights: context distillation moves a document from the context into parameters, through a teacher that answers questions about the document and a student that answers from the distilled memory. [RoDeL](https://arxiv.org/abs/2611.37263) trains the two roles as separate adapters on a frozen base model so that they co-evolve, rewarding the teacher by how well the student answers once the teacher's answers are distilled. Trained on only 270 documents, one of its two variants performs best on every one of 2 in-domain and 8 out-of-domain datasets, leading the best baseline on average by up to 9.6 points in domain and 3.5 out of domain.

I am supported by a [JSPS Research Fellowship for Young Scientists (DC2)](https://www.jsps.go.jp/english/e-pd/index.html) and the Kyoto University DoGS SPRING Program. You can find my work on <a href='https://scholar.google.com/citations?user=Wfkf1S4AAAAJ'>Google Scholar</a> <a href='https://scholar.google.com/citations?user=Wfkf1S4AAAAJ'><img src="https://img.shields.io/endpoint?url={{ url | url_encode }}&logo=Google%20Scholar&labelColor=f6f6f6&color=9cf&style=flat&label=citations"></a>.

I am always happy to talk about memory in LLMs and agents, retrieval, steganography, or watermarking — feel free to reach out by [email](mailto:ruiyi@nlp.ist.i.kyoto-u.ac.jp).

# 🔥 News
- *2026.11*: &nbsp;📢 Released *RoDeL: Role-Decoupled Learning for Context Distillation*.
- *2026.11*: &nbsp;📢 Released *Re³Rank: Listwise Reranking with Reasoning-Conditioned Retrieval Heads*.
- *2026.08*: &nbsp;🎉 Two papers accepted to **EMNLP 2026**: *MemDefrag* and our survey on linguistic steganography.
- *2026.04*: &nbsp;🎉 Two papers accepted to **ACL 2026**: *Efficient Provably Secure Linguistic Steganography via Range Coding* and *Anchored Sliding Window*.
- *2025.12*: &nbsp;💻 Started a research internship at **Tencent (Tokyo)**, working on memory for LLM agents.
- *2025.09*: &nbsp;🎖 Selected for the **JSPS Research Fellowship for Young Scientists (DC2)** (term: 2026.04 – 2028.03).
- *2025.08*: &nbsp;🎉 One paper accepted to **EMNLP 2025** on tokenization inconsistency in steganography and watermarking.
- *2024.10*: &nbsp;🎓 Started my Ph.D. at **Kyoto University** as a DoGS SPRING Fellow.

# 📝 Publications

<sup>\*</sup> All papers below are first-author. See [Google Scholar](https://scholar.google.com/citations?user=Wfkf1S4AAAAJ) for the complete list.

- **MemDefrag: Latent Memory Defragmentation for Large Language Models**, **Ruiyi Yan**, Zhuoyuan Mao, Yiwen Guo, **EMNLP 2026** \| [<i class="ai ai-arxiv"></i> **arXiv**](https://arxiv.org/abs/2607.05969) \| [<i class="fab fa-github"></i> **Code**](https://github.com/ryehr/MemDefrag)

- **A Comprehensive Survey on Linguistic Steganography: Methods, Countermeasures, Evaluation, and Challenges**, **Ruiyi Yan**, Chenhui Chu, Zhongliang Yang, Yugo Murawaki, **EMNLP 2026** \| [<i class="ai ai-arxiv"></i> **arXiv**](https://arxiv.org/abs/2608.29077)

- **Efficient Provably Secure Linguistic Steganography via Range Coding**, **Ruiyi Yan**, Yugo Murawaki, **ACL 2026**, pp. 890–907 \| [<i class="ai ai-open-access"></i> **Paper**](https://aclanthology.org/2026.acl-long.39/) \| [<i class="ai ai-arxiv"></i> **arXiv**](https://arxiv.org/abs/2604.08052) \| [<i class="fab fa-github"></i> **Code**](https://github.com/ryehr/RRC_steganography)

- **Anchored Sliding Window: Toward Robust and Imperceptible Linguistic Steganography**, **Ruiyi Yan**, Shiao Meng, Yugo Murawaki, **ACL 2026**, pp. 993–1012 \| [<i class="ai ai-open-access"></i> **Paper**](https://aclanthology.org/2026.acl-long.44/) \| [<i class="ai ai-arxiv"></i> **arXiv**](https://arxiv.org/abs/2604.09066) \| [<i class="fab fa-github"></i> **Code**](https://github.com/ryehr/ASW_steganography)

- **Addressing Tokenization Inconsistency in Steganography and Watermarking Based on Large Language Models**, **Ruiyi Yan**, Yugo Murawaki, **EMNLP 2025**, pp. 7076–7098 \| [<i class="ai ai-open-access"></i> **Paper**](https://aclanthology.org/2025.emnlp-main.361/) \| [<i class="fab fa-github"></i> **Code**](https://github.com/ryehr/Consistency)

- **TokenFree: A Tokenization-Free Generative Linguistic Steganographic Approach with Enhanced Imperceptibility**, **Ruiyi Yan**, Tian Song, Yating Yang, **IEEE SMC 2024**, pp. 449–455 \| [<i class="ai ai-ieee"></i> **Paper**](https://ieeexplore.ieee.org/document/10831652) \| [<i class="fab fa-github"></i> **Code**](https://github.com/ryehr/TokenFree)

- **A Near-Imperceptible Disambiguating Approach via Verification for Generative Linguistic Steganography**, **Ruiyi Yan**, Tian Song, Yating Yang, **IEEE SMC 2024**, pp. 1638–1643 \| [<i class="ai ai-ieee"></i> **Paper**](https://ieeexplore.ieee.org/document/10831370) \| [<i class="fab fa-github"></i> **Code**](https://github.com/ryehr/Verification-disambiguation)

- **A Secure and Disambiguating Approach for Generative Linguistic Steganography**, **Ruiyi Yan**, Yating Yang, Tian Song, **IEEE Signal Processing Letters**, vol. 30, pp. 1047–1051, 2023 \| [<i class="ai ai-ieee"></i> **Paper**](https://doi.org/10.1109/LSP.2023.3302749) \| [<i class="fab fa-github"></i> **Code**](https://github.com/ryehr/MWIS-disambiguation)

## Preprints and Manuscripts under Review

- **RoDeL: Role-Decoupled Learning for Context Distillation**, **Ruiyi Yan**, Zhuoyuan Mao, Yugo Murawaki, Yiwen Guo, *arXiv preprint, 2026* \| [<i class="ai ai-arxiv"></i> **arXiv**](https://arxiv.org/abs/2611.37263) \| [<i class="fab fa-github"></i> **Code**](https://github.com/ryehr/RoDeL)

- **Re³Rank: Listwise Reranking with Reasoning-Conditioned Retrieval Heads**, **Ruiyi Yan**, Zhuoyuan Mao, Yugo Murawaki, Yiwen Guo, *arXiv preprint, 2026* \| [<i class="ai ai-arxiv"></i> **arXiv**](https://arxiv.org/abs/2611.02550) \| [<i class="fab fa-github"></i> **Code**](https://github.com/ryehr/RE3RANK) \| [🤗 **Models**](https://huggingface.co/collections/Ryehr/re3rank-6ae816c96f893091e4e93ca9)

- **HiTMS: A High-Throughput Multi-Stream Linguistic Steganography Framework**, **Ruiyi Yan**, Zhongliang Yang, Yugo Murawaki, *under review* \| [<i class="ai ai-arxiv"></i> **arXiv**](https://arxiv.org/abs/2607.23597) \| [<i class="fab fa-github"></i> **Code**](https://github.com/ryehr/HiTMS_steganography)

# 🎖 Honors and Awards
- *2026.04 – 2028.03*, JSPS Research Fellowship for Young Scientists (DC2), Japan Society for the Promotion of Science.
- *2024.10 – 2027.09*, DoGS Fellow, Kyoto University DoGS SPRING Program.

# 📖 Educations
- *2024.10 – present*, Ph.D. student in Informatics (Intelligence Science and Technology), Kyoto University, Kyoto, Japan.
- *2021.09 – 2024.06*, M.S. in Cyberspace Security, Beijing Institute of Technology, Beijing, China.
- *2017.09 – 2021.06*, B.E. in Network Engineering, University of Electronic Science and Technology of China, Chengdu, China.

# 💻 Research Experience
- *2025.12 – 2026.11*, Research Intern, **Tencent**, Tokyo, Japan. Memory of LLM agents.
- *2024.10 – present*, Ph.D. Research, **Kyoto University**, Kyoto, Japan. Steganography and watermarking based on LLMs.

# 🛠 Skills
- **Programming**: Python, PyTorch, C.
- **Languages**: Chinese (Mandarin, native), English (CEFR C1), Japanese (studying, around JLPT N3–N2).
