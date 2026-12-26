# AuthMethod

Twilio: `apiKey` authenticates with `apiKey` (API Key SID) and `secretKey` (API Key Secret) on behalf of `accountSid`. When omitted, `token` (Auth Token) is used. Amazon SES: `smtp` sends through SES SMTP with `user` and `password` (SMTP credentials) at `host`, or at the region's SES SMTP endpoint. When omitted, `apiKey` and `secretKey` (IAM access key) are used.

## Example Usage

```python
from novu_py.models import AuthMethod

value = AuthMethod.API_KEY
```


## Values

| Name      | Value     |
| --------- | --------- |
| `API_KEY` | apiKey    |
| `SMTP`    | smtp      |