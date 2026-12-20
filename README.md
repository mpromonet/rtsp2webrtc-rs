rtsp2webrtc-rs
===

Rust RTSP client using [retina](https://github.com/scottlamb/retina), WHEP server using [actix_web](https://actix.rs/)
and display using [whep-video-component](https://github.com/Eyevinn/whep-video-component)

Build
---
```
cargo build
```

Test
---
```
cargo run -- -c config.json
```

`GET /api/streams` includes the RTSP source `state` for each stream:
`connecting` while the session is being established, `connected` after playback
starts, `failed` if the session ends with an error, and `disconnected` when it
stops normally. This state does not indicate whether a WebRTC viewer is connected.
Open `/streams.html` to view the states, refreshed every five seconds.