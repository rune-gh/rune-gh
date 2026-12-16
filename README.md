# Daniel · UCLA

I build [Latch](https://github.com/latch-remote/latch), a game streaming app for Windows, macOS, and Linux. I [rewrote the streaming engine in Rust](https://github.com/latch-remote/latch/pull/30), including the H.264 codec and the protocol that carries video, audio, and controller input.

**[350+ merged pull requests](https://github.com/search?q=author%3Arune-gh+is%3Apr+is%3Amerged+is%3Apublic&type=pullrequests) across 110+ public repositories**

My go-to tools are Rust, Go, TypeScript, FFmpeg, and Tailscale.

## Where a frame of lag was hiding

The viewer had every byte it needed to decode a frame. Why was it still waiting?

It took a packet from the *next* frame to wake up the decoder. At 60 fps, that cost almost 16.7 milliseconds.

I [changed when the viewer hands frames to the decoder](https://github.com/latch-remote/latch/pull/39) and reworked frame pacing. In the [remote 1080p60 benchmark](https://github.com/latch-remote/latch/tree/main/docs/measurements/2026-10-31/on-pr32), median time from keypress to decoded frame fell **29%, from 44.6 ms to 31.7 ms**.

The [Rust decoder](https://github.com/latch-remote/latch/pull/30) also matched **6,244 reference frames byte for byte** across 38 H.264 conformance streams.

## Merged upstream

- [**T3 Code #44605**](https://github.com/pingdotgg/t3code/pull/44605) · Cursor could request `xhigh` reasoning and silently get `low` when delegating a task. I fixed how T3 describes model options to MCP clients.
- [**NVIDIA GPU Operator #3013**](https://github.com/NVIDIA/gpu-operator/pull/3013) · ARM nodes were pulling an x86 binary. I switched the vGPU device manager to a multi-architecture image index so each node gets the right build.
- [**Sunshine #5915**](https://github.com/SunshineStream/Sunshine/pull/5915) · A disconnect during pairing could lock out the next attempt for five minutes. I made retries work immediately.
