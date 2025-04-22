# AI Solution Glossary

Each AI‑centric technique lists the AI problems it mitigates.

## Chain‑of‑Thought Prompting (Step‑by‑Step Reasoning / CoT)

- Addresses: Hallucinated code, Non‑deterministic code, Inefficient code
- Link: [Wei et al., “Chain‑of‑Thought Prompting” (2022)](https://arxiv.org/abs/2201.11903)Example (prompt):
```
"You are a senior engineer. Think aloud and reason step‑by‑step before answering: Why is the following SQL vulnerable? ..."
```
- Analogy: A math student writing every intermediate step to avoid mistakes.
- Similar: Tree‑of‑Thought—branching search of reasoning paths.

## Retrieval‑Augmented Generation (RAG / Doc‑Grounded Answering)

- Addresses: Outdated APIs, Hallucinated code, Licensing conflictsLink: LangChain RAG Docs
- Example (Python + LangChain):
```python
from langchain.vectorstores import Chroma
from langchain.embeddings import OpenAIEmbeddings
from langchain.chains import RetrievalQA

db = Chroma(persist_directory="./api_vectors", embedding_function=OpenAIEmbeddings())
qa = RetrievalQA.from_chain_type(llm, retriever=db.as_retriever())
print(qa("How to call Stripe v2024‑04‑10 in Python?"))
```
- Analogy: A lawyer consulting the statute book before advising a client.
- Similar: Toolformer—model decides to call external tools; RAG always does.

## Fine‑Tuning (Domain Adaptation / Continued Pre‑Training)

- Addresses: Security vulnerabilities, Code‑style inconsistencies, Biased outputs
- Link: [OpenAI Fine‑Tuning Guide](https://platform.openai.com/docs/guides/fine-tuning)
- Example (CLI):
```
openai api fine_tunes.create \ 
  -t secure_coding.jsonl \ 
  -m gpt-3.5-turbo
```
- Similar: Instruction‑Tuning—optimising on task‑format instead of domain data.

## Output Filtering (Post‑Generation Filtering / Guardrails)

- Addresses: PII leakage, IP leakage, Biased outputs
- Link: [Guardrails AI](https://github.com/ShreyaR/guardrails)Example (YAML spec):
```
output:
  type: string
  validators:
    - name: no_pii
    - name: regex
      regex: "SPDX"  # enforce SPDX present
```
- Analogy: Spell‑check after drafting a document.
- Similar: Prompt Shielding—pre‑filtering user input.

## Reinforcement Learning from Human Feedback (RLHF / Preference Optimization)

- Addresses: Hallucinated code, Biased outputs, Inefficient code
- Link: [Ouyang et al., “Training language models with human feedback” (2022)](https://arxiv.org/abs/2203.02155)
- Analogy: A chess engine refined by grandmaster move preferences.
- Similar: RLAIF—RL from AI feedback to scale up supervision.

## Few‑Shot Prompting (In‑Context Learning)

- Addresses: Missing test coverage, Code‑style inconsistencies
- Link: [Brown et al., GPT‑3 Paper §4](https://arxiv.org/abs/2005.14165)
- Example (prompt):
```
"### Example 1
Input: a=2, b=2 => 4
### Example 2
Input: a=3, b=5 => 8
### Now complete: a=7, b=8 =>"
```
- Similar: Zero‑Shot CoT—adds "let’s think step by step" without examples.

## Performance‑Constrained Prompting (Resource‑Aware Prompts)

- Addresses: Inefficient code, Performance‑poor code
- Link: Prompt Engineering Guide — Performance
- Example:
```
"Generate a Python function to sort integers. Must run O(n log n) and allocate <1 MB RAM." 
```
- Analogy: Design‑to‑cost in hardware engineering.
- Similar: Token‑Budget Prompts—ask model to stay under N tokens.

## Feedback Loop with Measurement (Online Learning / A/B Metrics Loop)

- Addresses: Non‑deterministic code, Inefficient code, Hallucinated code
- Link: [OpenAI Function Calling + Logging](https://platform.openai.com/docs/guides/function-calling)
- Example (pseudo‑code):
```python
def grade(answer):
    return tests.pass_rate(answer)
model_output = llm(prompt)
logs.store(prompt, model_output, grade(model_output))
```
- Analogy: Continuous‑improvement kaizen boards in manufacturing.Similar: Human‑in‑the‑Loop Review Queues—human gating rather than metric gating.

## PII Filters / Policy‑Trained Model (Sensitive Data Redaction)

- Addresses: Private data leakage, IP leakage
- Link: Microsoft Presidio
- Example:
```python
from presidio_analyzer import AnalyzerEngine
text = "My SSN is 123‑45‑6789"
print(AnalyzerEngine().analyze(text))
```
- Similar: Differential Privacy Noise Injection—limits memorisation instead of redaction.

## Citation Requirement (Source‑Aware Generation)

- Addresses: Licensing conflicts, IP leakage, Hallucination
- Link: [Meta “Self‑RAG” Paper (2023)](https://arxiv.org/abs/2308.03281)
- Analogy: Academic papers’ bibliography.
- Similar: Attribution Watermarks—hidden signals instead of explicit citations.

## System‑Design Prompting (Architecture‑Context Prompts)

- Addresses: Architectural misalignment
- Link: Prompt Engineering: Provide ContextExample:
```
"Context: 3‑tier clean architecture. Domain layer owns business rules..."
```
- Similar: Docstring‑Driven Development—code comments before implementation.

## Deterministic Temperature / Seeding (Controlled Sampling)

- Addresses: Non‑deterministic code, Duplicate dependencies
- Link: [OpenAI API — Temperature Param](https://platform.openai.com/docs/guides/text-generation/temperature)
- Example:
```python
openai.ChatCompletion.create(..., temperature=0, seed=42)
```
- Analogy: Setting a random seed in Monte‑Carlo simulations.
- Similar: Top‑p=0.0 Sampling—another path to determinism.

## Accessibility‑Guideline Prompt (A11y Prompt / WCAG Prompt)

- Addresses: Accessibility compliance issues, Biased outputs
- Link: Axe‑Core Prompt Recipes
-Example:
```
"Write React JSX for a button. Must meet WCAG 2.2 level AA." 
```
- Similar: Style‑Guide Prompts—broader coding standards, not just a11y.

## Model Retrieval Limited to Approved Dependencies (Whitelisted RAG)

- Addresses: Duplicate dependencies, Outdated dependencies
- Link: LangChain “Namespace filtering”Analogy: Library card access—only authorised materials can be borrowed.
- Similar: Package Manifest Lock‑files—constraint at build time, not generation time.

## AI Chatbots that Explain Code (Inline Code Assistants / Explain‑this‑Snippet)

- Addresses: Developer knowledge loss, Hallucinated code
- Link: [Cursor IDE “Explain Code”](https://www.cursor.sh/)
- Example (IDE command): ⌥ E on highlighted function.
- Analogy: Stack Overflow answer in‑editor.
- Similar: Docstring Generators—generate docs, not in