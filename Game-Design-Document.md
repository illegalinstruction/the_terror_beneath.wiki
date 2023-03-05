# The Terror Beneath (working title)

**Project Advisor:** Franny Howes
**Project Manager:** Jacy Wasoski
**Project Programmer & Artist:** Clint Rogers 

***

## Basic Game Idea & Goals: Abstract

* The game seeks to convey both the wonder and horror of fictionalized versions of marine life in the western Atlantic in an alternate version of the _20000 Leagues Under The Sea_ universe.  Players pilot a small research submarine, crewed by Professor Aronnax and Conseil, and attempt to document the mysteries of the deep whilst uncovering what actually happened to the wreck of the _Abraham Lincoln_.
* In addition to the wonder provided by the exploration aspect of the game, the player is intended to experience a sense of reward by photographing these mysteries, which, upon completion of play, are presented to a fictional symposium in a cutscene.
* The atmosphere should be beautiful, but menacing and, in cases, claustrophobic.

-----

## Genres

* Exploration, marine biology, geology, survival horror, steampunk, science fiction. 

## Target Audience

* Our intended audience is gamers who appreciate classic science-fiction literature, as well as people who enjoy exploration games.

-----

## Platform

* The game can be built and run on any platform supported by Godot 3.5 that has OpenGL ES 3.0 support.  
* At present, the only _officially_-supported platforms are Windows 10 and x86 64-bit Linux due to test machine availability. 
* Recommended specifications:
  * At least 2 cores clocked at or above 2.0 GHz
  * Graphics card with at least 2 GB VRAM and roughly-equivalent performance to an Nvidia GTX-750
  * No vendor-specific APIs have been used, so any sufficiently-performant CPU and GPU or integrated graphics can be expected to work.

### Testbed Machines

| Hostname:                     | Specs:                                                                                       | Disposition:                                                                                                               |
| ----------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| `no-fixed-abode`              | Intel Atom x7-z8750, 4 GB RAM, Intel HD 405 integrated graphics, Linux kernel 4.18           | App launches, no RAM problems, but gameplay renders too slowly to be playable                                              |
| `fuurin-rei`                  | 2x Intel Xeon x5670, 48 GB RAM, Nvidia RTX 3060 with 12 GB, Linux kernel 4.18                | Game ran at 60 FPS, even at 1920x1080, most cores appeared to be idle                                                      |
| `low-gravitas-warning-signal` | Intel Core i5 2520M, 8 GB RAM, Nvidia GF 119 with 1 GB VRAM, Linux kernel 5.15               | App launches, but gameplay renders too slowly to be playable, CPU appears to be 'bored' - GPU just can't paint fast enough |
| `my-only-friend`              | Intel Core i9 9880H, 32 GB RAM, Nvidia Quadro P2000 Mobile with 4 GB VRAM, Windows 10        | Game ran at 60 FPS, even at 3840x2160, many cores appeared to be idle                                                      |
| `recent-deconvert`            | Intel Core i9 9880H, 32 GB RAM, Nvidia Quadro P2000 Mobile with 4 GB VRAM, Linux kernel 5.15 | Game ran at 60 FPS, even at 3840x2160, many cores appeared to be idle                                                      |
| unknown                       | Steam Deck Ryzen, 16 GB RAM, Steam Deck Radeon, unknown VRAM, unknown Linux                  | T.B.D.                                                                                                                     |

-----

## Summary Of A Typical Play Session

* A new session starts with a cutscene explaining that Aronnax, Conseil, and Ned were aboard the *Abraham Lincoln*, transporting a prototype research submarine to London, when, just off the coast of North Carolina, the ship was attacked and sank.  The three were able to escape using the submarine.  The cutscene ends with Aronnax vowing to dive to the wreckm, determine what attacked it, and make a full report to the Royal Society, who allocated the initial funding for the subamarine.
* Next, the player's submarine is shown being lowered into the water from a pier-mounted crane. 
* Once the submarine touches the water, the player is given control and may navigate using either the arrow keys or the analogue stick, depending on their choices in the options menu.
* As the dive progresses, the submarine slowly expends its supply of O2, which can only be refilled at the pier once a day, and electricity, which may be refilled by standing still.  (In-universe reasons for this: the submarine has to have a supply of saltpetre and caustic soda to keep the atmosphere breathable for the inhabitants, and, as O2 is released and CO2 abosrbed by these chemicals, respectively, the cartridges run empty.  Meanwhile, the batteries get their electrcity from lead plates immersed in acid, which can be generated at depth by mixing sulphur and seawater.)
* When the sub sails within a certain radius of a Discovery, Conseil will comment on it, noting how fascinating it is, and, in so doing, signalling the player to photograph it.  Internally, a list of seen and photographed discoveries is kept, which is shown in the main menu as a 'trophy room' feature, and at the end of a session, during a cutscene where Prof, Aronnax presents his findings to the Royal Society,
* In addition to gauges in the HUD, Conseil will occasionally provide warnings if the player is close to running out of O2.  The player is free to ignore these, but doing so could lead to the pair suffocating, resulting in a game-over.
* After the first day of diving, Ned informs the pair that a hurricane is blowing in, and, while they have enough advance warning to avoid any serious danger, it will be too dangerous to dive in four days.  This adds a narrative reason to apply time pressure to the player.  To underscore this, the skybox will be drawn progressively more cloudy.
* Some discovereis grant powerups; the night after they're found, Conseil and Ned will install them, and tell the player about it in a cutscene prior to the next day's dive. 
  
  
  

