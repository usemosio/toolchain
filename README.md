# Mosio toolchain mirror

Byte-identical copies of the pinned third-party binaries that `mosio setup` downloads, for networks that block the
original hosts (for example sandboxed agent environments). `mosio setup` always tries the original URL first and checks
every file against the SHA-256 in `toolchain.lock.json` of the Mosio CLI, so a mirror can never change what runs.

| Release | Contents | Original |
|---|---|---|
| `chrome-headless-shell-158.0.8127.88` | `chrome-headless-shell-linux64.zip` (sha256 `63401333cc587645bfaeea7f0c90958b327d249251e23954a47f30112ca23d5b`) | Chrome for Testing 158.0.8127.88, linux64 |
| | `chrome-headless-shell-mac-arm64.zip` (sha256 `69320f6869c4defbbdac8b8fa83aef65dc63975e83bbd06899b75dbea5c464b3`) | mac-arm64 |
| | `chrome-headless-shell-mac-x64.zip` (sha256 `dc1ac31965cb2ec7794aed8c66127aceea304ae15353cd56fc4b8bde44091548`) | mac-x64 |
| | `chrome-headless-shell-win64.zip` (sha256 `e935ea2d4633495b5e9ab7bc66bcd982806329c0ee9ecbafc1ac9596a3b34cdb`) | win64 |

Licences: Chrome for Testing is a build of Chromium (BSD-3-Clause, with third-party notices in `LICENSE.headless_shell`
inside the zip). Nothing in the archives is modified.
