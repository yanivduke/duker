# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Duker is a terminal-based AI coding assistant (v0.3.0) that leverages agentic patterns to provide intelligent, context-aware coding assistance. Built on DukeCode design principles, Duker routes user requests through specialized agent patterns to deliver optimal solutions using the most appropriate LLM and tools.

## Technology Stack

- **Runtime**: Node.js >= 18.0.0
- **Language**: TypeScript (strict mode)
- **Module System**: ES Modules (`"type": "module"`)
- **Terminal UI**: Ink + React (for interactive CLI)
- **AI Framework**: Vercel AI SDK v5 (multi-provider LLM support)
- **Vector Database**: ChromaDB (for RAG)
- **CLI Framework**: Commander.js
- **Testing**: Vitest
- **Linting**: ESLint with TypeScript parser

## Development Commands

```bash
# Install dependencies
npm install

# Full setup (install + load knowledge base)
npm run setup

# Development mode (latest CLI v3 with Ink UI)
npm run dev

# Run specific CLI versions
npm run dev:v1    # Basic CLI
npm run dev:v2    # Enhanced CLI
npm run dev:v3    # Full Ink/React UI (default)

# Build TypeScript to dist/
npm run build

# Run tests
npm test

# Lint code
npm run lint

# Type checking
npm run type-check

# Load knowledge base into ChromaDB
npm run load-knowledge
```

### Usage Examples

```bash
# Interactive chat
npm run dev chat

# Single question
npm run dev ask "How do I create a React component?"
```

## Core Architecture

### Orchestrator-Workers Pattern

```
User Input → Router Agent → Security Layer → Pattern Selection → Specialized Agent(s)
                                ↓                                        ↓
                    [Permission Check: Allow Once/Session/Always/Reject]
                                ↓                                        ↓
                    [Reflection, Tool Use, Planning, Multi-Agent] → LLM(s)
                                ↓
                    [MCP Tools: Shell, Web Search, Context, RAG, Git, Vision]
                                ↓
                            Response
```

### Agentic Patterns Implemented

1. **Reflection Pattern** (v1, v2, v3): Self-evaluate and iteratively refine outputs
2. **Tool Use Pattern**: Integration with MCP tools (shell, web search, RAG, context)
3. **ReAct Pattern**: Combined reasoning and action with external tool interaction
4. **Planning Pattern**: Break complex tasks into manageable subtasks
5. **Multi-Agent Pattern**: Specialized agents (security, testing, performance) collaborate

### Extended Thinking System

The crown jewel of Duker - enables 100+ step reasoning chains:

- **ExtendedThinkingEngine**: Main orchestrator for deep, iterative reasoning
- **ThinkingStepManager**: Tracks every reasoning step with dependencies
- **CritiqueEngine**: Self-evaluates solutions across 10 quality dimensions
- **IterationController**: Smart stopping conditions (quality met, stalled, timeout)
- **ResearchOrchestrator**: Auto-triggers web searches when uncertain
- **ParallelThinkingEngine**: Explores multiple approaches simultaneously

## Project Structure

