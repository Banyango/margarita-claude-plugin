---
name: margarita-render-executor
description: Renders markdown files using Margarita and executes tasks with the rendered content
version: 1.0.0
---

# Margarita Render Executor Skill

This skill renders markdown files using the Margarita templating engine and uses the rendered output in task execution.

## Purpose

Renders markdown templates with JSON context data using Margarita, then utilizes the rendered markdown content for executing specific tasks.

## Inputs

- **template_path** (required): Path to the markdown template file
- **context_file** (optional): Path to the JSON context file (updated by update-json-context skill)
- **output_path** (optional): Path where rendered markdown should be saved

## Process

1. Execute Margarita render command:
   ```bash
   margarita render <template_path> -c <context_file> -o <output_path>
   ```
2. Use the rendered markdown at <output_path>

## Outputs

- The rendered markdown file at the specified output path

## Example Usage

```json
{
  "template_path": "templates/README.md.margarita",
  "context_file": "docs/context/project-info.json",
  "output_path": "README.md",
}
```

## Dependencies

- **Margarita**: Template rendering engine
- **update-json-context**: Skill for managing context files

## Installation

# Linux:

```shell
curl -fsSL https://raw.githubusercontent.com/Banyango/margarita/main/install-linux.sh | bash -s -- --option
```

# MacOS:

```shell
curl -fsSL https://raw.githubusercontent.com/Banyango/margarita/main/install-macos.sh | bash -s -- --option
```

# Windows (PowerShell):

```powershell
iwr -useb https://raw.githubusercontent.com/Banyango/margarita/main/install-windows.ps1 | iex
```


## Error Handling

- Validates template file exists before rendering
- Handles Margarita rendering errors gracefully
- Provides detailed error messages with line numbers for template syntax errors

## Notes

- Automatically detects Margarita installation. run `margarita --version` to verify.
- Supports `.mg` template extensions
- Can chain with update-json-context skill for complete workflow
- Preserves file permissions when overwriting files

