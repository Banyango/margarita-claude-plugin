---
name: update-json-context
description: Updates JSON context files for markdown rendering
version: 1.0.0
---

# Update JSON Context Skill

This skill updates JSON context files that are used by other Claude skills to render markdown documentation.

## Purpose

Maintains and updates structured JSON context files that contain project information, documentation metadata, and content configuration used for markdown rendering.

## Inputs

- **file_path** (required): Path to the JSON context file to update
- **updates** (required): Object containing the fields to update
- **merge_strategy** (optional): Strategy for merging updates - "replace" or "merge" (default: "merge")

## Process

1. Read the existing JSON context file
2. Validate the JSON structure
3. Apply updates based on the merge strategy:
   - **merge**: Deep merge new values with existing values
   - **replace**: Replace entire sections with new values
4. Validate the updated JSON structure
5. Write the updated content back to the file
6. Return confirmation with updated fields

## Outputs

- **status**: Success or error status
- **updated_fields**: List of fields that were updated
- **file_path**: Path to the updated JSON context file
- **preview**: Preview of the updated JSON structure

## Example Usage

```json
{
  "file_path": "docs/context/project-info.json",
  "updates": {
    "project_name": "My Project",
    "version": "1.0.0",
    "description": "A sample project",
    "sections": {
      "installation": {
        "title": "Installation Guide",
        "order": 1
      }
    }
  },
  "merge_strategy": "merge"
}
