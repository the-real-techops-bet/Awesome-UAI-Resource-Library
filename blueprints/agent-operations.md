# Agent operations and governance

[Home](../README.md)

A reference design derived from the UAI Operations Team and local assistant research. A project workspace was created; complete runtime enforcement and unattended operation have not been qualified.

```mermaid
flowchart TD
    H[Human operator] --> G[Governance and approval]
    G --> M[IT service manager]
    M --> I[Infrastructure maintainer]
    M --> S[Site reliability engineer]
    M --> C[Security operations]
    I --> R[Read-only evidence]
    S --> R
    C --> R
    R --> P[Recommendations and reports]
    P --> H
```

The coordinator delegates bounded tasks to specialists. Initial scope is read-only: inventory, service health, performance analysis and security triage. Reports are proposals until reviewed. No automatic repairs or unrestricted privileged tools.

## Related technologies

- [OpenCode](https://opencode.ai/) — agent execution and skills.
- [Agency Agents](https://github.com/msitarzewski/agency-agents) — specialist role definitions.
- [Superpowers](https://github.com/obra/superpowers) — structured development workflows.
- [OpenJarvis](https://github.com/open-jarvis/OpenJarvis) — personal assistant framework under evaluation.
- [SearXNG](https://github.com/searxng/searxng) — self-hosted search; endpoint tested, model-driven search not fully qualified.
- [Model Context Protocol](https://modelcontextprotocol.io/) — controlled integration boundary.

Application permissions are not an operating-system sandbox. Separate model capabilities, tool permissions, service health and human authorization.
