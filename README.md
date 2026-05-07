# Gemma Agent Handbook

A practical, shareable handbook for building hybrid edge-cloud agents with the Gemma model family.

This repository is written for engineers who want to understand:

- what Gemma natively supports for agentic workflows,
- how to design prompts and tool schemas,
- how to prepare SFT / preference / RL data,
- and how to structure a production-oriented edge-cloud agent architecture.

The goal is to keep the material general and reusable, without tying it to one specific product.

## Who This Is For

- engineers exploring Gemma for agent systems,
- teams designing edge-cloud assistants,
- builders working on tool use, RAG, GUI automation, or device actions,
- and anyone who wants a more system-level view than isolated prompt snippets.

## What Is Included

### 1. Research overview

[docs/01-research-overview.md](docs/01-research-overview.md)

Covers:

- the Gemma family through an agent lens,
- native model capabilities vs runtime responsibilities,
- official guidance on function calling, thinking, vision, prompting,
- and how Google’s official material points to tuning and post-training.

### 2. Prompt and data playbook

[docs/02-prompt-and-data-playbook.md](docs/02-prompt-and-data-playbook.md)

Covers:

- reusable system prompt templates,
- tool schema design rules,
- SFT / preference / RL data templates,
- evaluation buckets and metrics,
- and a practical iteration flow.

### 3. Architecture blueprint

[docs/03-architecture-blueprint.md](docs/03-architecture-blueprint.md)

Covers:

- edge-cloud system decomposition,
- model responsibility split,
- retrieval and memory layers,
- guardrails, approval, and permissions,
- task state machines,
- and deployment / evolution paths.

## Suggested Reading Order

1. Start with the research overview.
2. Move to the prompt and data playbook.
3. Finish with the architecture blueprint.

## Notes

- The material is intentionally general so it can be shared publicly.
- It is based primarily on official Google / Gemma docs, blog posts, and Gemma Cookbook materials.
- Where engineering guidance goes beyond explicit official wording, that is called out as practical recommendation rather than platform guarantee.

## License

MIT

