# CCS Project Demo - AI-Assisted Project Maturation

## What This Project Does
Demonstrates rapid project framing for CO2 storage and transport using AI agents.
Built to show PRD and MMP how quickly we can mature early-phase projects.

## How to Run Agents

### Full Analysis (all agents in sequence)
```bash
claude agents run 01-data-collector
claude agents run 02-subsurface-analyst
claude agents run 03-transport-analyst
claude agents run 04-project-framer
```

### Individual Analysis
```bash
claude agents run 03-transport-analyst  # Just transport comparison
```

## Key Questions This System Answers
1. When is ship transport favorable vs pipeline?
2. What injection rate is required for each transport solution?
3. What does a complete project frame look like?

## Data Flow
```
input/dummy/*.json → 01-collector → 02-subsurface → 03-transport → 04-framer → output/reports/
```

## For Comparison With
- TDI "Perfect CCS Project" report
- Portfolio analysis (autumn 2024)
