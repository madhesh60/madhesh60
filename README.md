# Madhesh

I study information technology and work mainly on computer vision, language models, and retrieval. I often learn by building a small version of something I’ve read about. Implementing a tokenizer in Python, for example, helped me understand how a model’s vocabulary takes shape before training even begins.

## Current work

I’m building an annotation pipeline that asks a small language model to label new data using examples supplied in its prompt. The model, Qwen3-4B, stays fixed throughout the experiments. That lets me study how much difference the examples themselves make. I’m comparing ways to select and order them, then testing whether the same approach holds up across different tasks in the CAIRN benchmark. [ICL experiments](https://github.com/madhesh60/ICL)

## Selected projects

- **DEPTH** helps reviewers find lost fishing gear and other debris in marine surveys. The pipeline uses optical images and side-scan sonar to flag objects for inspection. A reviewer checks the evidence before a recovery plan goes ahead. [Project](https://github.com/madhesh60/depth)
- **Molecule** gives AI agents memory across sessions. I combined keyword and semantic search so an agent can retrieve a relevant section of a long document. The server also checks saved facts for duplicates and conflicts. [Project](https://github.com/madhesh60/molecule)
- **CREO** generates retail advertisements under brand and layout constraints. I worked on the OpenCV checks that identify people and alcohol in an image so the system can apply the appropriate rules. [Project](https://github.com/madhesh60/CREO-for-retail)
- **LOGOS** turns a research brief into a report. Six agents on Azure AI Foundry divide the work of planning, gathering sources, analysing findings, and writing. Each stage passes its findings to the next. [Project](https://github.com/madhesh60/logos_reasoning_agent)

## Open source

For **PyTorch ExecuTorch**, I added the Java API reference to the Android documentation, reorganised the SDK navigation, and fixed link-checking and formatting failures in CI. For **sktime**, I built a GitHub Actions workflow that explains how to fix a failed lint check locally, right on the pull request. [ExecuTorch contribution](https://github.com/pytorch/executorch/pull/19508) · [sktime contribution](https://github.com/sktime/sktime/pull/9546)

## Technical writing

I write about the details I want to understand better. Two examples are [implementing byte-pair encoding from scratch](https://medium.com/@madheshsasikala81/llm-loves-tokenizers-implementing-bpe-from-zero-5fb5f0bbe9fa) and [building retrieval-augmented generation pipelines](https://medium.com/@madheshsasikala81/rag-building-reliable-ai-pipelines-0d9881357767).

[Portfolio](https://madhesh60.github.io/portfolio/)
