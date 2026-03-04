# Solution Architect Plugin for Claude Code

Full architecture pipeline for production-grade SaaS: from business requirements to scaffolded, multi-cloud codebases. Generates a `SolutionArchitect-Suite/` folder with ADRs, system diagrams, API contracts, data models, and project scaffolding.

## Features

- Architecture Decision Records (ADRs)
- C4 system diagrams (Mermaid)
- Tech stack selection with rationale
- OpenAPI 3.1, gRPC, and AsyncAPI contract generation
- Database schema design with migrations
- Production-ready project scaffolding
- AWS, GCP, and Azure patterns

## Installation

### Via Marketplace
```
/plugin marketplace add nagisanzenin/nagisanzenin-plugins
/plugin install solution-architect@nagisanzenin
```

### Load Directly
```
claude --plugin-dir /path/to/solution-architect-plugin
```

## Usage

Trigger with phrases like:
- "Design the architecture for my SaaS"
- "Architect a microservices platform"
- "Create system design for this project"
- "Plan the tech stack"

The skill runs a 6-phase pipeline: Discovery → Architecture Design → Tech Stack → API Contracts → Data Models → Scaffolding

## License

MIT
