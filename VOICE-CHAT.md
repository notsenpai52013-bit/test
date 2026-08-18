# MiniFeather Voice Chat

MiniFeather now includes a custom WebRTC voice-chat module for MiniBlox.

1. Start the signaling server in `voice-server/` with `npm install` then `npm start`.
2. In MiniFeather, open Voice Chat settings.
3. Leave the default local URL for local testing, or enter your public `wss://...` signaling URL.
4. Enable Voice Chat and allow microphone access.
5. Default push-to-talk key is `V`.

The signaling server only exchanges WebRTC connection metadata. Audio is peer-to-peer.
