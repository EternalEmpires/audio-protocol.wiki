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