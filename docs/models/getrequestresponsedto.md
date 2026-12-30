# GetRequestResponseDto


## Fields

| Field                                                              | Type                                                               | Required                                                           | Description                                                        |
| ------------------------------------------------------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------ |
| `request`                                                          | [models.RequestLogResponseDto](../models/requestlogresponsedto.md) | :heavy_check_mark:                                                 | Request details                                                    |
| `traces`                                                           | List[[models.TraceResponseDto](../models/traceresponsedto.md)]     | :heavy_check_mark:                                                 | Associated traces                                                  |
| `redaction`                                                        | [Optional[models.RedactionNoteDto]](../models/redactionnotedto.md) | :heavy_minus_sign:                                                 | Present when values were hidden or filtered.                       |