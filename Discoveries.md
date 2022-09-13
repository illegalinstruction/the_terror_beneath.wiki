### Here's how they work:

* All Discoveries inherit from `Spatial` or `KinematicBody` (GDScript built-in classes).
* They'll contain the following properties as constants: `DISCOVERY_NAME` (string), `DISCOVERY_DESCRIPTION` (string), `DISCOVERY_PORTRAIT_PATH` (string), `DISCOVERY_SONAR_VISIBLE` (bool), and `DISCOVERY_SCORE` (int). (GDScript allows code to query objects at runtime for the presence or absence of a named property.)
* each Discovery also has a `found` bool that starts out false, but is set to true once the Discovery has been photographed by the player.
* When the player is within a certain radius (to be tested from `kinbody_SUBMARINE`) and has their lanterns shining upon it, the player is given the option to charge up the arc lamp and take a photo.
* Once the photo is taken, play is temporarily suspended, the background blurs, and the name, portrait, and description are shown, as if scribbled into a scientist's log book.
* Photographing a discovery twice simply reveals the above reward sequence again and wastes electricity.
* At game's end, the total score for the discoveries found is tallied, with higher scores making the end sequence more elaborate somehow.