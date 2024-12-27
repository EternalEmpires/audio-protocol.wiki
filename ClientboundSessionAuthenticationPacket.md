Sent by the server when a connection is established.
Before this packet isn't sent and the test isn't passed, the client should not handle any other packets.

| Field | Type   | Description                                     | Required | Example                        |
|-------|--------|-------------------------------------------------|----------|--------------------------------|
| test  | string | The decoded test string to proof the connection | Yes      | 858593342138664011663863216504 |
