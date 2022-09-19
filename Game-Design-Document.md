# The Terror Beneath (working title)
**Project Advisor:** Franny Howes
**Project Manager:** Jacy Wasoski
**Project Programmer & Artist:** Clint Rogers 

***

## Game Idea & Goals
* The game seeks to convey both the wonder and horror of fictionalized versions of marine life in the western Atlantic in an alternate version of the _20000 Leagues Under The Sea_ universe.  Players pilot a small research submarine, crewed by Professor Aronnax and Conseil, and attempt to document the mysteries of the deep whilst uncovering what actually happened to the wreck of the _Abraham Lincoln_.
* In addition to the wonder provided by the exploration aspect of the game, the player is intended to experience a sense of reward by photographing these mysteries, which, upon completion of play, are presented to a fictional symposium in a cutscene.
* The atmosphere should be beautiful, but menacing and, in cases, claustrophobic.

## Genre
* Single-player exploration simulator. 

## Target Audience
* Our intended audiences are classic literature fans, as well as people who enjoy exploration.

## Platform
* The game can be built and run on any platform supported by Godot that has OpenGL ES 3.0 support.  At present, the _officially_-supported platforms are Windows 10 and Linux. 

## Summary
* The player is given a list of rumored things lurking at different ocean depths. They are asked to confirm and document the existence of the different things. At the moment, we plan for nine to ten discoveries in total. The end of the game or reward sequence will contain the player giving a talk/submitting a paper at some university. The player is then given a rating based on the number of discoveries they were able to document. 

## Gameplay Mechanics
* The player can navigate about the world in the submarine.  The sub is equipped with a container of sulphur dioxide, which is automatically combined with seawater whenever the sub is not moving to produce sulphuric acic, which, in turn, recharges the craft's battery.  Play ends when the supply of sulphur dioxide has been exhausted.
* The submarine is also able to electrolyze water and separate out O2 for Aronnax and Conseil to breathe, at the cost of electricity. Oxygen can also be harvested by piloting the submarine to the surface. 
* If the submarine runs out of electricity at depth, the propeller can no longer be operated, and O2 cannot be harvested at depth, until the battery has recharged to at least half.
* The submarine is also equipped with a camera, external loudspeaker, and hydrophone.
* At the beginning of a round, the ocean depths are populated with procedurally-placed Discoveries. ([A more complete discussion of the Discovery mechanism is here.](https://github.com/illegalinstruction/the_terror_beneath/wiki/Discoveries))
* The speaker can be used to send out a rangefinding 'ping', which is reflected by any Discovery within three screens of the submarine.  These reflections are shown with a HUD element showing "??? _n_ M away", along with an arrow indicating direction.  For already-seen discoveries, the '???' is replaced by the discovery's name.        
* When a discovery is close, the player is given the option to charge up a flashbulb and take a daguerreotype.  The photography process requires ten percent of the ship's total battery capacity.
* Along with mostly harmless discoveries, there are several that view the player's sub as potential prey and actively hunt the sub, including a sperm whale and a colossal squid.  
* There's also a scripted event with a rare chance of occurring in which an undersea cave, itself a discovery, can experience a partial cave-in, cutting off one of the player's routes of escape.
* There are some combinations of discoveries which, when found during a round, unlock a special reward sequence at the end:
    * Finding at least one shallow cavern, the magnetic anomaly, and the iridium deposit should unlock special end text and a reward discussing a meteor strike. 
    * Finding the blue hole, the volcanic vent, and at least one depth cryptid should unlock special end text and a reward discussing the abyssal plain. 
	
## Features
* Initially, 9 or ten different discoveries to be made
* Similarly represents books written in the 19th century detailing ocean discoveries and ocean monsters
* Includes the ability to use PC controls (keyboard) or a gamepad
* Any story content will be delivered primarily via text, with some reward sequences featuring hand-drawn art. 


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

## Development Schedule
* Prototypes were delivered in July of 2022.  After an initial R&D phase, development shifted to a steadier, more rapid pace at the beginning of September, with a stated goal of having a vertical slice delivered for testing by the beginning of October (this date is likely to slip by at least a week).
* Advisor Howes has set a target date of having a partial playable ready before year's-end, and a fully-polished version ready before June of 2023, in hopes of presenting it at a conference.
* Progress can be tracked on the game's GitHub pages by navigating to the [Kanban board.](https://github.com/users/illegalinstruction/projects/1/views/1)


## Risks And Hurdles
* As all three workers on the project are actively involved in the coming academic year, availability may be impacted by coursework, instructional duties, etc.
* At pleasant, the project has only one artist and one developer, negatively affecting the rate at which art is created.  (This may be mitigated slightly by the use of LGPL, MIT, or CC0 assets.)
 
