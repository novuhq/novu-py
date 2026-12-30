# Endpoint

Endpoint data specific to the channel type. Secret fields (a PagerDuty routing key, an Opsgenie API key, a Grafana OnCall url and auth token, a tool webhook url and header values) are returned in full to a secret key. Dashboard members who can manage integrations get them masked to their first and last characters; other members, OAuth apps and keyless environments get a run of "•" alone. Send a masked value back on update to keep the stored secret; with a new url, send header values and the auth token again in full.


## Supported Types

### `models.SlackChannelEndpointDto`

```python
value: models.SlackChannelEndpointDto = /* values here */
```

### `models.SlackUserEndpointDto`

```python
value: models.SlackUserEndpointDto = /* values here */
```

### `models.WebhookEndpointDto`

```python
value: models.WebhookEndpointDto = /* values here */
```

### `models.PhoneEndpointDto`

```python
value: models.PhoneEndpointDto = /* values here */
```

### `models.MsTeamsChannelEndpointDto`

```python
value: models.MsTeamsChannelEndpointDto = /* values here */
```

### `models.MsTeamsUserEndpointDto`

```python
value: models.MsTeamsUserEndpointDto = /* values here */
```

### `models.TelegramChatEndpointDto`

```python
value: models.TelegramChatEndpointDto = /* values here */
```

### `models.WebexRoomEndpointDto`

```python
value: models.WebexRoomEndpointDto = /* values here */
```

### `models.WebexPersonEndpointDto`

```python
value: models.WebexPersonEndpointDto = /* values here */
```

### `models.LineUserEndpointDto`

```python
value: models.LineUserEndpointDto = /* values here */
```

### `models.PagerDutyServiceEndpointDto`

```python
value: models.PagerDutyServiceEndpointDto = /* values here */
```

### `models.OpsgenieIntegrationEndpointDto`

```python
value: models.OpsgenieIntegrationEndpointDto = /* values here */
```

### `models.GrafanaOnCallIntegrationEndpointDto`

```python
value: models.GrafanaOnCallIntegrationEndpointDto = /* values here */
```

### `models.ToolWebhookEndpointDto`

```python
value: models.ToolWebhookEndpointDto = /* values here */
```

