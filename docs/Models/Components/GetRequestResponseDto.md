# GetRequestResponseDto


## Fields

| Field                                                                     | Type                                                                      | Required                                                                  | Description                                                               |
| ------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| `Request`                                                                 | [RequestLogResponseDto](../../Models/Components/RequestLogResponseDto.md) | :heavy_check_mark:                                                        | Request details                                                           |
| `Traces`                                                                  | List<[TraceResponseDto](../../Models/Components/TraceResponseDto.md)>     | :heavy_check_mark:                                                        | Associated traces                                                         |
| `Redaction`                                                               | [RedactionNoteDto](../../Models/Components/RedactionNoteDto.md)           | :heavy_minus_sign:                                                        | Present when values were hidden or filtered.                              |