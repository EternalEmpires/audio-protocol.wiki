An audio chunk sent by the server to the client. The client should play the audio data as soon as possible.

| Field | Type   | Description               | Required | Example |
|-------|--------|---------------------------|----------|---------|
| id    | string | The id of the audio chunk | True     | 1       |
| data  | byte[] | The audio data            | True     | $data   |