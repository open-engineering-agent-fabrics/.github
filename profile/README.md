# Open Engineering Agent Fabrics

<p align="center">
  <img src="hero-banner.png" alt="Open Engineering Agent Fabrics">
</p>

# Open Engineering Agent Fabrics

**Open Engineering Agent Fabrics** defines the open conventions, protocols, and reference architecture for connecting autonomous AI agents into interoperable, event-driven systems.

Rather than defining individual agents or AI runtimes, Agent Fabrics define **how autonomous agents discover one another, exchange events, coordinate work, share context, and govern interactions**.

The goal is to make independently developed agents behave as a coherent engineering system while remaining vendor-neutral and implementation-independent.

---

## Vision

Modern engineering systems are increasingly composed of autonomous agents.

A voice agent understands speech.

A robot agent controls hardware.

A story agent manages narrative state.

A runner agent orchestrates workflows.

A documentation agent produces reports.

Individually these agents are useful.

Together they become significantly more powerful—but only when they can communicate through a common fabric.

Open Engineering Agent Fabrics provides that common foundation.

---

## What is an Agent Fabric?

An **Agent Fabric** is the connective layer between autonomous agents.

It standardizes:

- Agent discovery
- Agent identity
- Capability advertisement
- Event transport
- Context propagation
- State synchronization
- Coordination
- Delegation
- Memory integration
- Observability
- Governance
- Security

An Agent Fabric is **not** an AI model, message broker, or runtime.

Instead, it defines how those technologies work together.

---

## Architecture

```text
                Agent Fabric
                      │
     ┌────────────────┼────────────────┐
     │                │                │
 Discovery       Messaging        Governance
     │                │                │
 Coordination      Memory      Observability
     │                │                │
     └────────────────┼────────────────┘
                      │
                  Autonomous Agents
```

---

## Position within Open Engineering

```text
Elements
    │
Stories
    │
Characters
    │
Applications
    │
────────────────────────────────────
        Agent Fabric
────────────────────────────────────
    │
Runtimes
    │
Operating Systems
    │
Execution Platforms
```

Agent Fabrics complement runtimes by providing the communication and coordination layer between independently executing components.

---

## Example: PixStars

A conversational runtime such as Hermes can remain responsible for:

- Wake word detection
- Speech recognition
- Natural dialogue
- Personality

When a user says:

> "Blink your LED."

Hermes publishes:

```json
{
  "intent": "blink_led"
}
```

An Agent Fabric routes the event.

A runtime-specific agent (for example an EMQX Agent) determines:

- which lamp
- animation
- LED color
- duration
- priority
- current state

before publishing:

```json
{
  "action": "blink",
  "color": "blue",
  "count": 3
}
```

Hardware runtimes simply execute the requested action.

---

## Design Principles

Open Engineering Agent Fabrics are:

- Open
- Vendor-neutral
- Event-driven
- Runtime-independent
- Composable
- Observable
- Secure
- Extensible
- Distributed
- AI-native

---

## Reference Implementations

The specification intentionally remains independent from implementations.

Possible implementations include:

- EMQX Agents
- Hermes-based agents
- MQTT-based fabrics
- NATS
- Kafka
- Future event-driven agent platforms

---

## Repository Structure

```text
source/
├── fabric.yaml
├── discovery/
├── messaging/
├── coordination/
├── governance/
├── memory/
├── security/
├── telemetry/
├── schemas/
├── examples/
└── reference/
```

---

## Relationship to Other Open Engineering Organizations

- **Open Engineering Elements** defines reusable engineering building blocks.
- **Open Engineering Stories** defines behavior and interactions.
- **Open Engineering Characters** defines reusable autonomous actors.
- **Open Engineering Applications** composes engineering solutions.
- **Open Engineering Runtimes** execute applications.
- **Open Engineering Agent Fabrics** connects autonomous agents into interoperable systems.
- **Open Engineering Operating Systems** manages lifecycle, orchestration, and platform services.
- **Open Engineering Execution Platforms** deploy complete engineering environments.

---

## Mission

> Build an open, interoperable, event-driven foundation that enables autonomous engineering agents to discover, communicate, coordinate, and evolve—independent of any specific runtime, messaging technology, or AI framework.
