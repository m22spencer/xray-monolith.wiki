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

* Anomaly is very cpu heavy
  * Anomaly has an issue where you pay twice if you are gpu bound. Don't be gpu bound. (This mod partially fixes it)

### How to determine cpu/gpu bound
<img width="1357" height="914" alt="this-is-useless" src="https://github.com/user-attachments/assets/10069235-a5c7-4782-a3b4-39deddd46f2e" />
