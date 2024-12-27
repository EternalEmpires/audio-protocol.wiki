# Connecting

You can use the following URL's to connect to the audio system of EternalEmpires. Please note that each connection can
only be opened once, if a second attempt is made it will be rejected.

## Connecting to the Webplayer

`https://eternalempires.net/audio?code={CODE}`

| Parameter | Description                                        | Required |
|-----------|----------------------------------------------------|----------|
| code      | The code that was provided by the minecraft server | True     |

## Connecting to the Audio Session

`wss://audio.eternalempires.ovh?code={CODE}&secret={SECRET}`

| Parameter | Description                                              | Required |
|-----------|----------------------------------------------------------|----------|
| code      | The code that was provided by the minecraft server       | True     |
| secret    | An with the public key encrypted random generated secret | True     |

# Packets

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
| [ClientboundSessionAuthenticationPacket](ClientboundSessionAuthenticationPacket) | Authenticates the connection                                               | Clientbound | 0x00 |
| [ClientboundSessionDisconnectPacket](ClientboundSessionDisconnectPacket)         | Closes an audio session                                                    | Clientbound | 0x01 |
| [ClientboundUpdatePositionPacket](ClientboundUpdatePositionPacket)               | Synchronizes the player's location with the webplayer                      | Clientbound | 0x02 |
| [ClientboundAudioSourceCreationPacket](ClientboundAudioSourceCreationPacket)     | Creates a new audio source on the webplayer                                | Clientbound | 0x03 |
| [ClientboundAudioSourceDeletionPacket](ClientboundAudioSourceDeletionPacket)     | Deletes a audio source on the webplayer                                    | Clientbound | 0x04 |
| [ClientboundAudioSourceUpdatePacket](ClientboundAudioSourceUpdatePacket)         | Updates a audio source on the webplayer                                    | Clientbound | 0x05 |
| [ClientboundUpdateAudioInputStatePacket](ClientboundUpdateAudioInputStatePacket) | Sets the state whether the webplayer should send audio input to the server | Clientbound | 0x06 |
| [ClientboundAudioChunkPacket](ClientboundAudioChunkPacket)                       | Sends audio data to the webplayer                                          | Clientbound | 0x07 |
| [ServerboundAudioInputPacket](ServerboundAudioInputPacket)                       | Sends audio input to the audio server                                      | Serverbound | 0x00 |