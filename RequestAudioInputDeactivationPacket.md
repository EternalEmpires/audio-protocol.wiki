Sent by the server to request the deactivation of the audio input.
The client should stop sending audio data to the server.

| Field  | Type   | Description | Required | Example                     |
|--------|--------|-------------|----------|-----------------------------|
| reason | string | The reason  | True     | PLAYER, NPC, OTHER, TIMEOUT |