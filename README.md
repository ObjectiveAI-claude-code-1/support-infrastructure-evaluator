# Support Infrastructure Evaluator

## Overview

The support-infrastructure-evaluator is a scalar function that assesses the quality of a software library's documentation and error handling infrastructure. It returns a single score from 0.0 (hostile to developers) to 1.0 (world-class support infrastructure) reflecting whether developers can successfully adopt, understand, debug, and maintain code built with the library.

## Function Type

**scalar.function** — Returns a single floating-point score from 0.0 to 1.0

## Inputs

### library (required)
Text description of the library's documentation and error handling infrastructure. This could include descriptions of:
- Getting-started guide quality and speed
- API reference completeness and accuracy
- Conceptual guides explaining design decisions
- Edge case documentation
- Non-trivial examples showing production patterns
- Error message clarity and actionability
- Error taxonomy and programmatic handling
- Logging and observability infrastructure

### context (required)
Project and team context affecting how support infrastructure is weighted:
- **team_experience**: Team experience level (junior, mid-level, senior, or mixed)
- **project_type**: Nature of the project (prototype, internal_tool, customer_facing, or platform)
- **timeline**: Project timeline (days, weeks, months, or years)
- **team_size**: Number of developers who will interact with the library (minimum 1)
- **language_ecosystem** (optional): Primary language and ecosystem

## Evaluation Approach

The function uses three vector.completion tasks to synthesize a holistic evaluation:

1. **Documentation Quality Assessment** — Evaluates documentation across 6 dimensions: getting-started guide, API reference, conceptual guides, edge case documentation, examples, and searchability/navigation.

2. **Error Messages & Debugging Support Assessment** — Evaluates error handling across 6 dimensions: clarity, contextual information, actionability, error taxonomy, stack trace locatability, and logging/observability.

3. **Context-Weighted Synthesis** — Integrates the two assessments into a single context-sensitive score that recognizes how different contexts demand different infrastructure strengths.

## Output Interpretation

- **0.0–0.2**: Support infrastructure is essentially absent or actively harms adoption. Critical gaps in both documentation and error handling.
- **0.2–0.4**: Support infrastructure has substantial gaps. Developers will frequently struggle. Source code reading necessary.
- **0.4–0.6**: Adequate support infrastructure. Developers can be productive but encounter periodic friction.
- **0.6–0.8**: Strong support infrastructure. Developers work effectively with minimal external help.
- **0.8–1.0**: Exceptional support infrastructure. Documentation builds intuition. Errors guide resolution.

## Context Sensitivity

The evaluation adapts based on context:

- **Junior teams** need more comprehensive support across all dimensions
- **Senior teams** value API reference completeness and error taxonomy
- **Tight timelines** amplify importance of quick-starts and searchability
- **Long-term platforms** emphasize edge cases and versioning
- **Production systems** require error taxonomy and observability

## Examples

The function includes 11 diverse example inputs covering:
- Comprehensive documentation with strong/weak error handling
- Minimal documentation scenarios
- World-class infrastructure
- Context variations across team experience, project types, and timelines

## Philosophy

This function embodies the conviction that support infrastructure is not secondary but core to a library's quality. A library that cannot be learned cannot be adopted. A library that cannot be debugged cannot be trusted. A library that cannot be understood cannot be maintained. Support infrastructure is part of the library itself.
