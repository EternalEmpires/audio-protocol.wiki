Welcome to the audio-protocol wiki!

# Packets

| Packet                                                                           | Description                                                                | Type        | Id   |
|----------------------------------------------------------------------------------|----------------------------------------------------------------------------|-------------|------|
| [ClientboundSessionAuthenticationPacket](ClientboundSessionAuthenticationPacket) | Authenticates the connection                                               | Clientbound | 0x00 |
| [ClientboundSessionDisconnectPacket](ClientboundSessionDisconnectPacket)         | Closes an audio session                                                    | Clientbound | 0x01 |
| [ClientboundUpdatePositionPacket](ClientboundUpdatePositionPacket)               | Synchronizes the player's location with the webplayer                      | Clientbound | 0x02 |
| [ClientboundAudioSourceCreationPacket](ClientboundAudioSourceCreationPacket)     | Creates a new audio source on the webplayer                                | Clientbound | 0x03 |
| [ClientboundAudioSourceDeletionPacket](ClientboundAudioSourceDeletionPacket)     | Deletes a audio source on the webplayer                                    | Clientbound | 0x04 |
| [ClientboundAudioSourceUpdatePacket](ClientboundAudioSourceUpdatePacket)         | Updates a audio source on the webplayer                                    | Clientbound | 0x05 |
| [ClientboundUpdateAudioInputStatePacket](ClientboundUpdateAudioInputStatePacket) | Sets the state whether the webplayer should send audio input to the server | Clientbound | 0x06 |
| [ServerboundAudioInputPacket](ServerboundAudioInputPacket)                       | Sends audio input to the audio server                                      | Serverbound | 0x00 |