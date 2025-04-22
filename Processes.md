# Process Solution Glossary

Each entry names a process and lists the AI problems it primarily addresses.

## Mandatory Code Reviews (Pull‑Request Reviews)

- Addresses: Hallucinated code, Inefficient code, Licensing conflicts, IP leakage
- Link: [GitHub PR Reviews](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests)
- Analogy: Two‑person rule in nuclear launch protocols—no single individual can press the button.
- Similar: Pair‑programming (real‑time); Formal Inspection (IEEE 1028).

## Security Gate in CI/CD (Quality Gate / Pipeline Gating)

- Addresses: Security vulnerabilities, Private data leakage, Outdated dependencies
- Link: OWASP “Shift‑Left” Gates
- Example (GitHub Actions):
```
# .github/workflows/ci.yml
jobs:
  security:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Scan with Semgrep
        uses: returntocorp/semgrep-action@v1
      - name: Fail if high severity findings
        run: semgrep ci --severity HIGH --error
```
- Similar: Release “go/no‑go” meetings in aerospace launches.

## OSS Policy Checklist (Open‑Source Review Checklist)

- Addresses: Licensing conflicts, IP leakage
- Link: Google OSS‑Checklist
- Example (PR template excerpt):
```
### Licensing
- [ ] Package license verified  
- [ ] SPDX header added if code copied  
- [ ] Copyleft obligations understood
```
- Similar: FDA “Ingredients List” for medications—every component must be declared.

## Regular Fairness Audits (Bias Audits / Algorithmic Impact Assessments)

- Addresses: Biased outputs
- Link: [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
- Analogy: Financial audits that ensure books are unbiased and accurate.
- Similar: Red‑team exercises for security.

## Weekly Dependency Review Meeting (Patch Triage)

- Addresses: Outdated dependencies, Duplicate dependencies, Security vulnerabilities
- Link: [Dependabot Best Practices](https://docs.github.com/en/code-security/dependabot/working-with-dependabot)
- Similar: “Morbidity & Mortality” conferences in medicine—recurring review of what went wrong and fixes.

## Performance Regression Budget (SLO for Performance)

- Addresses: Inefficient code, Non‑deterministic code
- Link: Google SRE SLOs
- Example (JUnit with assertions):
```
assertTrue(latencyMs < 200, "Latency budget exceeded");
```
- Similar: Fuel‑consumption targets in automotive design.

## Enforce Style Check in CI (Style Gate)

- Addresses: Code‑style inconsistencies, Hallucinated code
- Link: [Black Code Style — CI Integration](https://black.readthedocs.io/en/stable/integrations/github_actions.html)
- Similar: Proofreading marks in publishing.

## Test‑Coverage Gates (Coverage Thresholds)

- Addresses: Missing test coverage, Hallucinated codeLink: Codecov
- Example (Python):
```
coverage run -m pytest && coverage html
coverage report --fail-under=85
```
- Similar: Safety‑factor margins in civil engineering.

## Retrospectives (Post‑Mortems / After‑Action Reviews)

- Addresses: Non‑deterministic code, Knowledge loss, Security incidentsLink: Atlassian Playbook — Retrospectives
- Analogy: Aviation incident investigations by the NTSB.Similar: “Lessons‑learned” workshops in the military.

## Pre‑Commit Hooks (Client‑Side Git Hooks)

- Addresses: Private data leakage, Code‑style inconsistencies, Licensing conflictsLink: [pre‑commit Framework](https://pre-commit.com/)
- Example (.pre‑commit‑config.yaml):
```
-   repo: https://github.com/awslabs/git-secrets
    rev: v1.3.0
    hooks:
      - id: git-secrets
```
- Similar: Lab safety goggles—protection before the experiment leaves the bench.

## Internal Code Review for External Contributions (Trusted Committer Model)

- Addresses: IP leakage, Security vulnerabilities
- Link: The Linux Kernel “Signed‑off‑by” Process
- Similar: Editorial peer‑review in academic publishing.

## Architecture Decision Record (ADR) Reviews (RFC Process)

- Addresses: Architectural misalignment, Hallucinated code
- Link: Michael Nygard’s ADR format
- Analogy: Building permits reviewed by city planners.
- Similar: Request for Comments (IETF), Technical Design Reviews.

## Freeze AI Generation for Release Branches (Model Freeze / Code Freeze)

- Addresses: Non‑deterministic code, Hallucinated code
- Link: GitFlow “Release branches”
- Similar: “Lock‑picture” phase in film editing—no new footage added.

## Accessibility Review Checklist (A11y Checklist)

- Addresses: Accessibility compliance issues
- Link: [WCAG Quick‑Reference](https://www.w3.org/WAI/WCAG21/quickref/)
- Similar: Accessibility inspections for public buildings (ADA compliance).

## Regular Dependency Hygiene Sprints (Dependency Gardening Days)

- Addresses: Duplicate dependencies, Outdated dependencies
- Link: ThoughtWorks “Dependency Gardening”
- Analogy: Spring cleaning in households.
- Similar: Database vacuum/maintenance windows.

## Rotation of Responsibilities (On‑Call / Module Ownership Rotation)

- Addresses: Developer knowledge loss, Security vulnerabilities (fresh eyes)
- Link: Google SRE On‑CallAnalogy: Job rotation in manufacturing lines to prevent repetitive‑stress injuries.
- Similar: Pair‑programming swaps, “Pager‑duty roulette.”