## Controls

- **Navigation:** arrow keys, anlogue stick

- **Document Discovery:** SPACE, A



-----

Discoveries:

| **Discovery Name**         | **Flavour  Text**                                            | **AI**                                                         | **Audio**             | **Notes**                                                        |
| -------------------------- | ------------------------------------------------------------ | -------------------------------------------------------------- | --------------------- | ---------------------------------------------------------------- |
| Coelacanth                 | TBD                                                          | swimming, not hostile                                          | n/a                   |                                                                  |
| Bioluminscent Jelly        | TBD                                                          | swimming, not hostile                                          | n/a                   | will require a custom shader                                     |
| Humpback Whale             | TBD                                                          | swimming, not hostile                                          | whale song            | asset delivered already                                          |
| Volcanic Vent              | TBD                                                          | none                                                           | lopped rumbling noise | should hurt player if they get too close, achievement: hot stuff |
| Magnetic Anomaly           | TBD, should mention early theories of plate tectonics        | none                                                           | none                  | needs to be near volcanic vent                                   |
| Wreck Of The S.S. Lincoln  | TBD, should mention that the hole looks like a possible bite | none                                                           | none                  | none                                                             |
| Narwhal                    | TBD                                                          | Hostile, but only ever encountered at depth                    | whale song            |                                                                  |
| Kraken                     | TBD, should mention shipwreck                                | Hostile, but nly ever encountered more than 500m east of shore | rumbling noise        |                                                                  |
| Brain Coral                | TBD                                                          | none                                                           | none                  | near surface                                                     |
| Sargassum                  | TBD                                                          | none                                                           | none                  | Only in the shallows                                             |
| Rare Ore                   | TBD                                                          | none                                                           | none                  | On ocean floor, finding it lengthens O2 by 1.5 minutes           |
| Anglerfish                 | TBD                                                          | swimming, hostile to the player, but only found below 200m     | none                  | achievement: a light in the darkness                             |
| Tube Worm                  | TBD                                                          | none                                                           | none                  | Only near volcano, achievement Dandelion                         |
| Wreck of the USS Pickering | TBD                                                          | none                                                           | none                  | Finding it lengthens O2 by 1 min                                 |
| Megalodon                  | TBD                                                          | extremely hostile, but won't come closer than 100m to docks    | hungry roar           |                                                                  |
| Clathrate Deposit          | TBD                                                          | none                                                           | bubbling noise        | tbd                                                              |
|                            |                                                              |                                                                |                       |                                                                  |
|                            |                                                              |                                                                |                       |                                                                  |
|                            |                                                              |                                                                |                       |                                                                  |
|                            |                                                              |                                                                |                       |                                                                  |
|                            |                                                              |                                                                |                       |                                                                  |
|                            |                                                              |                                                                |                       |                                                                  |
|                            |                                                              |                                                                |                       |                                                                  |
|                            |                                                              |                                                                |                       |                                                                  |
|                            |                                                              |                                                                |                       |                                                                  |
|                            |                                                              |                                                                |                       |                                                                  |
|                            |                                                              |                                                                |                       |                                                                  |
|                            |                                                              |                                                                |                       |                                                                  |
|                            |                                                              |                                                                |                       |                                                                  |



------

# Presentation notes

## Text

* Text should replicate 19th century writing with a 21st century feel as much as possible. The text should be easier to understand then some 19th century writing. However, given that the game was highly influenced by that of 19th century writers, mostly Jules Verne, we want to continue to reflect that throughout the game. 
* The story, dialogue, and flavor text will be shown using on screen text boxes. Any text relating to the scientific discoveries will share a scientific tone, less modern, but still official and scientific sounding, as if written by a 19th century scientist. Dialogue will not be that present since the scientist is likely to be alone, although this decision has yet to be finalized. 

## Visual

* Influences: steampunk, late 19th/early 20th century, science fiction, horror, cave diving
* Style: 2.5D, medium polygon count

## Audio

* Influences: [Sour Mash Hug Band](https://www.sourmashhug.com/), Spencer Nilssen's work on the [_Ecco The Dolphin CD_ soundtrack](https://www.youtube.com/watch?v=8y7yUREVvGg), [Yasuhisa Watanabe](https://www.youtube.com/watch?v=MK7Cri2zpaY), [ｙｏｕｒｄｉｓｃｏｖｅｒｙ](https://www.youtube.com/watch?v=zEfkzyJGm5Y)
* Should convey a feeling of being submerged and trapped at depth, but use a less ominous, more introspective mood near the surface.
* Where possible, cello, chimes, and detuned piano should be used to convey a more 'historical'/steampunk feeling

------

# Work

## Development Schedule

* Prototypes were delivered in July of 2022.  After an initial R&D phase, development shifted to a steadier, more rapid pace at the beginning of September, with a stated goal of having a vertical slice delivered for testing by the beginning of October (this date is likely to slip by at least a week).
* Advisor Howes has set a target date of having a partial playable ready before year's-end, and a fully-polished version ready before June of 2023, in hopes of presenting it at a conference.
* Progress can be tracked on the game's GitHub pages by navigating to the [Kanban board.](https://github.com/users/illegalinstruction/projects/1/views/1)

## Risks And Hurdles

* As all three workers on the project are actively involved in the coming academic year, availability may be impacted by coursework, instructional duties, etc.
* At present, the project has only one artist and one developer, negatively affecting the rate at which art is created.  (This may be mitigated slightly by the use of LGPL, MIT, or CC0 assets.)
