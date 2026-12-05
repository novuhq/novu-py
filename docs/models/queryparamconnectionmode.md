# QueryParamConnectionMode

Filter by connection owner. `subscriber` returns only subscriber-owned connections (only that subscriber's when `subscriberId` is set). `shared` returns only shared (workspace-level) connections. When omitted, returns all connections, or only the subscriber's own when `subscriberId` is set.

## Example Usage

```python
from novu_py.models import QueryParamConnectionMode

value = QueryParamConnectionMode.SUBSCRIBER
```


## Values

| Name         | Value        |
| ------------ | ------------ |
| `SUBSCRIBER` | subscriber   |
| `SHARED`     | shared       |