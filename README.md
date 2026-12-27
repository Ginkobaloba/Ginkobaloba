# Drew Mattick

AI/ML engineer. I fine-tune and evaluate language models, build agent systems, and ship applied ML products you can click through. My research asks whether a behavior can be bred into a line of language models across generations, and what else changes when it is.

Open to remote AI and ML engineering roles, contract or full time, and to research collaborations.

## Research: trait inheritance in LLM lineages

Belyaev bred tame foxes from wild stock in a few dozen generations, and the tame line changed in ways nobody selected for. I run a small-scale version of that design on language models.

- Founder: Qwen2.5-0.5B-Instruct, small scale by design. Each individual is a LoRA adapter on it.
- The trait: whether a model cooperates or acts for itself on contested choices.
- Two routes of inheritance: a child built from its parents' weights, or one trained only on their text.
- Lines selected in opposite directions, against a random-selection drift control and a directly trained control.
- Pre-registered hypotheses, multiple seeds, permutation tests.
- Side effects measured: sycophancy, refusal, output diversity.
- The safety question: when a model is fine-tuned again, does a bred-in trait hold up better than a trained-in one?

It builds on work on subliminal learning, model organisms, and side effects of fine-tuning. Paper in preparation; code and results go public with it.

## Selected engineering work

- **[chess-lab](https://github.com/Ginkobaloba/chess-lab-public)**: chess policy and value network trained on CC0 Lichess games, rated against a Stockfish-anchored ladder with 95% confidence intervals. Every reported number can be traced to the run that produced it. PyTorch, ONNX.
- **AgileCards** ([case study](https://paradigm.codes/work)): a platform that runs AI coding agents on a task board, checks their work against tests before a task counts as done, caps spend per task and recovers from crashes. 700+ tests.
- **[Lumen Analytics](https://github.com/Ginkobaloba/lumen-analytics)** ([live demo](https://lumenanalytics.paradigm.codes)): revenue analytics that flags anomalies and points to the segment that caused them.
- **[AxlePoint Industrial](https://github.com/Ginkobaloba/demo-axlepoint)** ([live demo](https://axlepoint.paradigm.codes)): anomaly detection feeding an explainable 0 to 100 failure risk score across a 100-asset fleet.
- **[Slatewell](https://github.com/Ginkobaloba/demo-slatewell)**: a full-stack client demo with admin sign-in and live checks.
- **[Cosine Similarity Deep Dive](https://github.com/Ginkobaloba/cosine-similarity-deep-dive)**: a 10-lesson course from vector math to HNSW search.
- **[project-quantum-nexus](https://github.com/Ginkobaloba/project-quantum-nexus)**: early research on near-term quantum methods for power-system problems. Qiskit.

More with live links: [paradigm.codes/work](https://paradigm.codes/work)

## Where this started

Project Nexus (2025) was my first attempt at biologically inspired AI: a distributed cognitive architecture across edge devices, GPU nodes and network storage. It is archived. The question it raised, what carries a model's traits forward, became the lineage research.

Earlier, I shipped production C#/.NET in healthcare (SKYGEN), aviation (STS Aviation Group) and manufacturing (Signicast, where I helped bring an autonomous tote fleet onto the floor). I wrote my first neural network in 2016.

## Stack
Machine learning: Python, PyTorch, Hugging Face Transformers, LoRA/PEFT fine-tuning, ONNX, evals, LLM agents and MCP | Web: TypeScript, Next.js, React | .NET: C#, Blazor | Data: Postgres, SQLite | Ops: Docker, Linux, Cloudflare

## Contact
[paradigm.codes](https://paradigm.codes) | [LinkedIn](https://www.linkedin.com/in/ginkobaloba) | [Hugging Face](https://huggingface.co/ginkobaloba) | drew [at] paradigm.codes
