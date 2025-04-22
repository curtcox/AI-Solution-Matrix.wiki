# Tool Solution Glossary

Below is a catalogue of tools grouped by capability.

## Static analysis & linters 
Tackle: Hallucinated code, Code‑style inconsistencies, Inefficient code
- [MyPy](https://mypy.readthedocs.io/), [PyLint](https://pylint.org/)
- [ESLint](https://eslint.org/)↳ Illustration (Python type safety):

```python
# example.py
from typing import List
def first(items: List[int]) -> int:
    return items[0]
first("not-a-list")

$ mypy example.py
example.py:5: error: Argument 1 to "first" has incompatible type "str"; expected "List[int]"
Found 1 error in 1 file (checked 1 source file)
```

Catching the type mismatch early thwarts hallucinated code that would otherwise fail at runtime.

## AI‑assisted code‑review bots 
Tackle: Hallucinated code, Performance issues, Knowledge loss
- [GitHub Copilot PR Suggestions](https://github.com/features/copilot)
- [CodeScene AI Reviewer](https://codescene.io/)
- [Amazon CodeGuru Reviewer](https://aws.amazon.com/codeguru/)

These bots annotate pull requests with potential bugs or complexity hotspots, giving human reviewers focused prompts.

## SAST (Static Application Security Testing)
Tackle: Security vulnerabilities, Private data leakage
- [Semgrep](https://semgrep.dev/)
- SonarQube
- [GitHub CodeQL](https://codeql.github.com/)

SAST rules catch unsanitised inputs or hard‑coded secrets AI slipped into generated code.

## Secret‑scanning tools
Tackle: Private/sensitive data leakage•
- [GitGuardian CLI](https://github.com/GitGuardian/ggshield)
- [TruffleHog](https://github.com/trufflesecurity/trufflehog),
- [Gitleaks](https://gitleaks.io/)
```
$ ggshield secret scan path .
─────────────────────────────────────────────────────────
Hardcoded AWS Access Key found in app.py:12
```

Alerts fire before secrets reach the remote repo or AI prompt logs.

## Dependency & vulnerability scanners
Tackle: Outdated dependencies / APIs, Security vulnerabilities
- Snyk Open Source,
- OWASP Dependency‑Check
- [Dependabot alerts](https://docs.github.com/en/code-security/dependabot/dependabot-alerts)

These cross‑reference SBOMs with CVE feeds to flag vulnerable or end‑of‑life packages recommended by AI.

## License compliance scanners
Tackle: Licensing conflicts, IP leakage
- [FOSSA](https://fossa.com/)
- [ScanCode](https://github.com/nexB/scancode-toolkit)
- [ClearlyDefined](https://clearlydefined.io/)

They parse headers & SPDX IDs, ensuring AI‑imported snippets conform to project policy.

## Bias & fairness auditing 
Tackle: Biased outputs
- [Fairlearn](https://fairlearn.org/)
- IBM AI Fairness 360
- [Responsible AI Dashboard](https://github.com/microsoft/responsible-ai-widgets)

Provide disparity metrics and visual dashboards to detect model bias in code comments or user‑facing messages.

## Performance profilers
Tackle: Inefficient code
- [Py‑Spy](https://github.com/benfred/py-spy)
- Go pprof
- Chrome DevTools 

Performance panelHighlight hot paths inserted by AI, guiding refactors.

## Coverage measurement & gates
Tackle: Missing test coverage, Non‑deterministic code
- JaCoCo
-  Istanbul / nyc 
- [Coverage.py](https://coverage.readthedocs.io/)

Fail builds if AI‑generated code isn’t backed by sufficient tests.

## Similarity & plagiarism detectors
Tackle: IP or proprietary code leakage
- [MOSS](https://theory.stanford.edu/~aiken/moss/)
- [JPlag](https://github.com/jplag/JPlag)
- Snyk Clone Finder

Compare submissions against public & private corpora to flag copied snippets.

## Architecture compliance checkers
Tackle: Architectural misalignment
- [ArchUnit](https://www.archunit.org/) (Java)
- [Layer Lint](https://github.com/adriangl/layer-lint) (Python)
- [Cake.DependencyValidation](https://github.com/cake-build/cake-dependencyvalidation) (C#)

Enforce layering rules so AI can’t sneak UI imports into domain layers.

## Snapshot & visual regression tests
Tackle: Non‑deterministic generated code, Accessibility issues
- Jest Snapshots
- [pytest-approvaltests](https://github.com/approvals/ApprovalTests.Python)
- [Storybook Chromatic](https://www.chromatic.com/)

Detect unintended output drift across AI regenerations.

## Accessibility linters & checkers
Tackle: Accessibility compliance issues
- [axe‑core](https://github.com/dequelabs/axe-core)
- [Pa11y](https://pa11y.org/)
- [eslint-plugin-jsx-a11y](https://github.com/jsx-eslint/eslint-plugin-jsx-a11y)

Flag missing ARIA roles or insufficient contrast introduced by AI‑generated markup.

## Dependency dedup & hygiene tools
Tackle: Duplicate/bloated dependencies
- [npm dedupe](https://docs.npmjs.com/cli/v10/commands/npm-dedupe)
- [yarn-deduplicate](https://github.com/atlassian/yarn-deduplicate)
- pnpm import + pnpm --filter ... dedupe

Slim bundles inflated by AI‑suggested helper libs.

## Knowledge‑base & contextual doc generators
Tackle: Developer knowledge loss
- Backstage TechDocs
- [GitBook AI Docs](https://www.gitbook.com/)
- Confluence Scroll Documents

Pair with AI‑generated contextual documentation to keep understanding current.