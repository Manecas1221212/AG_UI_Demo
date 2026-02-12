# AG_UI_Demo
A personal exploration demo of the most recent agentic protocol AG-UI

## The Agent–User Interaction (AG-UI) Protocol
AG-UI is an open, lightweight, event-based protocol that standardizes how AI agents connect to user-facing applications.


AG-UI is designed to be the general-purpose, bi-directional connection between a user-facing application and any agentic backend.
Built for simplicity and flexibility, it standardizes how agent state, UI intents, and user interactions flow between your model/agent runtime and user-facing frontend applications—to allow application developers to ship reliable, debuggable, user‑friendly agentic features fast while focusing on application needs and avoiding complex ad-hoc wiring.


## Why Agentic Apps need AG-UI

Agentic applications break the simple request/response model that dominated frontend-backend development in the pre-agentic era: a client makes a request, the server returns data, the client renders it, and the interaction ends.

​
The requirements of user‑facing agents
While agents are just software, they exhibit characteristics that make them challenging to serve behind traditional REST/GraphQL APIs:
* Agents are long‑running and stream intermediate work—often across multi‑turn sessions.
* Agents are nondeterministic and can control application UI nondeterministically.
* Agents simultanously mix structured + unstructured IO (e.g. text & voice, alongside tool calls and state updates).
* Agents need user-interactive composition: e.g. they may call sub‑agents, often recursively.


AG-UI is an event-based protocol that enables dynamic communication between agentic frontends and backends. It builds on top of the foundational protocols of the web (HTTP, WebSockets) as an abstraction layer designed for the agentic age—bridging the gap between traditional client-server architectures and the dynamic, stateful nature of AI agents.

## Behind the scenes

What is happening in this repo (cloned from the langraph demo but tailored to Anthropic models) is that the agent now has got a state that can be changed directly from the UI, and the UI itself also reacts to any changes in agent state.
In theory the Agent would be able to write react code and create new components on the fly, in practice this is not happening...try the demo out and ask for it to create a line chart, it will say it cant because there is no line-chart tool, i.e., it is normal tool calling.