---
description: Analyze Whimsical diagrams to extract step-by-step process flows, SQL queries, and business logic
argument-hint: <whimsical-url>
---

Analyze the Whimsical diagram at this URL and generate comprehensive step-by-step documentation:

**URL**: $ARGUMENTS

Use the `whimsical-analyzer` agent to:
1. Navigate to the Whimsical URL using Playwright browser automation
2. Extract all text content, SQL queries, and flow logic from the diagram
3. Click on comment indicators to reveal SQL queries and annotations
4. Generate structured documentation with:
   - Numbered process steps
   - SQL queries in formatted code blocks
   - Parameter descriptions (e.g., `${parameter}$`)
   - Conditional logic as sub-steps
   - Expected results and example data

**CRITICAL**: Follow all validation rules in the agent:
- Extract ONLY what is visible in the diagram
- Use EXACT table and column names from the diagram
- Never fabricate or assume content
- Validate extraction against screenshots
- Report partial extractions rather than guessing

Launch the whimsical-analyzer agent to process this URL.
