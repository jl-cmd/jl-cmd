# AI Builder Portfolio

**AI agent infrastructure · Developer tools · Production automation**

I build tools that help AI coding agents complete complex engineering work reliably. My focus is on repeatable workflows, automated quality checks, evidence-based research, persistent context, and practical integration of multiple AI platforms into real software development.

## Featured work

| Project | What it delivers |
| :--- | :--- |
| [claude-dev-env](https://github.com/jl-cmd-projects/claude-dev-env) | A reusable AI development environment that installs coding standards, testing and quality hooks, specialized agents, skills, and execution policies. |
| [DeepStack](https://github.com/jl-cmd-projects/DeepStack) | A cross-platform agent plugin that expands the depth and scope of engineering tasks and requires evidence before declaring work complete. Supports Claude Code, Codex, Copilot, and Cursor. |
| [claude-workflow](https://github.com/jl-cmd/claude-workflow) | Enforces multi-step workflows using persistent completion state and a hook that prevents premature completion. |
| [claude-deep-research](https://github.com/jl-cmd/claude-deep-research) | A research agent and skill suite with iterative source discovery, official-documentation-first research, citation requirements, and structured reports. |
| [claude-journal](https://github.com/jl-cmd/claude-journal) | Persistent agent memory, session reports, memory consolidation, and project-level summaries with optional Obsidian integration. |
| [prompt-generator](https://github.com/jl-cmd/prompt-generator) | Repository-aware task specification, structured prompt generation, validation, and user-approved agent execution. |
| [groq-prompt-scorer](https://github.com/jl-cmd/groq-prompt-scorer) | A lightweight LLM-powered prompt quality classifier with rate-limit fallback and fail-open behavior. Integrates with the Groq API. |

## How the tools fit together

```mermaid
flowchart TD
    A[Engineering goal] --> B[Define a clear task]
    B --> C[Research and plan]
    C --> D[Agent implementation]
    D --> E[Automated checks]
    E --> F[Verify completion]
    F --> G[Record outcomes]
    G --> H[Reusable knowledge]
    H --> B
```

These projects address different parts of the same challenge: making AI-assisted engineering repeatable, auditable, and useful across sessions and codebases.

## Real-world application

My work also includes Python-based business automation, API integrations, and workflow orchestration. I use AI-assisted development as part of ongoing software engineering, including testing, review, and maintenance.

The public projects above provide inspectable examples of the reusable engineering tools behind that work.

## Additional ecosystem work

- [pstack fork](https://github.com/jl-cmd/pstack-claude) — work in the broader ecosystem of structured engineering skills and agent workflows. This is an upstream-derived project; its original authorship is credited in the repository.
- [Prompt quality classification](https://github.com/jl-cmd/groq-prompt-scorer) — an example of using a lightweight model for a targeted engineering decision.

## What I would build with Grok

- A Grok-compatible agent workflow and quality-checking layer.
- Cross-model evaluations of coding, research, verification, and tool use on real engineering tasks.
- Reliable agent orchestration with explicit completion criteria, persistent state, and reviewable evidence.
- Reusable integrations that help developers adopt Grok within existing coding workflows.

I would use the Builders program to explore Grok's coding and API capabilities, build practical integrations, and provide actionable feedback based on real development workflows.

---

**Technical focus:** Python, TypeScript, Node.js, GitHub, automated testing, API integrations, agent hooks, and multi-model workflows.

All linked projects are public. This portfolio describes project capabilities; it makes no claims about independently measured performance or usage.
