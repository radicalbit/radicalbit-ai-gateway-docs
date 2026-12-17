# A2A Proxy

:::info
*This feature is under development.*
:::

The Radicalbit AI Gateway can sit between your agents as an **Agent2Agent (A2A)** proxy and registry. You declare the A2A agents once, expose them on a route, and every agent-to-agent call then goes through the gateway: one endpoint per agent, one API key per caller, and every call visible in Observability.

| Capability | Description |
|------------|-------------|
| A2A proxy | Each agent of a route gets a JSON-RPC endpoint on the gateway. Requests and responses pass through unchanged, streams included |
| Agent catalog | One call lists the route's agents and their cards, filtered by tag, skill or name |
| Agent cards | Cards point at the gateway and ask callers for a gateway API key |
| Credential isolation | Callers use a gateway API key. The agents' own credentials stay in the gateway configuration, from `!secret` |
| Hop limit | Stops loops between agents: a chain of calls through a route is refused past `a2a_max_hops` |
| Rate limiting | The route's `rate_limiting` applies to A2A calls: each call counts as one request |
| Task tracking | The gateway records every task it sees, the credential that created it and the states it goes through |

The gateway speaks **A2A 1.0** over the **JSON-RPC** binding.

---

## Configuration

Declare the agents once under the top-level `a2a_agents`, then reference them from the routes that expose them.

```yaml
a2a_agents:
  - agent_id: order-desk
    url: http://order-desk:9202
  - agent_id: refunds
    url: http://refunds:9203
    timeout: 120
    headers:
      Authorization: !secret REFUNDS_AGENT_TOKEN

routes:
  agents:
    a2a_agents:
      - order-desk
      - refunds
    a2a_max_hops: 4
    rate_limiting:
      max_requests: 100
      window_size: 1 minute
```

### Agent Fields

| Field | Required | Default | Description |
|-------|----------|---------|-------------|
| `agent_id` | Yes | – | Unique id of the agent, case-insensitively. It is part of the agent's URL on the gateway, so it cannot contain spaces or `/` |
| `url` | Yes | – | The agent's JSON-RPC endpoint |
| `card_path` | No | `/.well-known/agent-card.json` | Where the agent serves its card, relative to `url` |
| `timeout` | No | `300` | Seconds the gateway waits for the agent |
| `headers` | No | – | Headers the gateway sends to the agent on every call. Store sensitive values with `!secret` |

### Route Fields

