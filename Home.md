Welcome to the audio-protocol wiki!

# Packets

| Packet                                                                              | Description                                                                | Type        | Id   |
|-------------------------------------------------------------------------------------|----------------------------------------------------------------------------|-------------|------|
| [ClientboundSessionAuthenticationPacket](ClientboundSessionAuthenticationPacket.md) | Authenticates the connection                                               | Clientbound | 0x00 |
| [ClientboundSessionDisconnectPacket](ClientboundSessionDisconnectPacket.md)         | Closes an audio session                                                    | Clientbound | 0x01 |
| [ClientboundUpdatePositionPacket](ClientboundUpdatePositionPacket.md)               | Synchronizes the player's location with the webplayer                      | Clientbound | 0x02 |
| [ClientboundAudioSourceCreationPacket](ClientboundAudioSourceCreationPacket.md)     | Creates a new audio source on the webplayer                                | Clientbound | 0x03 |
| [ClientboundAudioSourceDeletionPacket](ClientboundAudioSourceDeletionPacket.md)     | Deletes a audio source on the webplayer                                    | Clientbound | 0x04 |
| [ClientboundAudioSourceUpdatePacket](ClientboundAudioSourceUpdatePacket.md)         | Updates a audio source on the webplayer                                    | Clientbound | 0x05 |
| [ClientboundUpdateAudioInputStatePacket](ClientboundUpdateAudioInputStatePacket.md) | Sets the state whether the webplayer should send audio input to the server | Clientbound | 0x06 |
| [ServerboundAudioInputPacket](ServerboundAudioInputPacket.md)                       | Sends audio input to the audio server                                      | Serverbound | 0x00 |