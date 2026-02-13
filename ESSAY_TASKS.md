# Support Infrastructure Evaluator: Tasks

This document describes the 3 key tasks that the **support-infrastructure-evaluator** function must perform to evaluate the quality of a library's support infrastructure. Each task addresses a critical dimension of the developer experience.

---

## Task 1: Evaluate Documentation Quality and Completeness

**Purpose**: Assess the quality, comprehensiveness, and usability of the library's documentation across all critical dimensions that enable developers to learn, understand, and effectively use the library.

**What This Task Evaluates**:

This task examines the library's documentation infrastructure to determine whether it provides developers with the knowledge they need to succeed. It evaluates six key sub-dimensions:

1. **Getting-Started Guide Quality**: Does the library provide a quick-start guide that works in under 5 minutes? Are prerequisites minimal and clearly stated? Does it produce visible results quickly and teach a minimum viable mental model? This is the library's first impression—the moment where developers decide if it's worth their time.

2. **API Reference Completeness and Accuracy**: Is every public function, class, and method documented? Does the documentation match actual behavior? Are types, parameters, return values, and exceptions thoroughly described? Can developers find what they need through search and navigation? The API reference is the library's contract—it must be complete, accurate, and discoverable.

3. **Conceptual Guide Depth**: Does the library explain the *why* behind its design decisions? Do guides build mental models that help developers reason about behavior in novel situations? Are common confusions addressed? Are the guides progressive, building from simple to complex appropriately?

4. **Edge Case Documentation**: Are the library's boundaries, limitations, and unusual behaviors documented? Are known issues and workarounds provided? Are interaction effects between features explained? Edge cases are where developers drown—documentation must illuminate these dark corners.

5. **Example Sophistication**: Do examples go beyond hello-world to show production patterns? Do they demonstrate error handling, configuration, testing, and real-world decision-making? Are examples maintained and tested against current library versions? Non-trivial examples transfer expertise, not just syntax.

6. **Searchability and Navigation**: Is documentation organized by tasks and concepts rather than internal structure? Are related concepts cross-referenced? Is documentation versioned to match the library? Does search return relevant results?

**Context Sensitivity**:

The importance of each sub-dimension varies by context:
- **Junior teams** need excellent getting-started guides, conceptual guides, and non-trivial examples more than senior teams
- **Tight timelines** require instant searchability and working quick-starts
- **Long-term platforms** demand comprehensive edge case documentation and versioning
- **Senior teams** prioritize complete API references over hand-holding tutorials

**Scoring Guidance**:

- **0.0–0.2**: Documentation is absent, severely incomplete, or actively misleading. Multiple critical gaps exist.
- **0.2–0.4**: Documentation exists but has significant holes. Happy paths are covered but edge cases, conceptual understanding, or API completeness suffer.
- **0.4–0.6**: Adequate documentation. Most use cases are covered, but developers will need to read source code or seek external help periodically.
- **0.6–0.8**: Strong documentation. Comprehensive, well-organized, and genuinely helpful. Developers rarely look beyond official resources.
- **0.8–1.0**: Exceptional documentation. Pedagogically excellent, complete, accurate, and thoughtfully organized. A model for others to emulate.

---

## Task 2: Evaluate Error Messages and Debugging Support

**Purpose**: Assess the quality of error messages and debugging facilities that help developers diagnose and resolve problems when things go wrong.

**What This Task Evaluates**:

This task examines how well the library communicates with developers during crisis moments—when something has failed and the developer needs to understand what happened and how to fix it. It evaluates six key sub-dimensions:

1. **Error Message Clarity**: Do messages unambiguously describe what went wrong? Do they avoid jargon and internal terminology? Are they honest about uncertainty when causes are ambiguous? Clear error messages immediately identify the issue; unclear ones create new problems to solve.

2. **Contextual Information**: Do error messages include relevant state information—inputs provided, expected vs. actual values, configuration in effect? Do they provide enough context to reproduce the problem without excessive investigation? Context transforms "something is wrong" into "this specific thing is wrong in this specific way."

3. **Actionability**: Do messages suggest what to do next? Do they recommend common fixes or link to relevant documentation? Do they distinguish between user errors (fixable) and system errors (requiring different handling)? Actionable errors are signposts; inactionable errors are dead ends.

4. **Error Taxonomy**: Are errors typed or coded for programmatic handling? Is the taxonomy meaningful (organized by developer actions, not internal modules)? Is it stable across versions and properly documented? Production systems need to handle different error types differently—generic exceptions are insufficient.

5. **Stack Trace Locatability**: Do stack traces point to user code, not just library internals? Are internal frames filtered or de-emphasized? For async operations, is the originating call site identified? When processing batches, is the problematic item identified? Stack traces should illuminate, not obscure.

