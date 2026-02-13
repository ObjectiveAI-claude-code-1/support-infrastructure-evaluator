Evaluate the support systems that enable developers to learn, debug, and maintain code built with a library—specifically documentation quality and error messages/debuggability.

This function assesses whether developers can successfully adopt, understand, and debug the library without excessive friction.

Input Schema:
- library: Candidate library description (text, image, audio, video, or multimodal composite)
- context: Project context (team_experience, language_ecosystem, project_type, timeline, team_size, quality_focus)

Evaluation Dimensions:

1. DOCUMENTATION QUALITY:
   - Getting-Started Guide: Works in <5 minutes? Minimal prerequisites? Shows visible results quickly?
   - API Reference: Complete, accurate, searchable? Includes types, parameters, return values, exceptions?
   - Conceptual Guides: Explain the 'why' behind design decisions? Build mental models?
   - Edge Case Documentation: Boundaries, limitations, unusual behaviors documented?
   - Non-Trivial Examples: Go beyond hello-world? Show judgment and production patterns?
   - Searchability & Navigation: Clear organization? Good cross-references? Versioned?

2. ERROR MESSAGES & DEBUGGABILITY:
   - Clarity: Do messages say what went wrong in unambiguous terms?
   - Context: Include relevant state information (inputs, expected vs. actual, configuration)?
   - Actionability: Suggest what to do next? Common fixes or interpretations?
   - Error Taxonomy: Are errors typed or coded for programmatic handling?
   - Locatability: Do stack traces point to user code or get lost in library internals?
   - Logging & Observability: Structured logging? Debug modes? Diagnostic tools?

Context Sensitivity:
- For junior teams: Comprehensive documentation and clear error messages become critical
- For senior teams: Can work with less hand-holding but benefit from complete references
- For tight timelines (weeks): Quick-start guides essential
- For long-term platforms (years): Conceptual guides and edge case documentation weighted higher
- For production: Error typing and observability hooks become critical

Output: A single floating-point score from 0.0 to 1.0 representing the quality of documentation and error handling infrastructure.

Type: scalar.function