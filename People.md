# People Solution Glossary

Each role ("people solution") lists the AI problems it primarily mitigates.

## Train Reviewers to Spot AI‑Generated Anti‑Patterns (AI Code‑Review Training / LLM Safety Review)

- Addresses: Hallucinated code, Inefficient code, Licensing conflicts, Security vulnerabilities
- Link: Google AI Code‑Review Best Practices
- Example (GitHub diff annotated by a trained reviewer):
```
- response = requests.post(url, verify=False)  #  ❌ AI suggested disabling SSL
+ response = requests.post(url, timeout=5)      # ✅ Keep SSL, add timeout instead
```
- Analogy: Fact‑checkers in journalism spotting fabricated quotes.
- Similar: Code Review Mentors—experienced engineers who coach new reviewers.

## Pair Programming (Driver–Navigator / Peer Programming)

- Addresses: Hallucinated code, Code‑style inconsistencies, Knowledge loss
- Link: Agile Alliance on Pair Programming
- Example: The navigator first writes a failing test, the driver writes code to pass it.

# navigator (test first)
```python
def test_parse_date():
    assert parse_date("2025‑04‑22") == date(2025, 4, 22)

# driver (implementation)

def parse_date(iso: str) -> date:
    return datetime.fromisoformat(iso).date()
```
- Analogy: Pilot and co‑pilot cross‑checking cockpit actions.
- Similar: Mob Programming—whole team at one keyboard.

## Security Champions (App‑Sec Advocates / Secure‑Coding Coaches)

- Addresses: Security vulnerabilities, Private data leakage, IP leakage
- Link: OWASP Security Champions Playbook
- Analogy: Safety officers on a construction site ensuring PPE and regulations.
- Similar: DevSecOps Engineers—dedicated security tooling owners.

## License Educators (Open‑Source Compliance Trainers)

- Addresses: Licensing conflicts, IP leakage
- Link: OpenChain Curriculum
- Example: Brown‑bag session showing SPDX headers:
```
/* SPDX‑License‑Identifier: MIT */
```
- Similar: Corporate Counsel—legal professionals who draft policy.

## Diverse Code‑Review Panels (Inclusive Review Boards)

- Addresses: Biased outputs, Accessibility issues
- Link: Inclusive Open‑Source Community Guidebook
- Analogy: Institutional Review Boards (IRBs) ensuring ethical compliance in research.
- Similar: DEI Task‑Forces—broader culture‑change groups.

## Maintainers for Critical Libraries (Package Owners / Module Stewards)

- Addresses: Outdated dependencies, Duplicate dependencies
- Link: [Mozilla’s Module Ownership Model](https://wiki.mozilla.org/Modules)
- Similar: Release Managers overseeing the full product release stack.

## Micro‑Benchmarking Coaches (Performance Guild Facilitators)

- Addresses: Inefficient code, Non‑deterministic code
- Link: [Python Performance Guild Guide](https://speed.python.org/)
- Example: Teaching timeit for constant‑factor wins:
```
>>> import timeit; timeit.timeit('sum(range(10_000))', number=1000)
0.085
```
- Analogy: Athletic trainers timing sprints to shave milliseconds.
- Similar: Profiling Experts—deep‑dive specialists instead of general coaches.

## Test Review Facilitators (Quality Advocates / Test Shepherds)

- Addresses: Missing test coverage, Hallucinated code
- Link: Testing Culture at Spotify
- Similar: QA Engineers—who may execute tests but not necessarily coach others.

## Security Awareness Trainers (Phishing‑Drill Coordinators)

- Addresses: Private data leakage, Security vulnerabilities
- Link: US‑CERT Security Awareness Resources
- Analogy: Fire‑safety marshals running monthly evacuation drills.
- Similar: Red‑Team Operators—who actively attempt abuse rather than train.

## NDA & IP Compliance Coaches (Confidentiality Stewards)

- Addresses: IP leakage, Private data leakage
- Link: WIPO Confidential Information Guide
- Similar: Export‑Control Officers ensuring technology isn’t shipped to restricted regions.

## Architecture Guild Oversight (Architecture Council / Design Authority)

- Addresses: Architectural misalignment, Hallucinated code
- Link: ThoughtWorks Tech Radar: Architecture Advisory Boards
- Analogy: City planning boards approving zoning changes.

## Seed‑Baseline Mentors (Determinism Coaches)

- Addresses: Non‑deterministic code
- Link: DeepLearning.AI “Reproducibility best‑practices”Example:
```python
import random, torch, numpy as np
seed = 42
random.seed(seed); np.random.seed(seed); torch.manual_seed(seed)
```
-Similar: Release Engineers who ensure build reproducibility.

## WCAG Trainers (Accessibility Coaches / A11y Champions)

- Addresses: Accessibility compliance issues, Biased outputs
- Link: WebAIM TrainingAnalogy: Sign‑language interpreters making live events accessible.
- Similar: UX Researchers focusing on usability (broader than accessibility).

## Package Owner Role (Dependency Shepherd / Library Lead)

- Addresses: Duplicate dependencies, Outdated dependencies
- Link: [npm “Maintainer’s Guide”](https://docs.npmjs.com/creating-a-package-json-file)
- Similar: Product Owner—owns backlog, not technical dependencies.

## Mentoring & Brown‑Bag Sessions (Lunch‑and‑Learn / Tech Talks)

- Addresses: Developer knowledge loss, Hallucinated code
- Link: [Microsoft “One Week Hack” knowledge sharing](https://blogs.microsoft.com/blog/2023/07/07/).
- Analogy: Grand rounds in hospitals where doctors present cases.
- Similar: Communities of Practice—ongoing guilds rather than ad‑hoc talks.