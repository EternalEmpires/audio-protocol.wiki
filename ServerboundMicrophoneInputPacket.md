This packet is sent from the web player to the server to transmit audio transcribed with STT.

| Field    | Type     | Description                                                         | Required | Example   |
|----------|----------|---------------------------------------------------------------------|----------|-----------|
| from     | long     | The millisecond at which the audio recording of this sequence began | true     | 1765739036003 |
| to       | long     | The millisecond at which the audio recording of this sequence ended | true     | 1765739044637 |
| transcribed | string   | The audio transcribed as text using STT                             | true     | No, I haven't seen Rachel's brother anywhere. The last time I saw him was when I was eating cake with Aunt Anna |