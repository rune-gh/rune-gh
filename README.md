# Hey, I'm rune-gh

[![Merged public PRs](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Fsearch%2Fissues%3Fq%3Dis%253Apr%2520is%253Amerged%2520author%253Arune-gh%2520is%253Apublic%26per_page%3D1&query=%24.total_count&label=merged%20PRs&color=22796d)](https://github.com/search?q=author%3Arune-gh+is%3Apr+is%3Amerged+is%3Apublic&type=pullrequests) [![Stars on my public repositories](https://img.shields.io/github/stars/rune-gh?style=flat&label=stars%20earned&color=22796d&affiliations=OWNER)](https://github.com/rune-gh?tab=repositories&sort=stargazers) ![Profile views](https://komarev.com/ghpvc/?username=rune-gh&label=profile%20views&color=22796d&style=flat)

I work on [Latch](https://github.com/latch-remote/latch), a Rust app for streaming games and desktops between your computers over Tailscale.

I like chasing bugs you can hear. When an audio packet arrives late, [Latch can now patch the gap](https://github.com/latch-remote/latch/pull/128) while the sound is still in the playback queue.

## Selected merged PRs

My [merged PRs](https://github.com/search?q=author%3Arune-gh+is%3Apr+is%3Amerged+is%3Apublic&type=pullrequests) span **114 public repositories**, including **80 Go projects**.

| Project | What changed |
| --- | --- |
| [T3 Code #44605](https://github.com/pingdotgg/t3code/pull/44605) | Kept Cursor from silently dropping model settings when it delegates a task. |
| [rclone #10108](https://github.com/rclone/rclone/pull/10108) | Stopped rclone from reusing broken FTP connections after network errors. |
| [Sunshine #5915](https://github.com/SunshineStream/Sunshine/pull/5915) | Let users retry an interrupted pairing immediately instead of waiting five minutes. |
| [NVIDIA GPU Operator #3013](https://github.com/NVIDIA/gpu-operator/pull/3013) | Fixed a packaging bug that gave ARM nodes the x86 build of the vGPU device manager. |
| [GoReleaser #7179](https://github.com/goreleaser/goreleaser/pull/7179) | Added a hint to check the Git remote when uploads fail after a repository moves. |
| [dbmate #851](https://github.com/amacneil/dbmate/pull/851) | Stopped failed database migrations from showing up as `Applied` in the logs. |

I also write guides to formal proofs in Lean. In [37 merged PRs](https://github.com/1337isnot1337/alpoge-lean-deobfuscated/pulls?q=is%3Apr+author%3Arune-gh+is%3Amerged), I've traced the steps behind results like [the computability of five parameters in the Skolem positivity proof](https://github.com/1337isnot1337/alpoge-lean-deobfuscated/pull/999).

## Tools I like working with

- **Rust and Tailscale** for [Latch](https://github.com/latch-remote/latch). I work on audio playback, video decoding, and input across operating systems.
- **Go and SQLite** for [cairn](https://github.com/rune-gh/cairn), a small container registry that stores blobs on disk and indexes them in SQL.
- **Python and FFmpeg** for [Twitch VOD Pipeline](https://github.com/rune-gh/twitch-vod-pipeline). It turns a stream into Premiere-ready footage, editing proxies, and a transcript with timestamps for each word.
