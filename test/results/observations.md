# A2A Communication Observations

## A2A Messages Exchanged

### 1. Agent Discovery Request (Travel Assistant -> Registry Stub)

The Travel Assistant sent a semantic search request to the registry:
```
POST http://127.0.0.1:7860/api/agents/discover/semantic?query=book+flights&max_results=5
```

The registry returned the Flight Booking Agent information:
```json
{
  "query": "book flights",
  "agents": [
    {
      "name": "Flight Booking Agent",
      "description": "Flight booking and reservation management agent",
      "path": "/flight-booking-agent",
      "url": "http://127.0.0.1:9002",
      "skills": ["check_availability", "reserve_flight", "confirm_booking", "process_payment", "manage_reservation"],
      "relevance_score": 0.95
    }
  ]
}
```

### 2. Agent Card Retrieval (Travel Assistant -> Flight Booking Agent)

Before sending a message, the Travel Assistant fetched the Flight Booking Agent's agent card:
```
GET http://127.0.0.1:9002/.well-known/agent-card.json
```

This returned the full agent card with capabilities, skills, protocol version, and supported input/output modes.

### 3. A2A Message (Travel Assistant -> Flight Booking Agent)

The Travel Assistant sent a JSON-RPC 2.0 message via A2A protocol:
```json
{
  "jsonrpc": "2.0",
  "id": "request-abc123",
  "method": "message/send",
  "params": {
    "message": {
      "role": "user",
      "parts": [{"kind": "text", "text": "Book flight ID 1 for John Smith with email john@test.com"}],
      "messageId": "msg-def456"
    }
  }
}
```

The Flight Booking Agent processed this using its tools (check_availability, reserve_flight, confirm_booking) and returned a response with the booking confirmation.

## How Discovery Worked

1. The Travel Assistant realized it needed booking capability (it only has search/planning tools)
2. It called `discover_remote_agents("agent that can book flights")`
3. This sent an HTTP POST to the Registry Stub's semantic search endpoint
4. The registry returned the Flight Booking Agent with its URL and skills
5. The Travel Assistant cached this agent for future use
6. It then called `invoke_remote_agent("/flight-booking-agent", "Book flight...")` to delegate

## Agent Card Information

The agent card at `/.well-known/agent-card.json` contained:
- **name**: Human-readable name for identification
- **description**: What the agent does (used by the LLM to decide whether to use it)
- **url**: The endpoint where A2A messages should be sent
- **protocolVersion**: "0.3.0" -- ensures compatible communication
- **preferredTransport**: "JSONRPC" -- the message format
- **skills**: List of tools/capabilities with descriptions
- **capabilities**: Whether streaming is supported

This is analogous to a "business card" -- it tells another agent everything it needs to know to start a conversation.

## Benefits and Limitations

### Benefits
- **Standard protocol**: Any agent framework can implement A2A, enabling cross-framework communication
- **Dynamic discovery**: Agents find each other at runtime, not hardcoded at build time
- **Self-describing**: Agent cards mean no external documentation needed to integrate
- **Loose coupling**: Adding a new agent only requires registering it, not modifying existing agents

### Limitations
- **Single point of failure**: The registry is a critical dependency -- if it goes down, discovery stops
- **Latency overhead**: Discovery + agent card fetch + A2A message adds network round trips
- **Stub vs production**: Our stub always returns the same agent. A real registry needs semantic search, ranking, and filtering
- **No streaming in this lab**: We used non-streaming A2A. Production systems would benefit from streaming for long-running tasks
- **Trust model**: In production, agent cards would need authentication credentials and trust verification
