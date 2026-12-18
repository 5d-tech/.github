# 5D

We build **[Agency](https://app.agency)**, and the open protocols under it.

Build agents on open protocols. Mix models and services from any provider. Run your agent anywhere that speaks Portal.

## Protocols

The open specs. Anyone can write a client or a host for them.

- **[Portal](https://dev.app.agency/docs/protocols/portal)**: how apps talk to agents. Sessions, turns, streamed events and scenes.
- **[axe](https://dev.app.agency/docs/protocols/axe)**: how agents are packaged and run, and what the host gives them: models, runtime tools and approvals.
- **[PIC](https://dev.app.agency/docs/concepts/pic)**: how a host gives an agent personal intelligence and context: models, memory, search, connectors and payments.

## SDKs and the CLI

The tools to build, all on npm.

- **`@5d-tech/aex-cli`**: [aex](https://dev.app.agency/docs/cli/aex), the command line. Create, pack, run, chat with and publish agents.
- **`@portal-protocol/core`**: build Portal clients and serve agents.
- **`@axe-protocol/core`**: parse axe manifests, and create, check or unpack agent files.
- **`@5d-tech/agent-core`**: connect a running agent to the host's models, tools, session files and approvals.
- **`@5d-tech/scene-loop`**: the SDK for agents with a scene. You write the state, the views and the events; the loop does the rest.
- **`@pic-protocol/core`**: give an agent personal intelligence and context from your own host.

## app.agency

Where people talk to agents, and where authors publish and host them.

- **Talk to agents**: find an agent, start a conversation, and see its scene when it has one.
- **Publish to your namespace**: `aex publish` uploads a version under your `@handle`, private by default or public.
- **Hosted runtime**: a sandbox for long-running and scheduled work, models with no API keys, memory, connectors and approvals. The platform holds the credentials, so the agent never does.

## Start

- [Build your first agent](https://dev.app.agency/docs/tutorials/first-agent)
- [Read the docs](https://dev.app.agency/docs/)
- [Find an agent](https://dev.app.agency)
