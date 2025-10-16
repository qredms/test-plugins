# Whimsical Diagram Analyzer Plugin

A Claude Code plugin that extracts step-by-step process flows and SQL queries from Whimsical diagrams using automated browser interaction.

## Features

- **Automated Diagram Analysis**: Navigate and extract content from Whimsical diagrams using Playwright
- **SQL Query Extraction**: Automatically identify and extract SQL queries from diagram annotations
- **Structured Documentation**: Generate numbered step-by-step documentation with code blocks
- **Parameter Detection**: Extract and document parameters, conditional logic, and data flows
- **Visual Validation**: Take screenshots to verify extracted content matches the diagram

## Installation

### 1. Add the Plugin Marketplace

```bash
/plugin marketplace add qredms/test-plugins
```

### 2. Install the Plugin

```bash
/plugin install whimsical-diagram-analyzer@qred-tools
```

Or use the interactive plugin browser:

```bash
/plugin
```

## Prerequisites

This plugin requires the **Playwright MCP server** to be configured in your Claude Code settings. The Playwright MCP provides browser automation capabilities needed to interact with Whimsical diagrams.

To configure Playwright MCP, add it to your Claude Code MCP settings:

```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["-y", "@executeautomation/playwright-mcp-server"]
    }
  }
}
```

## Usage

Use the `/whimsical` command followed by a Whimsical diagram URL:

```bash
/whimsical https://whimsical.com/diagram-id@position-anchor
```

### Example

```bash
/whimsical https://whimsical.com/card-payment-reminder-service-LBsD3XPuTW28dh4YSpLsKL@or4CdLRbgroRqyaVruR2WLnvuqmCunCQmx2yzf7z9
```

### What It Does

1. Launches the specialized `whimsical-analyzer` agent
2. Opens the Whimsical URL using Playwright browser automation
3. Extracts text content, SQL queries, and flow logic from the diagram
4. Generates structured documentation with:
   - Numbered process steps
   - SQL queries in formatted code blocks
   - Parameter descriptions and data types
   - Conditional logic as sub-steps
   - Expected results and example data

### Output Format

The plugin generates markdown documentation structured as:

```markdown
## Process Flow

1. Step description
```sql
SELECT * FROM table WHERE condition;
```
**Parameters**:
- `${parameter}$`: Description
**Expected results**: ...

2. Next step
   2.1 Sub-step or conditional branch
   2.2 Another sub-step

3. Continue...
```

## Features in Detail

### SQL Query Extraction

The plugin identifies SQL queries in:
- Comment boxes and annotations
- Text elements and sticky notes
- Code blocks within the diagram

### Conditional Logic Detection

Automatically identifies and documents:
- Decision points and branches
- Status checks and validations
- Loop conditions
- Error handling paths

### Parameter Documentation

Extracts and documents:
- Parameter names (e.g., `${reminderDay}$`)
- Data types and formats
- Conditional values
- Example data

## Agent Architecture

The plugin uses a specialized agent (`whimsical-analyzer`) that:

1. **Navigates to Whimsical diagrams** using Playwright MCP
2. **Clicks comment indicators** to reveal SQL queries and annotations
3. **Extracts content** using multiple DOM traversal strategies
4. **Validates extraction** by comparing against screenshots
5. **Generates documentation** in structured markdown format

The agent follows strict validation rules to ensure accuracy:
- Never fabricates or assumes content
- Uses exact table and column names from the diagram
- Validates extraction against visual screenshots
- Reports partial extractions rather than guessing

## Troubleshooting

### Plugin not found
Ensure you've added the marketplace:
```bash
/plugin marketplace add qredms/test-plugins
```

### Browser automation errors
Verify Playwright MCP is configured in your Claude Code settings. Check that the MCP server is running:
```bash
/mcp list
```

### Incomplete extraction
The agent may report partial extraction if:
- Diagram contains complex SVG structures
- Comments are collapsed and not automatically expanded
- Text is embedded in non-standard elements

In these cases, the agent will provide a partial extraction report with screenshots for manual review.

## Contributing

To contribute improvements or report issues, please visit the [GitHub repository](https://github.com/qredms/test-plugins).

## License

MIT License

## Version History

- **1.0.0** (2025-10-16): Initial release
  - Whimsical diagram navigation and extraction
  - SQL query parsing and documentation
  - Step-by-step process flow generation
  - Screenshot validation and verification
