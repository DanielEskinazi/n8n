# AI Research Agent

## Overview
An AI-powered research assistant that takes a question, searches multiple sources, synthesizes findings with citations, and returns a structured answer via chat or email.

## Trigger
- **Type:** Webhook (POST) or n8n Chat trigger
- **Payload:** `{ "question": "What are the best practices for...", "depth": "quick|thorough", "format": "email|chat|document" }`

## Workflow Steps
1. **Trigger** — receive research question
2. **AI Planning** — LLM agent decides on a research strategy:
   - Break the question into sub-questions
   - Identify which sources to query
   - Determine search terms for each source
3. **Parallel Search** (split into branches):
   - Branch A: **Web search** — SerpAPI / Brave Search API for general results
   - Branch B: **Academic** — Semantic Scholar API or Google Scholar scrape
   - Branch C: **Documentation** — search relevant docs (GitHub, official docs)
   - Branch D: **News** — news API for recent developments
   - Branch E: **Internal knowledge** — search company Notion/Confluence if relevant
4. **Merge results** — combine all search results
5. **AI Synthesis** — send all results to LLM with instructions:
   - Answer the original question comprehensively
   - Cite sources inline with numbered references
   - Rate confidence level (high/medium/low)
   - Highlight conflicting information across sources
   - Suggest follow-up questions
6. **Format output** based on requested format:
   - **Chat:** return structured markdown response
   - **Email:** send formatted HTML email with the research report
   - **Document:** create a Notion page or Google Doc with the full report
7. **Log** — save the research query and result for future reference

## Output Format
```
# Research: {question}

## Summary
{2-3 paragraph comprehensive answer}

## Key Findings
1. {Finding 1} [1][2]
2. {Finding 2} [3]
3. {Finding 3} [4][5]

## Conflicting Information
- Source [1] says X, but source [3] suggests Y. The more recent data [3] is likely more accurate.

## Confidence Level: High/Medium/Low
{Explanation of confidence}

## Follow-up Questions
- {Suggested deeper question 1}
- {Suggested deeper question 2}

## Sources
[1] {Title} — {URL} (accessed {date})
[2] {Title} — {URL} (accessed {date})
...
```

## Credentials Required
- OpenAI or Anthropic API key (for planning and synthesis)
- SerpAPI key or Brave Search API key
- Semantic Scholar API key (free tier available)
- Notion API key / Google Docs OAuth2 (for document output)
- Gmail OAuth2 (for email output)

## Error Handling
- If a search source fails, proceed with results from other sources
- If no results are found, have the AI clearly state the limitations
- If the question is ambiguous, ask for clarification before researching
- Set a timeout for the entire workflow (5 minutes max)

## Configuration Options
- Enabled search sources
- Depth modes:
  - `quick`: 1-2 sources, brief answer (< 1 min)
  - `thorough`: all sources, comprehensive report (2-5 min)
- Output format default
- Maximum sources to cite
- Language preference
- Domain focus (tech, business, science, general)
- Internal knowledge base to include
