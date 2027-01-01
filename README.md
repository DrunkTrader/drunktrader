Hey, I'm Neeraj. I like building things with C++, Rust and Python, breaking them, and figuring out why they broke.

**Wanna know where my code ended up?**

- **[OpenAI](https://github.com/openai/openai-live-esp32)** [![GitHub stars](https://img.shields.io/github/stars/openai/openai-live-esp32?style=social&label=Stars)](https://github.com/openai/openai-live-esp32/stargazers) - 5 contributions merged through maintainers' PRs: [#74](https://github.com/openai/openai-live-esp32/pull/74), [#75](https://github.com/openai/openai-live-esp32/pull/75), [#76](https://github.com/openai/openai-live-esp32/pull/76), [#80](https://github.com/openai/openai-live-esp32/pull/80), [#81](https://github.com/openai/openai-live-esp32/pull/81).
- **[Qualcomm](https://github.com/qualcomm/dmfx/pulls?q=is%3Apr+is%3Amerged+author%3ADrunkTrader)** [![GitHub stars](https://img.shields.io/github/stars/qualcomm/dmfx?style=social&label=Stars)](https://github.com/qualcomm/dmfx/stargazers) - 3 merged PRs in ELF and map-file tooling: [#6](https://github.com/qualcomm/dmfx/pull/6), [#7](https://github.com/qualcomm/dmfx/pull/7), [#8](https://github.com/qualcomm/dmfx/pull/8).
- **[Zerodha](https://github.com/zerodha/kite-cli/pulls?q=is%3Apr+is%3Amerged+author%3ADrunkTrader)** [![GitHub stars](https://img.shields.io/github/stars/zerodha/kite-cli?style=social&label=Stars)](https://github.com/zerodha/kite-cli/stargazers) - 3 merged PRs: [#156](https://github.com/zerodha/kite-cli/pull/156), [#157](https://github.com/zerodha/kite-cli/pull/157), [#165](https://github.com/zerodha/kite-cli/pull/165), and 2 bug reports that led to merged fixes: [#169](https://github.com/zerodha/kite-cli/issues/169), [#170](https://github.com/zerodha/kite-cli/issues/170).
- **[NoModem](https://github.com/jonathanmuller/NoModem)** [![GitHub stars](https://img.shields.io/github/stars/jonathanmuller/NoModem?style=social&label=Stars)](https://github.com/jonathanmuller/NoModem/stargazers) - 3 merged PRs in cellular protocol reliability: [#107](https://github.com/jonathanmuller/NoModem/pull/107), [#109](https://github.com/jonathanmuller/NoModem/pull/109), [#111](https://github.com/jonathanmuller/NoModem/pull/111).

Also contributed to [ROS 2 Control](https://github.com/ros-controls/ros2_control/pull/3863) , [Blobasaur](https://github.com/iamd3vil/blobasaur/pull/32) , [pkg.bot](https://github.com/knadh/pkg.bot/pulls?q=is%3Apr+is%3Amerged+author%3ADrunkTrader) , [FailproofAI](https://github.com/FailproofAI/failproofai/pull/1218) , [Garudex Labs](https://github.com/Garudex-Labs/caracal/pull/467) , [OpenLoco](https://github.com/OpenLoco/OpenLoco/pull/4132) , [Lobster](https://github.com/aardappel/lobster/pulls?q=is%3Apr+is%3Amerged+author%3ADrunkTrader) and [TON Society](https://github.com/ton-society/grants-and-bounties/pull/1075) .

<details>
<summary><b>All my open-source contributions (28 accepted contributions across 12 repositories)</b></summary>

#### OpenAI - openai-live-esp32 [![GitHub stars](https://img.shields.io/github/stars/openai/openai-live-esp32?style=social&label=Stars)](https://github.com/openai/openai-live-esp32/stargazers)

Five contributions merged through maintainer PRs, with original authorship preserved:

- [#41](https://github.com/openai/openai-live-esp32/pull/41) → [#74](https://github.com/openai/openai-live-esp32/pull/74): Preserved microphone mute during session startup.
- [#44](https://github.com/openai/openai-live-esp32/pull/44) → [#75](https://github.com/openai/openai-live-esp32/pull/75): Made transcript logging opt-in for privacy.
- [#42](https://github.com/openai/openai-live-esp32/pull/42) → [#76](https://github.com/openai/openai-live-esp32/pull/76): Fixed the incoming Live event size limit mismatch.
- [#43](https://github.com/openai/openai-live-esp32/pull/43) → [#80](https://github.com/openai/openai-live-esp32/pull/80): Stopped repeated TLS warmups on idle devices.
- [#49](https://github.com/openai/openai-live-esp32/pull/49) → [#81](https://github.com/openai/openai-live-esp32/pull/81): Ensured host test suites run once on every PR.

#### Qualcomm - dmfx [![GitHub stars](https://img.shields.io/github/stars/qualcomm/dmfx?style=social&label=Stars)](https://github.com/qualcomm/dmfx/stargazers)

- [#6](https://github.com/qualcomm/dmfx/pull/6): Fixed Build Size Diff and padding table formatting.
- [#7](https://github.com/qualcomm/dmfx/pull/7): Fixed a crash when opening output sections without data.
- [#8](https://github.com/qualcomm/dmfx/pull/8): Fixed handling of long symbol names in binary map string tables.

#### Zerodha - kite-cli [![GitHub stars](https://img.shields.io/github/stars/zerodha/kite-cli?style=social&label=Stars)](https://github.com/zerodha/kite-cli/stargazers)

- [#156](https://github.com/zerodha/kite-cli/pull/156): Clarified when a regular order is sent as an after-market order.
- [#157](https://github.com/zerodha/kite-cli/pull/157): Preserved failed-order feedback in the TUI.
- [#165](https://github.com/zerodha/kite-cli/pull/165): Ensured confirmed trading actions finish before the TUI exits.

**Bug reports that led to merged fixes:**

- [Issue #169](https://github.com/zerodha/kite-cli/issues/169) → [Merged PR #172](https://github.com/zerodha/kite-cli/pull/172): Reported stale last-traded prices in the GTT pane; the fix displays live prices instead.
- [Issue #170](https://github.com/zerodha/kite-cli/issues/170) → [Merged PR #171](https://github.com/zerodha/kite-cli/pull/171): Reported missing retries after instrument-list download failures; the fix adds automatic retries with backoff.

#### NoModem - cellular networking [![GitHub stars](https://img.shields.io/github/stars/jonathanmuller/NoModem?style=social&label=Stars)](https://github.com/jonathanmuller/NoModem/stargazers)

- [#107](https://github.com/jonathanmuller/NoModem/pull/107): Fixed handling of SMS messages with empty text or sender fields.
- [#109](https://github.com/jonathanmuller/NoModem/pull/109): Prevented concurrent sign-ins from interfering with an ongoing 3G key-change procedure.
- [#111](https://github.com/jonathanmuller/NoModem/pull/111): Added 5G decoder bounds validation to reject unsupported control-message lengths.

#### ROS 2 Control [![GitHub stars](https://img.shields.io/github/stars/ros-controls/ros2_control?style=social&label=Stars)](https://github.com/ros-controls/ros2_control/stargazers)

- [ROS 2 Control #3863](https://github.com/ros-controls/ros2_control/pull/3863): Fixed namespace handling when checking running controllers.

#### OpenLoco [![GitHub stars](https://img.shields.io/github/stars/OpenLoco/OpenLoco?style=social&label=Stars)](https://github.com/OpenLoco/OpenLoco/stargazers)

- [OpenLoco #4132](https://github.com/OpenLoco/OpenLoco/pull/4132): Corrected bridge-shadow graphics IDs.

#### Blobasaur [![GitHub stars](https://img.shields.io/github/stars/iamd3vil/blobasaur?style=social&label=Stars)](https://github.com/iamd3vil/blobasaur/stargazers)

- [Blobasaur #32](https://github.com/iamd3vil/blobasaur/pull/32): Fixed namespace recovery after failed commits and gossip port advertisement.

#### FailproofAI [![GitHub stars](https://img.shields.io/github/stars/FailproofAI/failproofai?style=social&label=Stars)](https://github.com/FailproofAI/failproofai/stargazers)

- [FailproofAI #1218](https://github.com/FailproofAI/failproofai/pull/1218): Added tests for consistency across supported agent lists.

#### Garudex Labs - caracal [![GitHub stars](https://img.shields.io/github/stars/Garudex-Labs/caracal?style=social&label=Stars)](https://github.com/Garudex-Labs/caracal/stargazers)

- [Garudex Labs/caracal #467](https://github.com/Garudex-Labs/caracal/pull/467): Improved service test coverage and toolchain checks.

#### pkg.bot [![GitHub stars](https://img.shields.io/github/stars/knadh/pkg.bot?style=social&label=Stars)](https://github.com/knadh/pkg.bot/stargazers)

- [pkg.bot #2](https://github.com/knadh/pkg.bot/pull/2): Fixed the Repology database download URL.
- [pkg.bot #5](https://github.com/knadh/pkg.bot/pull/5): Added ignore rules for generated and local files.
- [pkg.bot #7](https://github.com/knadh/pkg.bot/pull/7): Fixed failing repository search dropdown tests.
- [pkg.bot #9](https://github.com/knadh/pkg.bot/pull/9): Addressed health endpoint feedback.

#### Lobster [![GitHub stars](https://img.shields.io/github/stars/aardappel/lobster?style=social&label=Stars)](https://github.com/aardappel/lobster/stargazers)

- [Lobster #457](https://github.com/aardappel/lobster/pull/457): Removed duplicate imports.
- [Lobster #458](https://github.com/aardappel/lobster/pull/458): Corrected CLI option documentation.

#### TON Society - grants-and-bounties [![GitHub stars](https://img.shields.io/github/stars/ton-society/grants-and-bounties?style=social&label=Stars)](https://github.com/ton-society/grants-and-bounties/stargazers)

- [TON Society #1075](https://github.com/ton-society/grants-and-bounties/pull/1075): Fixed documentation and link consistency.

All submitted PRs listed above were merged directly or incorporated through a merged maintainer PR. Both listed bug reports led to merged fixes.

</details>

**Some things I've built**

- [FixEngine](https://github.com/DrunkTrader/FixEngine) - Modern C++ FIX protocol parser.
- [fast-ignore-rs](https://github.com/DrunkTrader/fast-ignore-rs) - High-throughput path matching in Rust.
- [PolyCrab](https://github.com/DrunkTrader/polycrab) - Polymarket paper copy-trading toolkit.
- [Pudding](https://github.com/DrunkTrader/pudding) - Open-source voice dictation.
- [Courage](https://github.com/DrunkTrader/courage) - Voice-activated desktop replay recorder.
- [SilentShorts](https://github.com/DrunkTrader/silentshorts) - Automated video clipping and publishing.

More experiments: [Oxide](https://github.com/DrunkTrader/oxide), [Rigged Audio](https://github.com/DrunkTrader/rigged_audio), [Discord Vault](https://github.com/DrunkTrader/discord-vault), [LazyClipper](https://github.com/DrunkTrader/lazy_clipper) and [Augur](https://github.com/ShogunLabs/augur).

Currently exploring systems engineering, embedded development and AI tooling.

[Portfolio](https://drunktrader.dev) · [LinkedIn](https://www.linkedin.com/in/drunktrader/) · [X](https://x.com/whyyneeeraj) · [Email](mailto:reachoutneerajkumar@gmail.com)