| Field | Required | Default | Description |
|-------|----------|---------|-------------|
| `a2a_agents` | No | – | The agents the route exposes, by `agent_id`. Each must be declared under the top-level `a2a_agents` |
| `a2a_max_hops` | No | `3` | The longest chain of agent-to-agent calls the route accepts. See [Hop Limit](#hop-limit) |

A route can expose agents only, as in the example above, or agents next to its models.

---

## Calling the Agents

Every endpoint lives under the route, at `/{project}/{route}/a2a`, and takes the same API key as the chat endpoints. The key must be associated with the route.

| Endpoint | Description |
|----------|-------------|
| `GET /{project}/{route}/a2a/agents` | The route's agents and their cards |
| `GET /{project}/{route}/a2a/agents/{agent_id}/.well-known/agent-card.json` | One agent's card. Public: it needs no API key |
| `POST /{project}/{route}/a2a/agents/{agent_id}` | The agent's JSON-RPC endpoint |
| `GET /{project}/{route}/a2a/tasks` | The tasks the calling credential created on the route |

### Discover the Agents

The catalog lists the route's agents, each with the URL of its card and the card itself:

```bash
curl "http://localhost:9000/project-name/agents/a2a/agents?skill=refund" \
  -H "Authorization: Bearer key"
```

```json
{
  "agents": [
    {
      "name": "refunds",
      "card_url": "http://localhost:9000/project-name/agents/a2a/agents/refunds/.well-known/agent-card.json",
      "card": { "name": "Refunds", "skills": [ ... ] }
    }
  ],
  "unreachable": []
}
```

Three optional filters narrow the list down:

- `name`: the agent's `agent_id`.
- `tag`: one of the tags of the agent's skills.
- `skill`: text found in the id, name or description of one of the agent's skills, ignoring case.

An agent whose card cannot be read is listed in `unreachable` instead.

### Agent Cards

The gateway serves each agent's own card, with three changes, so that a client reading it talks to the agent only through the gateway:

- Its URLs point at the agent's endpoint on the gateway.
- It asks for the gateway API key as a bearer token, in place of the agent's own security schemes.
- It lists only the JSON-RPC interfaces, the binding the gateway proxies. Card signatures are removed, as the rewritten card no longer matches them.

The card endpoint needs no API key, as A2A cards are public: an agent can discover a peer before it holds a key for it. Any A2A client can start from the card, for example with the A2A Python SDK:

```python
import httpx
from a2a.client import A2ACardResolver, ClientConfig, ClientFactory

AGENT_URL = "http://localhost:9000/project-name/agents/a2a/agents/refunds"

async with httpx.AsyncClient(headers={"Authorization": "Bearer key"}) as http:
    card = await A2ACardResolver(http, AGENT_URL).get_agent_card()
    client = ClientFactory(ClientConfig(httpx_client=http)).create(card)
    # client.send_message(...) now goes through the gateway
```

### Send a Message

The agent's JSON-RPC endpoint takes every A2A method: `SendMessage`, `SendStreamingMessage`, `GetTask`, `ListTasks`, `CancelTask`, `SubscribeToTask` and the push notification methods. The gateway passes the request and the response through unchanged:

```bash
curl http://localhost:9000/project-name/agents/a2a/agents/refunds \
  -H "Authorization: Bearer key" \
  -H "A2A-Version: 1.0" \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "SendMessage",
    "params": {
      "message": {
        "messageId": "6d0f6a39-6f4e-4b0f-9d0e-3b1c8a2f4e51",
        "role": "ROLE_USER",
        "parts": [{ "text": "Refund order FH-2041: the lamp arrived broken." }]
      }
    }
  }'
```

`SendStreamingMessage` and `SubscribeToTask` answer with a stream of server-sent events, which the gateway relays as each event arrives.

The gateway forwards the `A2A-Version`, `A2A-Extensions`, `Content-Type` and `Accept` headers, then adds the agent's `headers` from the configuration. Your API key is never forwarded to the agent.

When the gateway refuses a call (a missing or invalid key, a key not associated with the route, a rate limit, the hop limit), it answers the way A2A clients expect from a JSON-RPC endpoint: a JSON-RPC error with HTTP status `200` and the request's `id`.

### List Your Tasks

`GET /{project}/{route}/a2a/tasks` returns the tasks the calling credential created on the route, with their agent, state and hop count.

:::note
Tasks are not isolated per credential. Any key associated with the route can reach any task of the route's agents, for example with `GetTask`. The gateway records which credential created each task.
:::

---

## Hop Limit

Two agents that each delegate to the other can loop forever. The gateway counts the hops of a chain of calls with the `X-RB-A2A-Hops` header:

1. A call without the header is hop 1.
2. The gateway sends the agent the call's hop number in `X-RB-A2A-Hops`.
3. When that agent calls another agent through the gateway, it passes the header on. The gateway adds one.
4. A call past the route's `a2a_max_hops` is refused with a JSON-RPC error, and never reaches the agent.

```mermaid
sequenceDiagram
    participant App
    participant Gateway
    participant Coordinator
    participant Writer
    App->>Gateway: SendMessage (no header)
    Gateway->>Coordinator: X-RB-A2A-Hops: 1
    Coordinator->>Gateway: SendMessage, X-RB-A2A-Hops: 1
    Gateway->>Writer: X-RB-A2A-Hops: 2
    Writer->>Gateway: SendMessage, X-RB-A2A-Hops: 2
    Note over Gateway: hop 3 > a2a_max_hops: 2
    Gateway-->>Writer: JSON-RPC error: hop limit exceeded
```

:::warning
The hop limit relies on the agents: each must pass `X-RB-A2A-Hops` on to the calls it makes on behalf of a request. An agent that drops it starts a new chain at hop 1.
:::

---

## Observability

A2A calls show up next to the rest of the gateway's traffic:

- **Observability**: every call is a request of type **A2A**, with its agent, its method and, for a refused call, the reason. The **A2A Tasks** tab lists the tasks, with their state and the credential that created them. A task's detail shows its journey through the states, the time it spent waiting for input and the calls that named it. The calls the gateway refused before any task existed are listed under the **Refused (no task)** state.
- **Routes**: the routes table shows each route's agents, and the route's configuration lists them with their cards and hop limit.
- **Usage**: A2A invocations per agent, group or credential, and per credential usage.

To see the cost of a task, tag the LLM calls the agents make for it with `a2a_task_id=<task id>`, using [tags](../tags.md). The task's detail then adds up their tokens and cost.

The gateway sees only the state changes that go through it: all of them for streams, as often as the client polls for `GetTask`, none for push notifications the agent sends to the client directly.
