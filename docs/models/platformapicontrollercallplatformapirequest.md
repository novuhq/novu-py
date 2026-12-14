# PlatformAPIControllerCallPlatformAPIRequest


## Fields

| Field                                                                        | Type                                                                         | Required                                                                     | Description                                                                  |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `identifier`                                                                 | *str*                                                                        | :heavy_check_mark:                                                           | Agent identifier.                                                            |
| `integration_identifier`                                                     | *str*                                                                        | :heavy_check_mark:                                                           | Integration identifier.                                                      |
| `idempotency_key`                                                            | *Optional[str]*                                                              | :heavy_minus_sign:                                                           | A header for idempotency purposes                                            |
| `platform_api_proxy_request_dto`                                             | [models.PlatformAPIProxyRequestDto](../models/platformapiproxyrequestdto.md) | :heavy_check_mark:                                                           | N/A                                                                          |