# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a **documentation repository** for the n8n workflow automation platform. It contains curated reference documentation (fetched from Context7) organized as static markdown files — there is no application code, build system, or test suite.

## Repository Structure

- `docs/` — All documentation lives here as markdown files
  - `api-reference.md` — REST API endpoints, authentication (X-N8N-API-KEY header)
  - `nodes-and-workflows.md` — Node development in TypeScript, INodeType interface, expressions (`$json`, `$workflow`, `$exec`)
  - `ai-and-langchain.md` — AI agents, LangChain integration, `$fromAI()`, MCP server, task runners
  - `deployment-and-configuration.md` — Docker/K8s/GCP deployment, environment variables, database/Redis config
  - `error-handling-and-data.md` — NodeOperationError/NodeApiError, data transformation, binary data, item linking
  - `integrations-and-credentials.md` — Credential types (Header, OAuth2, Basic), external secrets, community nodes

## MCP Server Integration

This repo is configured with an n8n MCP server (`.mcp.json`) that connects to a live n8n instance at `n8n.danieleskinazi.com`. Available MCP tools include:
- `mcp__n8n-mcp__search_workflows` / `get_workflow_details` — browse and inspect workflows
- `mcp__n8n-mcp__execute_workflow` / `get_execution` — trigger and monitor workflow runs
- `mcp__n8n-mcp__publish_workflow` / `unpublish_workflow` — manage workflow state

## Working with This Repo

- No build, lint, or test commands — this is markdown-only
- Documentation source: [n8n-docs on GitHub](https://github.com/n8n-io/n8n-docs) via [Context7](https://context7.com/n8n-io/n8n-docs)
- When updating docs, maintain the existing markdown structure and heading hierarchy
- The n8n REST API authenticates via `X-N8N-API-KEY` header; OpenAPI spec is at `/api/v1/openapi.yml`
