<h1 align="center">Daniel</h1>

<p align="center">
  UCLA &nbsp;·&nbsp; Developer tools, networking, and real-time video<br />
  I work mostly in Go, Rust, and TypeScript.
</p>

## Selected contributions

**[T3 Code](https://github.com/pingdotgg/t3code/pulls?q=is%3Apr+author%3Arune-gh+is%3Amerged)** · When Cursor delegated a task to Codex, the reasoning level could silently drop from `xhigh` to `low`. I [fixed the MCP schema](https://github.com/pingdotgg/t3code/pull/44605) to preserve the requested level without breaking older clients.

- **[Sunshine](https://github.com/SunshineStream/Sunshine/pull/5914)** · Fixed a Linux discovery bug that sent Moonlight clients to unreachable addresses. Also [removed a five-minute wait](https://github.com/SunshineStream/Sunshine/pull/5915) after interrupted pairing.
- **[NVIDIA GPU Operator](https://github.com/NVIDIA/gpu-operator/pull/3013)** · Switched to a multi-architecture image so ARM nodes pull the correct vGPU device manager.
- **[rclone](https://github.com/rclone/rclone/pull/10108)** · Stopped the FTP connection pool from handing broken connections to the next transfer.
- **[Nuclei](https://github.com/projectdiscovery/nuclei/pull/8468)** · Fixed a bug that silently dropped the rest of an input file when one line exceeded 64 KiB.
- **[Alpöge’s Lean proofs](https://github.com/1337isnot1337/alpoge-lean-deobfuscated/pulls?q=is%3Apr+author%3Arune-gh+is%3Amerged)** · Contributed 215 merged PRs to the reading edition, including links from proof steps to the corresponding Lean code.

[600+ merged pull requests across 110+ public repositories](https://github.com/search?q=author%3Arune-gh+is%3Apr+is%3Amerged+is%3Apublic&type=pullrequests), including my own projects.

## Projects

**[t3code-proxy](https://github.com/rune-gh/t3code-proxy)** is my fork of CLIProxyAPI, a Go proxy for AI models. I eliminated repeated scans of the account list during startup. In a [benchmark with 5,000 synthetic accounts](https://github.com/rune-gh/t3code-proxy/pull/83), the median time from launch to the first proxied request fell from **31.3 s to 1.3 s**.

<p align="center">
  <a href="https://github.com/latch-remote/latch"><img src="assets/latch.png" width="13%" alt="Latch" /></a>
  <a href="https://github.com/rune-gh/twitch-vod-pipeline"><img src="assets/vod.png" width="13%" alt="Twitch VOD Pipeline" /></a>
  <a href="https://github.com/rune-gh/cairn"><img src="assets/cairn.png" width="13%" alt="cairn" /></a>
  <a href="https://github.com/rune-gh/star-loop"><img src="assets/loop.png" width="13%" alt="star-loop" /></a>
  <a href="https://github.com/1337isnot1337/alpoge-lean-deobfuscated/pulls?q=is%3Apr+author%3Arune-gh+is%3Amerged"><img src="assets/lean.png" width="13%" alt="Guides to Lean proofs" /></a>
  <a href="https://github.com/rclone/rclone/pull/10108"><img src="assets/rclone.png" width="13%" alt="rclone" /></a>
</p>