```
duker/
├── src/
│   ├── agents/                       # Agent implementations
│   │   ├── router-agent.ts           # V1 orchestrator
│   │   ├── router-agent-v2.ts        # V2 enhanced routing
│   │   ├── reflection-agent.ts       # V1 self-evaluation
│   │   ├── reflection-agent-v2.ts    # V2 with quality scoring
│   │   ├── reflection-agent-v3.ts    # V3 with extended thinking
│   │   ├── react-agent.ts            # ReAct pattern (reason + act)
│   │   ├── react-agent-local.ts      # Optimized for local LLMs
│   │   ├── tool-use-agent.ts         # Function calling pattern
│   │   ├── planning-agent.ts         # Task decomposition
│   │   └── multi-agent/              # Multi-agent coordination
│   │       ├── coordinator.ts
│   │       ├── base-specialist.ts
│   │       └── specialists/
│   │           ├── security-agent.ts
│   │           ├── testing-agent.ts
│   │           └── performance-agent.ts
│   │
│   ├── core/                         # Core systems
│   │   ├── thinking/                 # Extended thinking engine
│   │   │   ├── extended-thinking-engine.ts
│   │   │   ├── thinking-step-manager.ts
│   │   │   ├── critique-engine.ts
│   │   │   ├── iteration-controller.ts
│   │   │   ├── research-orchestrator.ts
│   │   │   ├── parallel-thinking-engine.ts
│   │   │   └── types.ts
│   │   ├── iteration-manager.ts      # Loop prevention
│   │   └── state-manager.ts          # State management
│   │
│   ├── security/                     # Security layer
│   │   ├── permission-manager.ts     # Permission orchestration
│   │   ├── permission-store.ts       # Persistent storage
│   │   ├── risk-assessment.ts        # Risk level evaluation
│   │   └── audit-logger.ts           # Operation logging
│   │
│   ├── llm/                          # LLM provider layer
│   │   ├── llm-manager.ts            # Provider manager
│   │   ├── base-provider.ts          # Abstract base class
│   │   └── providers/
│   │       ├── anthropic-provider.ts
│   │       └── ollama-provider.ts
│   │
│   ├── mcp/                          # MCP tool implementations
│   │   ├── shell-tool.ts             # Terminal command execution
│   │   ├── context-tool.ts           # File/codebase analysis
│   │   ├── web-search-tool.ts        # Tavily search integration
│   │   ├── rag-tool.ts               # ChromaDB vector search
│   │   ├── memory-tool.ts            # Session memory
│   │   ├── git-tool.ts               # Git operations
│   │   ├── vision-tool.ts            # Image analysis
│   │   └── code-analysis-tool.ts     # Static code analysis
│   │
│   ├── config/                       # Configuration
│   │   └── model-config.ts           # Model selection config
│   │
│   ├── types/                        # TypeScript definitions
│   │   └── index.ts                  # All type exports
│   │
│   ├── utils/                        # Utilities
│   │   └── knowledge-loader.ts       # ChromaDB loader
│   │
│   ├── cli.ts                        # CLI v1 (basic)
│   ├── cli-v2.ts                     # CLI v2 (enhanced)
│   └── cli-v3.tsx                    # CLI v3 (Ink/React UI)
│
├── docs/
│   ├── specs/                        # Technical specifications
│   │   ├── extended-thinking-system.md
│   │   ├── security-layer.md
│   │   ├── router-agent.md
│   │   ├── mcp-tools.md
│   │   ├── llm-provider-layer.md
│   │   ├── multi-agent-pattern.md
│   │   └── ...
│   ├── guides/                       # User guides
│   └── EXTENDED_THINKING_README.md
│
├── knowledge/                        # RAG knowledge base files
│   └── vue3-vuetify3-guide.md
│
├── examples/
│   └── extended-thinking-examples.ts # Usage examples
│
├── scripts/
│   └── load-knowledge.ts             # Knowledge base loader
│
├── .duker/                           # Runtime data (created at runtime)
│   ├── permissions.json              # Saved permissions
│   └── audit.log                     # Security audit log
│
├── .env.example                      # Environment template
├── package.json
├── tsconfig.json
└── CLAUDE.md                         # This file
```

## LLM Provider Support

### Supported Providers (via Vercel AI SDK)

| Provider | Use Case | Models |
|----------|----------|--------|
| **Anthropic** | Complex reasoning, tool use | claude-3-5-sonnet, claude-3-opus, claude-3-haiku |
| **OpenAI** | General purpose | gpt-4, gpt-4-turbo, gpt-3.5-turbo |
| **Google** | Multi-modal | gemini-pro, gemini-1.5-pro |
| **Ollama** | Local/offline | codellama, deepseek-coder, qwen2.5-coder, phind-codellama |

### Configuration

Set in `.env`:
```bash
DUKER_DEFAULT_PROVIDER=anthropic    # or ollama for local
DUKER_DEFAULT_MODEL=claude-3-5-sonnet-20241022
DUKER_PREFER_LOCAL=false            # true for offline mode
```

## Security Layer

### Risk Levels

| Level | Code | Operations | Behavior |
|-------|------|------------|----------|
| SAFE | 0 | Read-only operations | Auto-allowed |
| LOW | 1 | Create files in project | Prompt once |
| MEDIUM | 2 | Modify existing files | Always prompt |
| HIGH | 3 | Delete files, install packages | Always prompt |
| CRITICAL | 4 | Shell commands, network access | Always prompt with warning |

### Permission Scopes

- **Allow Once**: Execute this specific operation now
- **Allow for Session**: Allow until Duker exits (24 hours max)
- **Allow Always**: Saved to `.duker/permissions.json`
- **Reject**: Block execution (can be permanent)

## MCP Tools Available

