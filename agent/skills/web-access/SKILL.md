---
name: web-access
description: Web search, URL fetching, GitHub repo cloning, PDF extraction, YouTube video understanding, and local video analysis for Pi coding agent
allowed-tools: web_search, fetch_content, get_search_content, read, write, edit, bash
version: 0.10.7
---

# Web Access

> Comprehensive web interaction capabilities for the Pi coding agent including search, content extraction, and multimedia analysis.

## Overview

The web-access skill provides the Pi coding agent with real-time internet access capabilities through multiple providers and specialized extraction tools. It enables agents to search for current information, fetch and analyze web content, clone repositories, extract data from PDFs, and understand video content from YouTube and local files.

## Capabilities

### Web Search
- Search the web using Perplexity AI, Exa, or Gemini providers
- Returns AI-synthesized answers with source citations
- Supports single queries or multiple varied-angle queries for broader coverage
- Automatic provider selection with fallback hierarchy (Exa → Perplexity → Gemini)
- Optional interactive curation workflow for manual result review

### Content Fetching
- Fetch and extract readable content from URLs
- Supports GitHub repository cloning with automatic caching
- Extracts content from PDF documents
- Processes YouTube videos (transcript + visual analysis)
- Analyzes local video files
- Optional thumbnail and frame extraction for videos

### Specialized Extractors
- GitHub repository exploration (code, issues, PRs)
- RSS/Atom feed parsing
- Remote Procedure Call (RSC) extraction for Next.js
- Summary generation and review workflow

## Usage Patterns

### Search Strategies
For comprehensive research, use multiple varied-angle queries:
```json
{
  "queries": [
    "React 19 performance benchmarks 2026",
    "React server components best practices",
    "React 19 migration guide breaking changes"
  ]
}
```

### Provider Selection
The system automatically selects the best available provider:
1. **Exa** - Preferred for deep research and up-to-date content
2. **Perplexity** - Good for general queries with cited sources
3. **Gemini** - Fallback option requiring browser authentication

### Interactive Curation
By default, searches open an interactive curator interface where you can:
- Review search results in real-time
- Rewrite queries for better results
- Select specific sources for summarization
- Approve or modify AI-generated summaries
- Export curated results with full source attribution

### Content Analysis
After fetching content, use the returned fetchId to access full extracted content:
- Read extracted articles, documentation, or code
- Analyze video transcripts and visual descriptions
- Examine repository structures and file contents
- Process PDF pages and extract structured data

## Best Practices

### Efficient Research
1. Start with 2-4 varied search queries to cover different angles
2. Use `includeContent: true` when you need to analyze fetched pages
3. Leverage the curator workflow for complex research requiring manual review
4. Batch independent tool calls in a single turn to save LLM round-trips

### Video Analysis
For video content analysis:
- Use `prompt` parameter to focus on specific aspects (e.g., "What error appears at 2:15?")
- Extract single frames at known timestamps: `timestamp: "1:23:45"`
- Scan ranges for visual discovery: `timestamp: "23:41-25:00"`
- Sample across entire video: `frames: 6`
- Combine with timestamp ranges for custom density: `timestamp: "0-5:00", frames: 3`

### Repository Analysis
When analyzing GitHub repositories:
- The system automatically clones and caches repositories
- Reuse existing clones when available to save time
- Search within cloned code using standard bash tools
- Generate permalinks to specific lines for precise citations

### Error Handling
- Provider fallback occurs automatically when primary services are unavailable
- Video extraction uses Gemini fallback when bot detection occurs
- Network timeouts and abort signals are supported for long operations
- Rate limiting is managed internally with exponential backoff

## Advanced Features

### Summary Generation
- Automatic summary drafts for selected search results
- Multi-model summary generation with fallback to deterministic summaries
- Summary review workflow for manual refinement and approval
- Configurable summary models and token estimation

### Activity Monitoring
- Real-time web search activity tracking in the agent widget
- Rate limit monitoring and reset timing
- Success/error tracking for all web operations
- Session persistence across agent restarts

### Configuration
Persistent configuration stored in `~/.pi/web-search.json`:
- Default provider selection
- Curator timeout settings
- Keyboard shortcuts for curator (ctrl+shift+s) and activity (ctrl+shift+w)
- Summary model preferences

## Example Workflows

### Technical Research
1. Search for recent developments: `web_search({ queries: ["AI agent frameworks 2026", "LangChain alternatives comparison"] })`
2. Enable content fetching: `web_search({ queries: ["React 19 useOptimistic hook"], includeContent: true })`
3. Review results in curator and approve summary
4. Access full content using returned fetchId

### Video Tutorial Analysis
1. Extract and analyze: `fetch_content({ url: "https://youtube.com/watch?v=abc", prompt: "What are the key steps in this tutorial?" })`
2. Get specific frames: `fetch_content({ url: "local.mp4", timestamp: "00:05:30" })`
3. Sample throughout video: `fetch_content({ url: "presentation.mp4", frames: 10 })`

### Codebase Investigation
1. Search for library: `web_search({ query: "zustand middleware patterns", numResults: 3 })`
2. Fetch repository: `fetch_content({ url: "https://github.com/pmndrs/zustand" })`
3. Search within clone: `bash({ command: "grep -rn 'middleware' /tmp/pi-github-repos/*/zustand" })`
4. Examine specific file: `read({ path: "/tmp/pi-github-repos/*/zustand/src/middleware.ts" })`

## Limitations
- Search providers require API keys or browser authentication
- Video analysis depends on Gemini Pro vision capabilities
- Large repository cloning may be skipped for extremely large repos
- Interactive curator requires UI capabilities in the host agent
- Content extraction may fail on sites with aggressive bot protection
- PDF extraction works best with text-based rather than scanned documents

## See Also
- Librarian skill for specialized open-source library research
- Built-in web_search tool for direct search operations
- fetch_content tool for URL and multimedia processing
- get_search_content for retrieving previously fetched content