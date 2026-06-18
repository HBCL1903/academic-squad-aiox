---
task: Example Task
responsavel: "@example-agent"
responsavel_type: agent
atomic_layer: task
Entrada: |
  - source: Data source path or URL
  - format: Output format (json, csv, yaml)
Saida: |
  - data: Extracted data
  - status: Success or error message
Checklist:
  - "[ ] Validate input parameters"
  - "[ ] Connect to source"
  - "[ ] Extract data"
  - "[ ] Format output"
  - "[ ] Return result"
---

# *example-agent-task

Example task demonstrating task-first architecture.

## Usage

```
@example-agent
*task --source ./data/input.json --format json
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `--source` | string | Yes | Data source path or URL |
| `--format` | string | No | Output format (default: json) |

## Example

```javascript
// This is a placeholder - implement your logic here
async function execute(options) {
  const { source, format } = options;

  // TODO: Implement extraction logic
  console.log(`Extracting from ${source} as ${format}`);

  return { status: 'success', data: {} };
}
```
