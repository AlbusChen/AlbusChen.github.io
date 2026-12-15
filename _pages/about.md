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

# 🔈 About Me
Currently I am a PhD student in the Information Systems Technology and Design (ISTD) pillar at the **Singapore University of Technology and Design (SUTD)**, where I joined in September 2024. I am fortunate to be supervised by Professor [Wenxuan Zhang](https://isakzhang.github.io/) and to be a member of the [iNLP Lab](https://isakzhang.github.io/group.html) at SUTD. My research focuses on **LLM Efficiency** and **Multi-Agent Communication**.

Before joining SUTD, I received my Master of Library & Information Science from **East China Normal University** (2022–2024). Prior to that, I completed dual bachelor's degrees — in Business Administration from **East China Normal University** and in Global BBA from **Emlyon Business School** (2018–2022).

> 💼 **Open to Internship Opportunities.** I’m currently looking for a **full-time internship** and am open to a wide range of roles and areas. I’m available for **3–6 months**, with the option to extend, and I’m flexible on location. Please feel free to reach out if you’d like to connect or know of an opportunity!

📧 chen_huang[at]mymail[dot]sutd[dot]edu[dot]sg


<span class='anchor' id='news'></span>

# 🔥 News and Events
- *2026.10*: &nbsp;🎉 New preprint "Beyond Perfect Teammates: Multi-Agent Collaboration with Unreliable Colleagues" is now available on arXiv.
- *2026.10*: &nbsp;🌟 I will be attending **COLM 2026** in San Francisco. If you are around, feel free to reach out — I would be happy to connect!
- *2026.07*: &nbsp;🎉 Paper "MoltNet: Understanding Social Behavior of AI Agents in the Agent-Native MoltBook" accepted to **COLM 2026**. It was also accepted to the **COLM 2026 Workshop on Agent Behavior**.
- *2026.06*: &nbsp;🎉 New preprint "What Should Agents Say? Action-state Communication for Efficient Multi-Agent Systems" is now available on arXiv.
- *2026.04*: &nbsp;🌟 I will be attending **ICLR 2026** in Rio de Janeiro, Brazil. If you are around, feel free to reach out — always happy to connect!
- *2026.02*: &nbsp;🎉 New project [MoltNet](https://inlp-lab.github.io/MoltNet/) — understanding social behavior of AI agents in the agent-native MoltBook — is now available on arXiv.
- *2026*: &nbsp;🎉 Paper "PEAR: Phase Entropy Aware Reward for Efficient Reasoning" accepted at **ICLR 2026**.
- *2025*: &nbsp;🎉 Paper "Text Clustering as Classification with LLMs" accepted at **SIGIR-AP 2025**.
- *2025*: &nbsp;🎉 Paper "Through the Valley: Path to Effective Long CoT Training for Small Language Models" accepted at **EMNLP 2025**.

<span class='anchor' id='publications'></span>

# 📝 Publications 

- [Beyond Perfect Teammates: Multi-Agent Collaboration with Unreliable Colleagues](https://arxiv.org/abs/2610.16117), **C. Huang**, Y. Zhang, Y. Wu, Y. Deng, W. Zhang, *arXiv preprint arXiv:2610.16117, 2026* \| [[Code]](https://github.com/iNLP-Lab/UnCoBench) \| [[Dataset]](https://huggingface.co/datasets/iNLP-Lab/UnCoBench)

- [What Should Agents Say? Action-state Communication for Efficient Multi-Agent Systems](https://arxiv.org/abs/2606.05304), **C. Huang**, Y. Wu, W. Zhang, *arXiv preprint arXiv:2606.05304, 2026* \| [[Code]](https://github.com/iNLP-Lab/PACT)

- [MoltNet: Understanding Social Behavior of AI Agents in the Agent-Native MoltBook](https://arxiv.org/abs/2602.13458), Y. Feng, **C. Huang**, Z. Man, R. Tan, L.P. Hoang, S. Xu, W. Zhang, *COLM 2026* \| [[Project Page]](https://inlp-lab.github.io/MoltNet/)

- [PEAR: Phase Entropy Aware Reward for Efficient Reasoning](https://proceedings.iclr.cc/paper_files/paper/2026/file/347109da60005491188d2d36ad0dde21-Paper-Conference.pdf), **C. Huang**, W. Lu, W. Zhang, *ICLR 2026* \| [[Code]](https://github.com/iNLP-Lab/PEAR)

- [Text Clustering as Classification with LLMs](https://dl.acm.org/doi/pdf/10.1145/3767695.3769519), **C. Huang**, G. He, *Proceedings of SIGIR-AP 2025* \| [[Code]](https://github.com/ECNU-Text-Computing/Text-Clustering-via-LLM)

- [Through the Valley: Path to Effective Long CoT Training for Small Language Models](https://aclanthology.org/2025.emnlp-main.251.pdf), R. Luo, J. Li, **C. Huang**, W. Lu, *Proceedings of EMNLP 2025*

- [Few-Shot Medical Relation Extraction via Prompt Tuning Enhanced Pre-trained Language Model](https://www.sciencedirect.com/science/article/abs/pii/S0925231225004242), G. He, **C. Huang**, *Neurocomputing 633, 129752, 2025*

<span class='anchor' id='projects'></span>

# 💡 Projects

- [GameForge-Harness](https://albuschen.github.io/GameForge-Harness/): An open game-development harness that gives AI agents room to build and independently verifies the games they deliver.

<span class='anchor' id='educations'></span>

# 📖 Educations
- *2024.09 - 2028.06 (expected)*, Doctor of Philosophy (PhD), Information Systems Technology and Design (ISTD), **Singapore University of Technology and Design (SUTD)**, Singapore.
- *2022.09 - 2024.06*, Master of Library & Information Science (MLIS), **East China Normal University**, Shanghai, China. Main research focus: Natural Language Processing.
- *2020.09 - 2022.06*, Bachelor, Global Bachelor Business Administration, **Emlyon Business School**, France.
- *2018.09 - 2020.06*, Bachelor, Business Administration, **East China Normal University**, Shanghai, China.

<span class='anchor' id='internships'></span>

# 💻 Internships
- *2023.05 - 2023.11*, NLP Intern, **China Pacific Insurance (Group) Co Ltd (CPIC)**, Shanghai, China.
  - Deployed large language models (ChatGLM2-6b) from scratch with API serving via FastAPI and OpenAI-compatible format.
  - Explored quantization-based low-cost deployment, achieving local inference under 7 GB GPU memory.
  - Fine-tuned LLMs using P-Tuning v2 and full-parameter fine-tuning with DeepSpeed-Chat.
  - Designed a task-oriented dialogue (TOD) workflow for CPIC's intelligent voice customer service, covering intent recognition, entity slot extraction, and multi-turn dialogue management.
  - Constructed a multi-domain TOD training dataset (100K+ dialogue turns across 30 domains) by combining open-source datasets (CrossWOZ, MultiWOZ 2.2, RiSAWOZ) with proprietary data.
