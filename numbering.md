# Azure Boards – AB# Keywords

Use these keywords in GitHub commit messages and pull request descriptions to link and automatically update Azure Boards work items.

## 1. Supported Keywords

| Keyword | Example | Expected action |
|---|---|---|
| `AB#` | `AB#38` | Link work item only |
| `Fix` | `Fix AB#38` | Resolve or complete |
| `Fixes` | `Fixes AB#38` | Resolve or complete |
| `Fixed` | `Fixed AB#38` | Resolve or complete |
| `To Do` | `To Do AB#38` | Move to To Do |
| `Doing` | `Doing AB#38` | Move to Doing |
| `Done` | `Done AB#38` | Move to Done |
| `Active` | `Active AB#38` | Move to Active |
| `Resolved` | `Resolved AB#38` | Move to Resolved |
| `Closed` | `Closed AB#38` | Move to Closed |
| `Completed` | `Completed AB#38` | Move to completed category |

State names depend on your Azure DevOps process and configured workflow.

## 2. Your Project – Basic Process

```mermaid
flowchart LR
    A[To Do] -->|Doing AB#38| B[Doing]
    B -->|Fixes AB#38| C[Done]
    A -->|Fixes AB#38| C

    style A fill:#dddddd,color:#000
    style B fill:#0078d4,color:#fff
    style C fill:#107c10,color:#fff
```

### Link work item

```bash
git commit -m "Added login page AB#38"
```

### Start working

```bash
git commit -m "Doing AB#38"
```

### Complete work item

```bash
git commit -m "Fixes AB#38"
```

### Complete multiple work items

```bash
git commit -m "Fixes AB#38, Fixes AB#39, Fixes AB#40"
```

### Test without code changes

```bash
git commit --allow-empty -m "Fixes AB#38"
git push origin main
```

## 3. Azure DevOps Process Comparison

| Basic | Agile | Scrum | CMMI |
|---|---|---|---|
| To Do | New | New | Proposed |
| Doing | Active | Approved | Active |
| — | Resolved | Committed | Resolved |
| Done | Closed | Done | Closed |

## 4. Correct and Incorrect Syntax

| Syntax | Status |
|---|---|
| `Fixes AB#38` | ✅ Correct |
| `Fixed AB#38` | ✅ Correct |
| `Done AB#38` | ✅ Correct for Basic |
| `Doing AB#38` | ✅ Correct for Basic |
| `AB#38` | ✅ Link only |
| `AB #38` | ❌ Incorrect |
| `#AB38` | ❌ Incorrect |
| `#AB 38` | ❌ Incorrect |
| `Fixes #38` | ❌ Incorrect for GitHub-to-Azure Boards integration |

**Recommended keyword: `Fixes AB#38`**

This is the same format successfully tested and verified with your [Issue #37](https://dev.azure.com/cloudnautic/project/_workitems/edit/37).

[Microsoft Official Documentation](https://learn.microsoft.com/en-us/azure/devops/boards/github/link-to-from-github?view=azure-devops)
