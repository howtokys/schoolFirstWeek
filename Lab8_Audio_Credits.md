# Lab 8 audio credits

| Use in MainMap | Recording | Creator | Source listing | License |
| --- | --- | --- | --- | --- |
| Dock water, SC_DockWater | lake wavelet | bruno.auzet, distributed on Pixabay by freesound_community | [Pixabay recording 27909](https://pixabay.com/sound-effects/nature-lake-wavelet-27909/) · [Original Freesound recording 553872](https://freesound.org/people/bruno.auzet/sounds/553872/) | [Pixabay Content License](https://pixabay.com/service/license-summary/) for the Pixabay distribution |

The project asset is `/Game/Sound/freesound_community-lake-wavelet-27909`. Its source is Pixabay. No Fab listing has been identified for this recording.

## Fab Sound Waves imported for Lab 8

Unreal Editor verified these asset classes and durations on November 22, 2026. Each acquired listing showed Free. Total cost was $0 CAD.

| Intended use | Recording | Duration | Creator | Fab listing | License | Unreal asset path |
| --- | --- | ---: | --- | --- | --- | --- |
| Exploration music | Skylight, Strings Loop | 82.332 s | Owl Theory Music | [RPG Music Pack: Starter Pack I][music] | Fab Standard License | `/Game/RPG_Lite_Edition/WAVs/Skylight_Castle_Theme/WAV_Skylight_Strings_LOOP` |
| Forest music | Wistful Woods, Version 01 Loop | 163.102 s | Owl Theory Music | [RPG Music Pack: Starter Pack I][music] | Fab Standard License | `/Game/RPG_Lite_Edition/WAVs/Wistful_Woods_Forest_Theme/WAV_Wistful_Woods_Version_01_LOOP` |
| Treasure pickup A | Coins_01 | 1.149 s | Daydream Sound | [Interface & Item Sounds Pack][coins] | Fab Standard License | `/Game/Interface_And_Item_Sounds/WAV/Coins_01` |
| Treasure pickup B | Coins_02 | 1.111 s | Daydream Sound | [Interface & Item Sounds Pack][coins] | Fab Standard License | `/Game/Interface_And_Item_Sounds/WAV/Coins_02` |
| Former forest approach ambience (replaced) | Wind Realistic 05-01 Loop | 30.000 s | InspectorJ | [SFX Essentials (Free Sample)][wind] | Fab Standard License | `/Game/SFX_Essentials_FREE_SAMPLE/SFX_Essentials_18_WIND/Wavs/WIND_InsJ_Wind_Realistic_05-01_LOOP` |

In `MainMap`, `BP_ForestMusicZone` crossfades `SC_Exploration` and `SC_Forest` at the cypress grove. The existing `SC_ForestApproachWind` cue now loops Mjeno's autumn leaves through the original distance attenuation. `SC_TreasurePickup` selects between the two coin recordings after a successful inventory award.

[music]: https://www.fab.com/listings/cf55d924-34aa-4655-accf-0bcbdc4cfaea
[coins]: https://www.fab.com/listings/78e31bcc-adfc-4816-8e10-609320deeeb1
[wind]: https://www.fab.com/listings/c1913024-9011-41c6-95e9-3273724c3bd0

## Freesound recordings in MainMap

All three original WAVs were imported at $0 CAD. Each creator lists the recording under [Creative Commons CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). No source audio was trimmed, normalized or otherwise edited.

| Use | Recording and source | Creator | Duration | Unreal Sound Wave |
| --- | --- | --- | ---: | --- |
| Forest approach loop | [Autumn leaves falling on forest floor, moderate wind (loopable)](https://freesound.org/people/Mjeno/sounds/405140/) | Mjeno | 19.458 s | `/Game/Sound/WAV_AutumnLeaves` |
| Gust A | [Short Wind/Air Woosh &#124; A gust of wind](https://freesound.org/people/NIKOKnecht/sounds/569109/) | NIKOKnecht | 3.466 s | `/Game/Sound/WAV_WindGust_A` |
| Gust B | [Shock wave - wind.wav](https://freesound.org/people/DanietzYT/sounds/688085/) | DanietzYT | 4.298 s | `/Game/Sound/WAV_WindGust_B` |

## Playback in MainMap

The forest zone instance uses `/Game/Sound/SC_WindGusts`. Its Random node selects a one-shot for each independently scheduled 12-25 second interval. While a gust plays, `SMix_GustMusicDuck` scales each music track to 35% of its current crossfade level. Attack is 0.20 seconds and release is 0.55 seconds.

Playable PIE recorded four scheduled gusts in the order B, A, B, A. Measured start-to-start intervals were 20.44, 13.56 and 23.90 seconds. On forest entry during gust B, Skylight and Wistful Woods passed through 0.11 and 0.15 respectively. Wistful Woods settled at 0.26 while ducked and recovered to 0.75 after the gust, with Skylight at zero. Outside the grove, Skylight also recovered to 0.75.

With music muted for an isolated mixer capture, the distant sample was silent. The approach sample peaked at 0.0197 of full scale while the player was still outside the forest trigger. Near the emitter it peaked at 0.0592. These measurements verify playback and falloff. Leaf texture, the loop seam and the subjective mix still need a listening check.