| Tool | Purpose | Risk Level |
|------|---------|------------|
| `ShellTool` | Execute terminal commands | Context-dependent |
| `ContextTool` | Read/analyze files and codebase | SAFE |
| `WebSearchTool` | Tavily API web search | LOW |
| `RAGTool` | ChromaDB vector search | SAFE |
| `MemoryTool` | Session memory storage | SAFE |
| `GitTool` | Git operations | MEDIUM-HIGH |
| `VisionTool` | Image analysis | SAFE |
| `CodeAnalysisTool` | Static code analysis | SAFE |

## Environment Variables

```bash
# Required
ANTHROPIC_API_KEY=your_key          # For Claude models

# Optional Providers
OPENAI_API_KEY=your_key             # For GPT models
GOOGLE_API_KEY=your_key             # For Gemini models
TAVILY_API_KEY=your_key             # For web search

# Local LLM (Ollama)
OLLAMA_BASE_URL=http://localhost:11434
DUKER_PREFER_LOCAL=true
DUKER_DEFAULT_PROVIDER=ollama
DUKER_DEFAULT_MODEL=codellama:13b

# RAG (ChromaDB)
CHROMA_HOST=localhost
CHROMA_PORT=8000
DUKER_USE_RAG=true

# Iteration Control
DUKER_MAX_ITERATIONS=7
DUKER_MAX_DURATION=300000           # 5 minutes
DUKER_QUALITY_THRESHOLD=0.80
DUKER_TOKEN_BUDGET=50000

# Temperature by Task Type
TEMP_CODE_GENERATION=0.2
TEMP_DEBUGGING=0.1
TEMP_REFACTORING=0.15
TEMP_ANALYSIS=0.3
TEMP_DOCUMENTATION=0.4
```

## Key Implementation Patterns

### Agent Communication Protocol

Agents use structured XML-like output:
```xml
<task_analysis>
  <complexity>high</complexity>
  <recommended_pattern>orchestrator-workers</recommended_pattern>
  <subtasks>
    <task type="research" agent="tool">Gather documentation</task>
    <task type="planning" agent="planning">Design architecture</task>
  </subtasks>
</task_analysis>
```

### Extended Thinking Quality Dimensions

The CritiqueEngine evaluates solutions on 10 dimensions:
1. Logical Coherence
2. Assumptions Validity
3. Coverage Score
4. Edge Cases Handling
5. Solution Quality
6. Best Practices
7. Uncertainty Areas
8. Missing Information
9. Alternative Approaches
10. Overall Confidence

### Smart Stopping Conditions

The IterationController stops when:
- Quality >= 0.90 AND Confidence >= 0.85
- Early stop at Confidence >= 0.95
- Stalled (no improvement for 3 cycles)
- Diminishing returns (improvements < 0.05)
- Max iterations reached (20-30)
- Token budget exhausted
- Timeout reached

## Code Conventions

### TypeScript Standards

- Strict mode enabled
- Use explicit return types
- Prefer interfaces over type aliases
- Use `import type` for type-only imports
- ES Module imports with `.js` extension in imports

### File Naming

- `kebab-case` for all files
- `-v2`, `-v3` suffix for versioned implementations
- `.tsx` extension for Ink/React components

### Error Handling

- All async operations use try/catch
- Errors propagate with context via custom error types
- Security operations fail closed (deny on error)

## Testing

```bash
npm test                    # Run all tests
npm test -- --watch         # Watch mode
npm test -- path/to/file    # Run specific test
```

## Documentation

- `/docs/specs/` - Technical specifications for each component
- `/docs/guides/` - User guides and tutorials
- `IMPLEMENTATION_SUMMARY.md` - Extended thinking system overview
- `CHANGELOG.md` - Version history
- `README.md` - User-facing documentation

## Development Workflow

1. **Feature Development**
   - Create feature branch from main
   - Implement with TypeScript strict mode
   - Add tests for new functionality
   - Run `npm run type-check && npm run lint && npm test`
   - Update relevant documentation

2. **Adding New Agent**
   - Extend base patterns in `src/agents/`
   - Register in `src/agents/index.ts`
   - Update router agent routing logic
   - Add specs to `docs/specs/`

3. **Adding New MCP Tool**
   - Implement MCPTool interface in `src/mcp/`
   - Register in `src/mcp/index.ts`
   - Define risk level in risk assessment
   - Update security layer if needed

## Architecture Principles

- **Simplicity First**: Seek simplest solution; add complexity only when needed
- **Modular Agents**: Single responsibility per agent
- **Dynamic Routing**: Select patterns/LLMs based on task requirements
- **Security by Default**: All operations require explicit permission
- **Fail Closed**: Deny access when uncertain about permissions
- **Transparent Thinking**: Extended thinking chains are exportable/auditable
