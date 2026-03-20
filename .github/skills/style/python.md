# Skill: Python code style
**Category**: style | **Severity**: recommended | **Owner**: platform-team

---

## Rule

Black formatter (line length 100). Type hints on all public functions.
Structured logging via `google-cloud-logging`. Config via Pydantic Settings.

## Formatter: Black

```bash
black --line-length 100 .
```

All Python files are formatted with Black in CI. Do not argue with Black's output.

## Type hints — all public functions

```python
# Good
def publish_message(topic: str, payload: dict[str, str]) -> str:
    ...

def get_user(user_id: str) -> dict[str, str] | None:
    ...

# Bad
def publish_message(topic, payload):
    ...
```

## Structured logging — never use print()

```python
import google.cloud.logging
import logging

# Module-level setup — do this once per service entry point
_logging_client = google.cloud.logging.Client()
_logging_client.setup_logging()
logger = logging.getLogger(__name__)

# Use standard logging — it routes automatically to Cloud Logging
logger.info(
    "Processing order",
    extra={"json_fields": {"order_id": order_id, "user_id": user_id}},
)
logger.error(
    "Payment failed",
    extra={"json_fields": {"error": str(e), "order_id": order_id}},
    exc_info=True,
)

# NEVER
print(f"Processing order {order_id}")   # not queryable in Cloud Logging
```

## Config via Pydantic Settings

```python
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    project_id: str
    region: str = "europe-west1"
    db_connection_name: str
    min_instances: int = 1

    model_config = {"env_file": ".env", "env_file_encoding": "utf-8"}

settings = Settings()

# Then use settings.project_id everywhere — never os.environ["PROJECT_ID"]
```

## Error handling

```python
# Catch specific exceptions
try:
    result = pubsub_client.publish(topic_path, data=payload)
except google.api_core.exceptions.GoogleAPIError as e:
    logger.error("Pub/Sub publish failed", extra={"json_fields": {"error": str(e)}})
    raise OrderPublishError(f"Failed to publish order event: {order_id}") from e

# Never bare except
try:
    ...
except:        # NEVER — swallows KeyboardInterrupt, SystemExit, etc.
    pass
```
