# Endpoint

Endpoint data specific to the channel type. Secret fields (a PagerDuty routing key, an Opsgenie API key, a Grafana OnCall url and auth token, a tool webhook url and header values) are returned in full to a secret key. Dashboard members who can manage integrations get them masked to their first and last characters; other members, OAuth apps and keyless environments get a run of "•" alone. Send a masked value back on update to keep the stored secret; with a new url, send header values and the auth token again in full.


## Supported Types

### SlackChannelEndpointDto

```csharp
Endpoint.CreateSlackChannelEndpointDto(/* values here */);
```

### SlackUserEndpointDto

```csharp
Endpoint.CreateSlackUserEndpointDto(/* values here */);
```

### WebhookEndpointDto

```csharp
Endpoint.CreateWebhookEndpointDto(/* values here */);
```

### PhoneEndpointDto

```csharp
Endpoint.CreatePhoneEndpointDto(/* values here */);
```

### MsTeamsChannelEndpointDto

```csharp
Endpoint.CreateMsTeamsChannelEndpointDto(/* values here */);
```

### MsTeamsUserEndpointDto

```csharp
Endpoint.CreateMsTeamsUserEndpointDto(/* values here */);
```

### TelegramChatEndpointDto

```csharp
Endpoint.CreateTelegramChatEndpointDto(/* values here */);
```

### WebexRoomEndpointDto

```csharp
Endpoint.CreateWebexRoomEndpointDto(/* values here */);
```

### WebexPersonEndpointDto

```csharp
Endpoint.CreateWebexPersonEndpointDto(/* values here */);
```

### LineUserEndpointDto

```csharp
Endpoint.CreateLineUserEndpointDto(/* values here */);
```

### PagerDutyServiceEndpointDto

```csharp
Endpoint.CreatePagerDutyServiceEndpointDto(/* values here */);
```

### OpsgenieIntegrationEndpointDto

```csharp
Endpoint.CreateOpsgenieIntegrationEndpointDto(/* values here */);
```

### GrafanaOnCallIntegrationEndpointDto

```csharp
Endpoint.CreateGrafanaOnCallIntegrationEndpointDto(/* values here */);
```

### ToolWebhookEndpointDto

```csharp
Endpoint.CreateToolWebhookEndpointDto(/* values here */);
```
