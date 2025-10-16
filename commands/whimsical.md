# Whimsical Diagram Analysis Commands

Analyze Whimsical diagrams to extract step-by-step process flows, SQL queries, and business logic.

## /whimsical <url>

Analyze a Whimsical diagram and generate step-by-step documentation.

**Usage:**
```
/whimsical https://whimsical.com/diagram-id@position-anchor
```

**What it does:**
1. Launches the whimsical-analyzer agent
2. Opens the Whimsical URL using Playwright
3. Extracts text content, SQL queries, and flow logic
4. Generates structured documentation with:
   - Numbered steps
   - SQL queries in code blocks
   - Parameter descriptions
   - Conditional logic as sub-steps
   - Expected results and example data

**Example:**
```
/whimsical https://whimsical.com/card-payment-reminder-service-LBsD3XPuTW28dh4YSpLsKL@or4CdLRbgroRqyaVruR2WLnvuqmCunCQmx2yzf7z9
```

**Output Format:**
```markdown
1. Step description
```sql
SELECT * FROM table WHERE condition;
```
Expected results: ...

2. Next step
   2.1 Sub-step or conditional
   2.2 Another sub-step

3. Continue...
```

---

Use the whimsical-analyzer agent to extract and document process flows from Whimsical diagrams. Provide the full Whimsical URL including the position anchor (@...) to focus on a specific section.
