# Skill: Python naming conventions
**Category**: naming | **Severity**: recommended | **Owner**: platform-team

---

## Rule

Follow PEP 8 throughout, with GCP SDK conventions for client instances.

## Quick reference

| Element | Convention | Example |
|---|---|---|
| Module / file | `snake_case` | `order_processor.py` |
| Function / method | `snake_case` verb | `publish_message()` |
| Class | `PascalCase` | `OrderProcessor` |
| Constant | `UPPER_SNAKE_CASE` | `MAX_RETRIES = 3` |
| Private helper | `_underscore` prefix | `_build_request()` |
| GCP client instance | suffix `_client` | `pubsub_client` |
| Boolean variable | `is_` or `has_` prefix | `is_retryable` |

## Example

```python
MAX_RETRIES = 3
DEFAULT_REGION = "europe-west1"

# GCP clients — always suffixed _client
pubsub_client  = pubsub_v1.PublisherClient()
storage_client = storage.Client()

class OrderProcessor:
    """Processes incoming orders and publishes events."""

    def publish_order_event(self, order_id: str, payload: dict) -> str:
        """Publish an order-created event to Pub/Sub."""
        topic_path = self._build_topic_path(order_id)
        return pubsub_client.publish(topic_path, data=json.dumps(payload).encode())

    def _build_topic_path(self, order_id: str) -> str:
        """Private helper — prefix with underscore."""
        ...
```
