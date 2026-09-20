# Evolution API Production Operations Guide

Supporting operations reference for running **Evolution API v2** in self-hosted environments and integrating it with webhook-based applications.

This repository is intentionally secondary to my Applied AI engineering portfolio. Its purpose is to document production integration lessons around messaging transport, deployment and operational safety.

## Scope

The guide focuses on:

- self-hosted deployment
- instance configuration
- webhook integration
- message-event filtering
- media-message handling
- n8n integration
- Docker/VPS operations
- common failure modes
- monitoring considerations

## Reference architecture

```text
WhatsApp
   ↓
Evolution API
   ↓
Webhook
   ↓
Application / n8n
   ↓
Domain logic / AI services
   ↓
Database
```

Evolution API is treated as a **transport integration layer**. Product intelligence and business rules should remain outside the transport adapter whenever possible.

## Production principles

### Filter webhook events

A messaging integration should not process every transport event as an application message.

Filter for the event types required by the product and reject unexpected payloads early.

### Validate outbound messages

Before calling the messaging API, validate:

- destination
- message content
- expected payload shape
- application user identity when required

### Keep credentials outside workflows

API keys, instance credentials and private webhook headers should be injected through protected configuration rather than committed to source control.

### Separate transport from domain logic

A future migration from one messaging provider to another should not require rewriting the application's decision engine.

### Monitor the integration boundary

Useful operational signals include:

- webhook failure rate
- outbound API error rate
- response latency
- reconnect frequency
- message duplication
- media-processing failures

## Related repositories

For executable engineering patterns, see:

- [n8n-whatsapp-patterns](https://github.com/ggabriell07/n8n-whatsapp-patterns)
- [whatsapp-intent-router-patterns](https://github.com/ggabriell07/whatsapp-intent-router-patterns)
- [Flectos](https://github.com/ggabriell07/flectos)

## Security

Never publish:

- API tokens
- real instance credentials
- production webhook secrets
- user phone numbers
- private media URLs
- internal infrastructure addresses

## Portfolio role

This repository demonstrates operations and integration experience.

The primary Applied AI engineering portfolio is represented by the executable Flectos case study, intent-routing patterns and upcoming AI systems projects.
