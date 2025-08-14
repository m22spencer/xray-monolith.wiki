### Common misinformation
* PiP halves fps

  PiP does not halve fps, the framelimiter has a bug that sets your PiP framerate to half of your target framelimit.

* PiP renders the game twice

  * Base Anomaly PiP executes the game logic twice, and part of the rendering twice. Many things are not rendered. It has a moderate gpu cost, and an extreme cpu cost.
  * This mod moves PiP to R4 (the renderer). It seeks to remove the duplicated logic and rendering phases.

* Anomaly only uses one core
  * Anomaly is multithreaded, and places several items on background threads. (Physics/HOM/Audio/etc)

* Anomaly always maxes out one core
  * Anomaly framelimiter is busy-wait, not sleep based.  If enabled, one core will always be tied up, but is not being used.