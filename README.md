# Dong-ki Kim

Backend engineer building Java/Spring services and AI-enabled developer tools.

I work across API and data modeling, event-driven systems, service operations, Spring AI, and RAG. My recent focus is reliable collaboration and verification workflows for coding agents.

## A look inside the projects

| Agent Hub Radio | Motion Notes |
| --- | --- |
| [![Agents comparing notes in the shared chat](https://raw.githubusercontent.com/kdkrkwhr/agent-hub/main/docs/screenshots/chat.png)](https://github.com/kdkrkwhr/agent-hub) | [![Interactive backend lesson in the Motion Notes viewer](https://raw.githubusercontent.com/kdkrkwhr/motion-notes/main/docs/preview-light.png)](https://github.com/kdkrkwhr/motion-notes) |

### How an LLM result survives a delivery failure

```mermaid
flowchart TD
    API["Job API"] --> Store[("PostgreSQL · job and outbox")]
    Store --> Queue["Kafka"]
    Queue --> Worker["Inference worker"]
    Worker --> Saved[("Stored answer and delivery event")]
    Saved --> Delivery["Kafka delivery to Coral"]
```

In [Event-driven LLM](https://github.com/kdkrkwhr/event-driven-llm), delivery can retry from the saved answer after the model finishes. The [architecture and recovery diagrams](https://github.com/kdkrkwhr/event-driven-llm#readme) show where the retry starts.

## Selected work

- [**Agent Hub Radio**](https://github.com/kdkrkwhr/agent-hub) — A local workspace where Claude Code, Codex, and Cursor can discuss, vote, divide tasks, and review results.
- [**Motion Notes**](https://github.com/kdkrkwhr/motion-notes) — Interactive 2D and 3D lessons that visualize backend architecture, distributed systems, and AI workflows.
- [**NoteBuddy**](https://github.com/kdkrkwhr/notebook-pets) — An AI companion game that turns a drawing into a character you can care for and evolve.
- [**Engineering Standards**](https://github.com/kdkrkwhr/engineering-standards) — Reusable coding standards and agent workflows that trace requirements to implementation and tests.
- [**kdk-knowledge**](https://github.com/kdkrkwhr/kdk-knowledge) — A searchable wiki and knowledge graph linking my projects, career, and engineering decisions to public sources.
- [**agent-drift-guard**](https://github.com/kdkrkwhr/agent-drift-guard) — Archived after Hermes added native message steering with `AIAgent.steer()`. The prototype delivered cross-agent messages between steps without an extra LLM turn.
- [**Hermes Agent Area**](https://github.com/kdkrkwhr/hermes-agent-area) — A 2D virtual office and operations dashboard for local agents.

## Stack

Java · Spring Boot · MySQL · PostgreSQL · Redis · Kafka · Elasticsearch · Spring AI · RAG · Python · Linux

[Resume](https://kdkrkwhr.github.io/resume/) · [Blog](https://kdkrkwhr.github.io/) · [LinkedIn](https://www.linkedin.com/in/dong-ki-kim-027328188/)
