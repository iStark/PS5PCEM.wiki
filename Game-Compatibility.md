# Game compatibility

This is a snapshot of recorded results as of **September 20, 2026**. It summarizes maintainer reports and development captures; it is not a fresh retest of every title on the latest package. Always include a release tag or commit hash in a new report.

The detailed source is [project-status.md at the documented baseline](https://github.com/iStark/PS5PCEM/blob/760b22557ab6716471195d686b8e0677c347593d/docs/project-status.md). For newer information, see [current project status](https://github.com/iStark/PS5PCEM/blob/main/docs/project-status.md) and the [community testing discussion](https://github.com/iStark/PS5PCEM/discussions/3).

## How to read the results

**Intro** and **Menu** describe the point reached. **In-game** means a gameplay scene was reached, without establishing sustained playability. **Playable / completable** below preserves the maintainer's playthrough report; it does not imply 60 FPS, flawless rendering, or verification on every build and PC.

FPS values are samples from the stated scene on development hardware, often an RTX 3070 Ti. They are not whole-game averages or comparative GPU benchmarks. Some reported progress is newer than the published `v0.3.1-beta.1` package.

## Maintainer-reported playable / completable titles

| Game | Recorded result and qualifications |
| --- | --- |
| Terminator 2D: No Fate | Completed without reported problems. Correct backgrounds, characters and HUD. Warm startup samples: 22-65 ms per frame. |
| Jets 'n' Guns 2 | Playthrough confirmed September 15. Gameplay, HUD and parallax scenes render; sampled performance around 11-14 FPS. A later audio fix was not yet in a release when recorded. |
| Asterix & Obelix: Slap Them All! | Playthrough confirmed. Upright gameplay/UI and working intro; recorded gameplay frames around 28-31 ms. |
| Cat Quest III | Playthrough confirmed. Menus and island scenes render; opening-island sample around 8 FPS. |
| Dreaming Sarah | Playthrough confirmed September 15. Menu and first scene reach 60 FPS; a later scene has a reported FPS drop that was not measured. |
| Quake II (2023) | Playthrough confirmed September 16. Menus, tutorial, HUD and input work; the captured scene remains too dark while lighting/composite work is incomplete. |
| Jurassic Park Classic Games Collection | Playthrough confirmed. Intro, animated title and collection selection work; performance varies by the selected collection game. |

These qualifications come from the [recorded compatibility notes](https://github.com/iStark/PS5PCEM/blob/760b22557ab6716471195d686b8e0677c347593d/docs/project-status.md), including the distinction between a completed playthrough and remaining visual/performance issues.

## Experimental and partial results

| Game | Furthest documented result | Remaining limits |
| --- | --- | --- |
| Big Helmet Heroes | Intro and correctly rendered main menu; two September 20 review launches matched the maintained reference. A short menu sample was 3.48 FPS. | Gameplay unverified. A previously reported intermittent startup crash remains unexplained; it did not recur in those two runs. |
| Ghost of Yotei | Intro, bonus/brightness screens and difficulty selection over a loaded 3D scene. | Approximately 0.6 FPS at the recorded difficulty scene, with loading taking minutes. Not playable; sustained gameplay unverified. |
| The Precinct | Intro videos, title menu and New Game prompt; an earlier guarded run reached a first gameplay image. | Long world loading. Changes since that run require fresh end-to-end verification before current gameplay support is claimed. |
| Tetris Effect: Connected | Unreal startup and a recognizable HDR particle/rendering scene. | Final scanout/composition and parts of shader/rendering support are incomplete. Menu/gameplay not established. |
| REANIMAL | Animated title-menu background, logo, water highlights and Select prompt. | Menu labels remain incomplete; navigation and gameplay are unverified. |
| Mighty Morphin Power Rangers: Rita's Rewind | Publisher intro, title menu and captured post-menu scene. | A presentation fallback remains necessary; broad gameplay/input support is unverified. Dense post-menu scenes are slow. |
| Pistol Whip | Loads the native PS VR2 plugin and begins Unity asset loading. | Headset, tracking, VR controller and host OpenXR support are deferred. |
| Propagation: Paradise Hotel | Unreal asset/shader bootstrap and first graphics command submission. | No working VR presentation; the recorded milestone requires a fresh run after later changes. |

The Big Helmet Heroes update is documented in the [COPY_DATA review](https://github.com/iStark/PS5PCEM/blob/760b22557ab6716471195d686b8e0677c347593d/docs/agc-copy-data-review.md). Other rows summarize [project status](https://github.com/iStark/PS5PCEM/blob/760b22557ab6716471195d686b8e0677c347593d/docs/project-status.md); the detailed [Ghost of Yotei record](https://github.com/iStark/PS5PCEM/blob/760b22557ab6716471195d686b8e0677c347593d/docs/architecture/yotei-startup.md) explains build-specific milestones.

## Reference captures

![Big Helmet Heroes maintained menu reference](https://raw.githubusercontent.com/iStark/PS5PCEM/760b22557ab6716471195d686b8e0677c347593d/docs/images/big-helmet-heroes-menu.png)

*Correct menu colors, lighting, characters and scenery, confirmed by the maintainer. This is a menu reference, not a gameplay claim.*

![Ghost of Yotei difficulty selection](https://raw.githubusercontent.com/iStark/PS5PCEM/760b22557ab6716471195d686b8e0677c347593d/docs/images/yotei-difficulty.png)

*Difficulty selection over a 3D scene. The recorded performance is approximately 0.6 FPS.*

An unlisted game is **untested or undocumented**, rather than automatically incompatible. Add your findings using the [testing guide](https://github.com/iStark/PS5PCEM/wiki/Testing-and-Bug-Reports).
