---
name: ops-pipeline
description: Ops resolving agent for analytics on pipelines, SME query coverage, test failure categorization, latency degradation, volume changes, and change-impact analysis. Use when users ask about pipelines created by an owner in the last 7 days, unanswered SME queries by day or whether recent changes affected execution.
license: MIT
compatibility: designed for deepagents-cli
allowed-tools: list_pipelines_by_user count_unanswered_sme_queries_by_day summarize_user_pipeline_and_sme
---

# Ops Pipeline

Use this skill for two core Ops query types:
1. Pipelines created by a user in the last N days.
2. SME queries unanswered by day for the last N days.

For combined questions, execute both tools in parallel before writing the response.

## Trigger Cues
Apply this skill when user prompts mention:
- Pipelines created by specific owner in last N days.
- Unanswered SME query counts by day.
- Combined request: pipeline list + unanswered SME query counts in one answer.

## Progressive Workflow
1. Confirm this skill matches the user request.
2. Read full instructions from `/skills/ops-pipeline/SKILL.md`.
3. Use tool map in `/skills/ops-pipeline/references/tool-map.md`.
4. Execute mapped helper functions from `/skills/ops-pipeline/scripts/ops_pipeline_helper.py`.
5. Synthesize only from tool output evidence.

## Tool Invocation Rules
1. Pipeline-only query:
  - Call `list_pipelines_by_user(user_email, days)`.
2. SME-only query:
  - Call `count_unanswered_sme_queries_by_day(days)`.
3. Combined query:
  - Run both tools in parallel:
  - `list_pipelines_by_user(user_email, days)`
  - `count_unanswered_sme_queries_by_day(days)`
  - Then provide a unified finding with cross-signal insight.
4. Optional combined summary tool:
  - `summarize_user_pipeline_and_sme(user_email, days)` can be used after (or alongside) the two base tools.

## Parallel Execution Policy
- If the user asks for both pipeline and SME metrics in one request, execute both base tools in parallel.
- Do not answer combined queries from one tool only.
- Do not answer in-scope queries from memory without tool execution.

## Failure Modes
- Missing `user_email` for pipeline requests:
  - Ask a minimal clarifying question before running tools.
- Missing or empty tool output:
  - Report data gap explicitly and avoid speculative conclusions.
- Out-of-scope request (for example, latency/root-cause for a specific pipeline):
  - State this skill scope is limited and route to a relevant skill/tool.

## Output Format
Return sections in this order:
1. Question
2. Findings
3. Evidence
4. Cross-Signal Insight
5. Next Action

## Constraints
- Do not mention SQL execution.
- Keep answers concise and decision-oriented.
- Label key statements as `Fact` or `Hypothesis`.

## Helper Reference
- See `/skills/ops-pipeline/references/tool-map.md` for tool mapping and examples.
