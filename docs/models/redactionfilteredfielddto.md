# RedactionFilteredFieldDto


## Fields

| Field                                                         | Type                                                          | Required                                                      | Description                                                   | Example                                                       |
| ------------------------------------------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------- |
| `path`                                                        | *str*                                                         | :heavy_check_mark:                                            | Path of the value Filter replaced, from the root of the item. | payload.otp                                                   |
| `word`                                                        | *str*                                                         | :heavy_check_mark:                                            | The sensitive field entry the key matched.                    | otp                                                           |