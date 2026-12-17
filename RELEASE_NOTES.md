**JamLoom Community Edition is free to download and use.**

Native real-time mobile audio streaming engine for JamLoom chord chart backing tracks (<100 ms playback start, zero-gap live guitar/bass/drums accompaniment switching without WAV pre-rendering), DSP IR caching, and account transport failover.

- Added pure NDK API 26 AAudio and iOS AudioQueue live streaming in cpal-core/jamloom-engine so chord progression playback across song sections starts immediately without full-song WAV pre-rendering, and guitar, bass, drums, master tone, mixer, and gesture edits hot-swap on the next audio block at your practice tempo.
- Shared pre-transformed cabinet IRs across fx-core/rack-core/companion-dsp-core, optimized sound-design-core at opt-level 3, split dry/wet accompaniment stem caching, and hardened mobile account networking with HTTP/2 and IPv4/origin failover.

For features and platform downloads, see the official [JamLoom product page](https://hannes-software.com/jamloom/).
