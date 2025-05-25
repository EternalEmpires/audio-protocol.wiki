EternalEmpires uses [MessagePack](https://msgpack.org/) to serialize the packets.
When developing your own application you can use the following libraries to serialize and deserialize the packets:

- [MessagePack Java Implementation](https://github.com/msgpack/msgpack-java)
- [MessagePack Javascript Implementation](https://github.com/msgpack/msgpack-javascript)

Every packet is sent in a container with the following structure:

| Field | Type   | Description   | Required | Example |
|-------|--------|---------------|----------|---------|
| id    | byte   | The packet id | True     | 0x00    |
| data  | object | The packet    | True     | $packet |

The following packets are used by the audio system of EternalEmpires:

| Packet                                                                           | Description                                                                | Type        | Id   |
|----------------------------------------------------------------------------------|----------------------------------------------------------------------------|-------------|------|
| [ClientboundSessionDisconnectPacket](ClientboundSessionDisconnectPacket)         | Closes an audio session                                                    | Clientbound | 0x01 |
| [ClientboundPositionUpdatePacket](ClientboundPositionUpdatePacket)               | Synchronizes the player's location with the webplayer                      | Clientbound | 0x02 |
| [ClientboundAudioSourceCreationPacket](ClientboundAudioSourceCreationPacket)     | Creates a new audio source on the webplayer                                | Clientbound | 0x03 |
| [ClientboundAudioSourceDeletionPacket](ClientboundAudioSourceDeletionPacket)     | Deletes a audio source on the webplayer                                    | Clientbound | 0x04 |
| [ClientboundAudioSourceUpdatePacket](ClientboundAudioSourceUpdatePacket)         | Updates a audio source on the webplayer                                    | Clientbound | 0x05 |