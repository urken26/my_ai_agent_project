# CCS Project Demo - AI-Assisted Project Maturation

## Purpose
This repository demonstrates how AI agents can accelerate early-phase project framing for CCS (Carbon Capture and Storage) projects.

Built for Equinor PRD/MMP to show:
- **Speed**: From data to project frame in minutes
- **Consistency**: Structured analysis every time
- **Transparency**: Clear assumptions and reasoning

## Quick Start

1. Ensure Claude Code is connected to this repo
2. Run the full analysis:
```bash
   claude agents run 01-data-collector
   claude agents run 02-subsurface-analyst
   claude agents run 03-transport-analyst
   claude agents run 04-project-framer
```
3. Find your project frame in `/output/reports/project-frame.md`

## Agents

| Agent | Purpose |
|-------|---------|
| 01-data-collector | Parse and validate input data |
| 02-subsurface-analyst | Analyze storage and injection |
| 03-transport-analyst | Compare ship vs pipeline |
| 04-project-framer | Generate project overview |

## Data

- `/input/dummy/` - Test data for demonstration
- `/input/production/` - Real project data (when available)

## Outputs

- `/output/analysis/` - Intermediate analysis files (JSON)
- `/output/reports/` - Final reports (Markdown)

## Key Questions Answered

1. When is ship transport favorable vs pipeline?
2. What injection rate/injectivity is required?
3. What does a complete project frame look like?

## Comparison

Results can be compared with:
- TDI "Perfect CCS Project" report
- Equinor Portfolio Analysis (2024)
