# AI Problem Glossary

## Hallucinated or factually incorrect code
Large language models predict the next token based on statistical patterns, not true program semantics. When prompted for code without sufficient grounding, they can confidently invent functions, classes, or business rules that do not exist, producing snippets that compile but fail at runtime or violate domain logic.Press example: Stack Overflow temporarily banned ChatGPT‑generated answers after moderators found an unacceptably high error rate (Vice, Dec 5 2022).

## Security vulnerabilities
Gen‑AI may replicate insecure examples from the public internet or remove seemingly “unnecessary” sanitisation during refactoring suggestions, introducing exploits such as SQL injection, cross‑site scripting, or insecure deserialisation.Press example: An NYU Tandon study found GitHub Copilot generated vulnerable code in 40 % of scenarios (NYU Center for Cybersecurity, Oct 15 2021).

## Licensing conflicts
Because training corpora contain many open‑source projects with diverse licenses, the model can emit verbatim or near‑verbatim chunks under GPL, AGPL, or other copyleft terms that conflict with a proprietary codebase’s licensing obligations.Press example: A class‑action lawsuit alleges GitHub Copilot violates open‑source licenses by copying code without attribution (The Verge, Jul 9 2024).

## Biased or non‑inclusive outputs
Training data reflecting historical biases can lead the model to choose variable names, comments, or UI text that stereotype or exclude certain groups (e.g., gendered language or cultural assumptions).Press example: Google paused Gemini image generation after it produced racially diverse depictions of WWII Nazis and other historical inaccuracies (The Verge, Feb 21 2024).

## Outdated dependencies / APIs
If the model’s knowledge cutoff predates recent library releases, it may suggest deprecated functions or pin versions with known CVEs, creating technical debt immediately on merge.Press example: Developers have documented ChatGPT recommending the long‑deprecated YouTube Data API v2, leading to broken integrations ([Stack Overflow thread](https://stackoverflow.com/questions/20142058/is-youtube-data-api-v2-no-longer-supported)).

## Inefficient or performance‑poor code
LLMs optimise for syntactic plausibility, not Big‑O complexity or memory locality; they often choose naïve loops, repeated I/O, or allocate objects in hot paths because such patterns are abundant in their training data.Press example: A Stanford–Berkeley study publicised by Interesting Engineering showed GPT‑4’s accuracy and performance deteriorated between March and June 2023 (Interesting Engineering, Jul 20 2023).

## Code style inconsistencies
The model blends examples from many projects, so formatting, naming conventions, or idioms can jump unpredictably between corporate, PEP‑8, and personal styles within the same file.

## Missing or inadequate test coverage
When asked to "write the code" without explicit test instructions, the model produces production logic only; even when prompted for tests, it might create superficial assertions that don’t exercise edge cases.Press example: Business Insider highlighted a Purdue study finding that 52 % of ChatGPT’s Stack Overflow answers were wrong, spurring OpenAI to launch CriticGPT to catch bugs (Business Insider, Jul 1 2024).

## Private or sensitive data leakage
If developers paste secrets into the prompt (e.g., full stack traces containing tokens), the conversation context can re‑surface those secrets in later completions or be logged by external providers.Press example: Samsung engineers leaked proprietary source code after pasting it into ChatGPT, prompting the company to restrict AI use internally (PCMag, Apr 2023).

## IP or proprietary code leakage
The model can regurgitate unique proprietary algorithms memorised during training or expose confidential domain constants embedded in fine‑tuning datasets, risking loss of trade secrets.Press example: Wired profiled attorney Matthew Butterick’s wave of lawsuits alleging generative‑AI tools copy copyrighted material verbatim (WIRED, Nov 22 2023).

## Architectural misalignment
Without awareness of internal layering rules, the model may import a UI package inside a core domain module or create tight coupling, silently eroding agreed‑upon architecture boundaries.

## Non‑deterministic generated code
Temperature‑controlled sampling introduces randomness; repeated “regenerate” clicks can output different constants or algorithm branches, making builds or golden‑file tests flaky.Press example: The same Stanford study revealed significant behavioural drift in GPT‑4 outputs over time, including formatting changes that broke downstream tooling (Interesting Engineering, Jul 20 2023).

## Accessibility compliance issues
UI code samples on the web often omit ARIA labels, focus management, or sufficient colour contrast, and the model reproduces those shortcomings by default.Press example: The Financial Times reported that error‑prone AI accessibility overlays led blind users to file thousands of lawsuits over non‑compliant websites in 2023 (Financial Times, 2024).

## Duplicate or bloated dependencies
The model may insert a helper library for a single function even when stdlib alternatives exist, or combine multiple overlapping utility libs, ballooning binary size and attack surface.

## Developer knowledge loss (skill atrophy)
Reliance on one‑shot AI answers can discourage engineers from reading docs or debugging deeply, gradually eroding their mental model of the system and reducing the team’s “bus factor.”Press example: A Code & Hack feature noted a 50 % drop in Stack Overflow traffic since ChatGPT’s debut, warning of collective knowledge erosion (Code & Hack, Dec 30 2024).