6. **Logging and Observability**: Does the library offer structured logging? Are there debug modes that increase verbosity? Are diagnostic tools provided (health checks, connection status, metrics)? Does it integrate with standard observability stacks (OpenTelemetry, Prometheus)? Is logging controllable? Production systems need visibility into library behavior.

**Context Sensitivity**:

Different contexts demand different error handling qualities:
- **Junior teams** desperately need clear, actionable error messages—they can't decode cryptic output
- **Production systems** require error taxonomies, structured logging, and observability integration
- **Tight timelines** demand immediately actionable errors—every minute debugging is lost progress
- **Senior teams** particularly value error taxonomy and observability for building robust production systems

**Scoring Guidance**:

- **0.0–0.2**: Error messages are absent, cryptic, or misleading. No debugging support. Developers are flying blind.
- **0.2–0.4**: Generic error messages exist but lack context or actionability. Minimal debugging support.
- **0.4–0.6**: Error messages include some context and occasional actionability. Basic debugging is possible but requires effort.
- **0.6–0.8**: Clear, contextual, actionable error messages. Good stack trace quality. Structured logging or debug modes available.
- **0.8–1.0**: Exceptional error handling. Messages function as interactive debugging guides. Rich observability integration. Errors anticipate confusion and guide resolution.

---

## Task 3: Synthesize Context-Weighted Overall Score

**Purpose**: Integrate evaluations from Tasks 1 and 2 into a single coherent score that reflects the library's support infrastructure quality for the specific project and team context provided.

**What This Task Evaluates**:

This task performs the critical synthesis that transforms separate dimension scores into a single meaningful judgment. It must:

1. **Apply Context-Specific Weighting**: Different contexts demand different strengths. The task must weight documentation and error handling dimensions according to:
   - **Team experience level**: Junior teams need more comprehensive support infrastructure across all dimensions
   - **Timeline**: Tight timelines amplify the importance of quick-starts, searchability, and error actionability
   - **Project type and duration**: Long-term platforms need edge case documentation, versioning, and stability; prototypes can tolerate gaps
   - **Quality focus**: Production systems require error taxonomy, observability, and debugging tools; internal tools can accept less
   - **Team size**: Larger teams benefit more from complete documentation that reduces support burden

2. **Recognize Critical Failures**: Avoid averaging away catastrophic gaps. A library with excellent documentation but unusable error messages (or vice versa) should not score as "average." Some dimensions are load-bearing—failure in critical areas must pull the overall score down non-linearly.

3. **Assess Proportionality**: Evaluate whether support infrastructure is appropriate to the library's scope and complexity. A small, focused utility library doesn't need the same documentation depth as a comprehensive framework. Penalize genuine gaps, not honest simplicity.

4. **Account for Interaction Effects**: Strong documentation can partially compensate for weaker error messages (and vice versa) but cannot fully substitute. The synthesis must recognize both complementarity and critical independence between dimensions.

5. **Calibrate Against the Spectrum**: Map the weighted combination of scores to the established quality spectrum:
   - 0.0–0.2: Absent/hostile
   - 0.2–0.4: Significant gaps
   - 0.4–0.6: Adequate
   - 0.6–0.8: Strong
   - 0.8–1.0: Exceptional

**Context Sensitivity Examples**:

- A **junior team on a tight timeline** building a **production system**: Documentation quality (especially getting-started guides, conceptual guides, examples) and error message clarity/actionability are critical. Any significant gap in these areas should dramatically lower the score.

- A **senior team** building a **long-term platform**: API reference completeness, edge case documentation, error taxonomy, and observability are paramount. Getting-started guide quality matters less; these developers can bootstrap themselves if the reference is solid.

- A **mixed team** building an **internal tool** over **several months**: Balanced support infrastructure is valuable but perfection is unnecessary. The score should reflect that adequate documentation and reasonable error messages are sufficient; exceptional quality is not required.

**Scoring Guidance**:

The synthesis must produce a score that honestly answers: "Will this developer, in this situation, succeed or struggle with this library?"

- **0.0–0.2**: Developers will spend more time fighting the library than using it. Support infrastructure is effectively absent or hostile.
- **0.2–0.4**: Developers will frequently struggle. Source code reading and external help will be necessary. Significant friction.
- **0.4–0.6**: Developers can be productive but will encounter periodic friction. Adequate but not pleasant.
- **0.6–0.8**: Developers can work effectively. Strong support infrastructure that covers their needs.
- **0.8–1.0**: Developers will be delighted. Support infrastructure anticipates their needs and eliminates friction. World-class.

**Critical Considerations**:

The synthesis must avoid these traps:
1. Simple averaging that hides critical failures
2. Ignoring context specificity
3. Rewarding volume over utility
4. Penalizing appropriate simplicity
5. Missing ecosystem effects (strong community documentation can supplement official gaps)

The output is a single number, but it represents a nuanced judgment about whether this library's support infrastructure will enable this team to succeed in this project.
