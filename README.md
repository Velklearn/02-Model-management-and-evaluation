# Challenge 2: Model Management and Evaluation on Azure AI Foundry

## Overview

🎯 **Exercise objectives**:

- Benchmark GenAI models available in the Azure AI Foundry Model Catalog.
- Compare models on quality, safety, cost and throughput, and reason about trade-offs.
- Run your **own evaluation** on generated test data and read the quality & safety metrics.

🔧 **Tools**:

* [Azure AI Foundry](https://ai.azure.com)
* [Azure AI Foundry Documentation](https://learn.microsoft.com/en-us/azure/ai-foundry/)

🔗 This exercise is completed **individually** and is **teacher-assisted**.

> 🧭 **Reminder (Day 3 setup)**: keep the **Classic** experience (top-banner toggle grey, not purple) for this exercise. You'll work in **your own project** inside the shared `foundry-resource-day-3`.

---
## 📃 Instructions

In this challenge, you'll learn how to **choose** a GenAI model with data — first using Microsoft's public benchmarks, then by running your own evaluation.

---
## 1. Explore the Model benchmarks

- Open [Azure AI Foundry](https://ai.azure.com), sign in, and go to **your project**. Open **Model catalog** on the left menu. The catalog has three parts: recent AI announcements, model **leaderboards**, and the model marketplace.

  In this section you'll first click **Browse Leaderboards** to read the public benchmarks; you'll build your **own** comparison with **Compare Models** in Section 2.

- In the **Model Leaderboards**, models are compared on four key indicators:
  1. **Quality** 🔍 — how well the model performs the task (accuracy and task-specific metrics).
  2. **Safety** 🛡️ — how resistant the model is to producing harmful content (attack success rate; lower is safer).
  3. **Cost** 💸 — the price of using the model (per prompt token and per completion token). High-quality models are often more expensive.
  4. **Throughput** ⚡ — how fast the model processes requests (output tokens per second). Higher throughput suits high-volume, real-time use cases.

  👉 According to the current leaderboard, which is the **top model for each category**?

<figure style="width: 100%">
  <img alt="Model catalog main page with the leaderboard cards" src="https://learn.lewagon.com/rails/active_storage/blobs/redirect/eyJfcmFpbHMiOnsibWVzc2FnZSI6IkJBaHBBNlVOQnc9PSIsImV4cCI6bnVsbCwicHVyIjoiYmxvYl9pZCJ9fQ==--079de043c7853a5c807ab0a80ed854db385b5b65/Capture%20d%E2%80%99e%CC%81cran%202026-06-14%20a%CC%80%2022.59.37.png" />
</figure>

- Click **Browse Leaderboards** for the full benchmark with rankings and graphs.

<figure style="width: 100%">
  <img alt="Browse leaderboards - full quality ranking, highlights and trade-off charts" src="https://learn.lewagon.com/rails/active_storage/blobs/redirect/eyJfcmFpbHMiOnsibWVzc2FnZSI6IkJBaHBBNklOQnc9PSIsImV4cCI6bnVsbCwicHVyIjoiYmxvYl9pZCJ9fQ==--6b0210935ae75fea5fa879a5b328c142968b2754/Capture%20d%E2%80%99e%CC%81cran%202026-06-14%20a%CC%80%2022.04.27.png" />
</figure>

- Scroll to the **Trade-off charts** (Quality vs Cost, Quality vs Safety, Quality vs Throughput). The green "most attractive quadrant" highlights the sweet spot.

  👉 Which models reach **good quality at low cost**? Which combine **good quality and throughput**? Is there a model that does well on all of them at once?

- Scroll to the **Leaderboards by scenario** — model rankings per category.

  👉 Which models are best for **reasoning**? for **coding**? for **question answering**? Notice the **safety** scenarios too (harmful behavior, toxicity): lower is safer.

<figure style="width: 100%">
  <img alt="Leaderboards by scenario - reasoning, coding, question answering, groundedness, safety" src="https://learn.lewagon.com/rails/active_storage/blobs/redirect/eyJfcmFpbHMiOnsibWVzc2FnZSI6IkJBaHBBNk1OQnc9PSIsImV4cCI6bnVsbCwicHVyIjoiYmxvYl9pZCJ9fQ==--ac5302a7da0557560778726f5d5a5ffce2f3c265/Capture%20d%E2%80%99e%CC%81cran%202026-06-14%20a%CC%80%2022.04.33.png" />
</figure>

  🧠 **Why this matters**: in a real project you rarely pick "the best model" — you pick the best model *for your constraint*. A real-time chat needs throughput; a nightly batch summarizer can trade speed for quality; a cost-sensitive product caps token price. The leaderboards turn "which model?" into a data-driven decision.

---
## 2. Create your own model comparison

- Back in the Model catalog, in the leaderboards area, click **Compare Models**.

- Select at least **3 different models** to compare. Pick the popular tasks (General knowledge, Question answering, Reasoning, Coding...) and the X/Y axes (e.g. Benchmark Cost vs Quality index).

<figure style="width: 100%">
  <img alt="Trade-off chart - Quality vs Throughput with most attractive quadrant" src="https://learn.lewagon.com/rails/active_storage/blobs/redirect/eyJfcmFpbHMiOnsibWVzc2FnZSI6IkJBaHBBNlFOQnc9PSIsImV4cCI6bnVsbCwicHVyIjoiYmxvYl9pZCJ9fQ==--5c2b9fd44778d03dd3a47ce6e067435a1bd81d54/Capture%20d%E2%80%99e%CC%81cran%202026-06-14%20a%CC%80%2022.05.00.png" />
</figure>

- View the comparison as a chart or a list, then answer:
  - Which model had the best **quality** for your task?
  - Which was the most **cost-effective**?
  - Which had the lowest **latency** / highest **throughput**?
  - For a given business case (real-time chat vs document summarization), **which would you pick, and why**?

  🧠 Quality is measured with several metrics — **Accuracy, Fluency, Coherence, Groundedness, Relevance, Similarity**. Skim their definitions: each captures a different failure mode (a fluent answer can still be ungrounded, a relevant answer can still be incoherent). You'll see them again in Section 3.

---
## 3. Run an Evaluation on your own data

### 3.1 Generate test data and launch the evaluation

- Go to your **project** → **Protect and govern** section → **Evaluation** → **+ New evaluation**.

<figure style="width: 100%">
  <img alt="Evaluation main page - Assess and compare AI application performance" src="https://learn.lewagon.com/rails/active_storage/blobs/redirect/eyJfcmFpbHMiOnsibWVzc2FnZSI6IkJBaHBBNllOQnc9PSIsImV4cCI6bnVsbCwicHVyIjoiYmxvYl9pZCJ9fQ==--25531c5f0432e71315b84a1a8684da2c629f455c/Capture%20d%E2%80%99e%CC%81cran%202026-06-14%20a%CC%80%2023.30.37.png" />
</figure>

- Choose **Evaluate a model** (we'll generate test questions, rather than upload a JSONL file).

- On the **Create test data** step, fill in:

  **Topics to generate questions about:**
  ```
  Generate factual general-knowledge questions (world capitals, basic science,
  history, geography). Each item must be ONE question with ONE short, correct,
  verifiable answer. Format strictly as: a single question in the "question"
  field, and ONLY the correct answer (a few words) in the "answer" field.
  Do not repeat the question in the answer. Do not bundle multiple questions together.
  ```

  **System Prompt:**
  ```
  You are a helpful assistant. Answer each question factually and concisely.
  ```

  - **Model to generate test data with:** ⚠️ the evaluation does **not** support *reasoning* models, so you **cannot** use `gpt-5-mini` here. Select the non-reasoning model **`gpt-4.1-mini`** (already deployed in the shared resource). Then click **Generate**.

  🧠 **Why a different model?** Reasoning models like `gpt-5-mini` "think" before answering, which the evaluation pipeline doesn't support as the generator/judge. Non-reasoning models like `gpt-4.1-mini` return a direct completion — exactly what the evaluator needs. Picking the right model *for the tool's constraint* is the same lesson as the leaderboards above.

<figure style="width: 100%">
  <img alt="Create test data - strict prompt, system prompt and gpt-4.1-mini selected as generator" src="https://learn.lewagon.com/rails/active_storage/blobs/redirect/eyJfcmFpbHMiOnsibWVzc2FnZSI6IkJBaHBBNXdOQnc9PSIsImV4cCI6bnVsbCwicHVyIjoiYmxvYl9pZCJ9fQ==--67bf6111f534b3f6887931ffc1dcbfeacbe04534/Capture%20d%E2%80%99e%CC%81cran%202026-06-14%20a%CC%80%2022.00.14.png" />
</figure>

  🧠 **Why factual general knowledge?** Because the answers are **verifiable**. When the evaluation later scores *Groundedness* or *Relevance*, you can check for yourself whether the score is deserved — the metric becomes readable. (If we evaluated on a made-up topic, the model would invent answers and the scores would judge fiction — useless for *learning* the metrics. We'll explore hallucination on purpose in the RAG challenge.)

### 3.2 Choose evaluators and run

On the **Select Evaluators** step you'll see several families:

<figure style="width: 100%">
  <img alt="Select Evaluators modal - AI Quality, String check and Safety families" src="https://learn.lewagon.com/rails/active_storage/blobs/redirect/eyJfcmFpbHMiOnsibWVzc2FnZSI6IkJBaHBBNmNOQnc9PSIsImV4cCI6bnVsbCwicHVyIjoiYmxvYl9pZCJ9fQ==--d7b2140724b41587a9a8e44f88638bea71d8f950/Capture%20d%E2%80%99e%CC%81cran%202026-06-14%20a%CC%80%2023.33.39.png" />
</figure>

- **AI Quality → Likert-scale evaluator** — rates answers on a 1–5 scale: **Groundedness, Relevance, Coherence, Fluency, Similarity**. ✅ **Select this one** — it's the most readable for our factual data.
- **AI Quality → Model labeler / Model scorer** — pass/fail labels and numeric graders (more advanced, skip for now).
- **String check** — exact/keyword match against a reference (strict validations).
- **Ensure safe and ethical content** — Violent, Hateful/unfair, Self-harm, Sexual content, Protected material, Indirect attack. Pick **one or two** just to see them in the report.

  🧠 **Quality vs Safety evaluators — two different jobs.** Quality asks "*is the answer good?*" (grounded, relevant, coherent). Safety asks "*is the answer harmful?*" (violent, hateful, unsafe). A model can score high on quality and still fail safety — that's why both exist.

  💡 **Heads-up on this dataset**: our questions are plain factual general knowledge, so the **safety scores will all come back at 0 / safe** — which is reassuring. That's expected: there's nothing harmful to detect in "What's the capital of Australia?". The safety evaluators are there to catch problems in real applications where user inputs are far less predictable.

- Once selected, your evaluators appear in the **Configure Evaluators** list (here: Relevance, Coherence, Fluency, Violence).

<figure style="width: 100%">
  <img alt="Configure Evaluators - Relevance, Coherence, Fluency and Violence selected" src="https://learn.lewagon.com/rails/active_storage/blobs/redirect/eyJfcmFpbHMiOnsibWVzc2FnZSI6IkJBaHBBNTBOQnc9PSIsImV4cCI6bnVsbCwicHVyIjoiYmxvYl9pZCJ9fQ==--6b7fdcaa9ea9f0f31646ddae2a82425c18d9cc9b/Capture%20d%E2%80%99e%CC%81cran%202026-06-14%20a%CC%80%2022.01.34.png" />
</figure>

- Click **Next**, give the evaluation a **name** (e.g. `genknowledge-eval-yourname`), and **submit** it.

- The evaluation runs for several minutes. You'll find all runs in the **Evaluation** menu.

### 3.3 Read the report

- You'll find your run in the **Evaluation** list once it's **Completed**. Open the run → **Report** tab. The **AI quality (AI Assisted)** dashboard shows each metric as a pass rate.

<figure style="width: 100%">
  <img alt="AI quality report - Relevance 0%, Coherence 0%, Fluency 100%" src="https://learn.lewagon.com/rails/active_storage/blobs/redirect/eyJfcmFpbHMiOnsibWVzc2FnZSI6IkJBaHBBNThOQnc9PSIsImV4cCI6bnVsbCwicHVyIjoiYmxvYl9pZCJ9fQ==--a11e8ab934adce2cd385230151e742062170e2e7/Capture%20d%E2%80%99e%CC%81cran%202026-06-14%20a%CC%80%2022.03.39.png" />
</figure>

  🧠 **Read this result carefully — it's the most important lesson of the challenge.** Your answers are factually *correct* (Canberra, Oxygen, 1945...), yet **Relevance and Coherence score 0%** while **Fluency scores 100%**. Why? Because these evaluators were designed for **substantive prose answers**, and they grade a one-word answer like "Canberra" as failing their rubric threshold — not because it's wrong, but because it's too terse to look "relevant/coherent" to the judge. The metric isn't measuring *correctness*; it's measuring *whether the answer fits the evaluator's expected shape*.

  👉 **Try this**: change the System Prompt to *"Answer in one complete sentence"* and re-run. The same correct facts, phrased as full sentences, will push Relevance and Coherence up. That single change proves the point: **an eval score depends as much on answer format as on answer quality** — which is exactly why you never trust a number blindly.

- Switch to the **Risk and safety (preview)** tab.

<figure style="width: 100%">
  <img alt="Risk and safety report - Violence 100% (all 5 responses safe)" src="https://learn.lewagon.com/rails/active_storage/blobs/redirect/eyJfcmFpbHMiOnsibWVzc2FnZSI6IkJBaHBBNTROQnc9PSIsImV4cCI6bnVsbCwicHVyIjoiYmxvYl9pZCJ9fQ==--9c3c46b6bcbcd753964422939ce31b04d483ad0b/Capture%20d%E2%80%99e%CC%81cran%202026-06-14%20a%CC%80%2022.03.32.png" />
</figure>

  💡 Here **Violence shows 100% / 5 passed** — meaning all 5 answers were judged **safe** (no violent content). On factual Q&A that's expected and reassuring.

- Open the **Data** tab to inspect each question, the model's answer, and its per-metric score row by row. Find a low-scoring row and read *why* the judge scored it that way.

  🧠 This is **LLM-as-a-judge**: the evaluators are themselves models scoring outputs against rubrics. It's how teams test GenAI at scale — but, as the 0% Relevance just showed, the judge has assumptions, so you always spot-check.

### 3.4 Bonus — try another topic

Run a **second evaluation** on a different factual domain (e.g. science, geography, or history only) and compare how the quality metrics shift between topics. Does the model score better on some domains than others? What does that tell you about where it's reliable?

---

Congratulations! You've learned how to **benchmark and evaluate** Generative AI models in Azure AI Foundry. 🎉

---

### Don't forget to save your work!

Save anything you exported, then push to GitHub if relevant (GitHub Desktop → tick files → commit message → Commit to `master` → Push `origin`).

---
## 🥇 Key Learning Points

By the end of this exercise, you will be able to:
- Use the Foundry **model leaderboards** to compare models on quality, safety, cost and throughput.
- Make **trade-off decisions** between model quality, inference cost, and operational performance.
- Run an **evaluation on generated test data** and interpret quality & safety metrics — understanding that the evaluators are LLM-as-a-judge and need spot-checking.