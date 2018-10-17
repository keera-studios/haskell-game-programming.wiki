You can put together a simple game in Haskell in just a few hours. This page contains
examples of Haskell games written using different techniques, from good-old imperative
IO code to FRP.

## Board Game Scaffold

The [board game scaffold](../blob/master/examples/board-game-scaffold) is a good starting point for diving into game programming. It contains
 * a [game structure description](../blob/master/examples/board-game-scaffold/docs/game-structure.md) that shows how all our games are structured. Why you should read it? The document will tell you.
 * [tasks](../blob/master/examples/board-game-scaffold/docs/tasks.md) that can be used as starting points including theory and practice for building your own game.
 * [source code](../blob/master/examples/board-game-scaffold/src) and a [README](../blob/master/examples/board-game-scaffold/README.md) to run the board game scaffold.

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/keera-studios/haskell-game-programming/images/board-game-scaffold-screenshot.png" width="400">
</p>

This game combines the following features:
* SDL 2
* Input/Output (Mouse events)
* Functional Programming

## Raindrops

[Raindrops](../blob/master/examples/raindrops/) is a game in which you need to
collect things as they drop from the sky. The more you collect, the faster they
drop. The game has no final level. How far can you go?

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/keera-studios/haskell-game-programming/images/raindrops-screenshot.png" width="400">
</p>

This game combines the following features:
* SDL 1.2
* Wiimote support
* Imperative programming
* Basic physics

## Haskanoid

[Haskanoid](http://github.com/ivanperez-keera/haskanoid) is an implementation
of breakout (Arkanoid) in Haskell. It combines the following features:

* SDL 1.2 (graphics and audio)
* Wiimote and kinect support
* Functional Reactive Programming
* Basic Physics

<p align="center">
<img src="https://raw.githubusercontent.com/ivanperez-keera/haskanoid/master/screenshots/desktop.png">
</p>
