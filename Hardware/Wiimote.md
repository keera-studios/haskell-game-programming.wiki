WiiMotes are Nintendo's Wii console remote controllers.

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/keera-studios/haskell-game-programming/Hardware/wiimote.png">
</p>

They communicate with the Wii console (or with your computer)
using Bluetooth.

On Linux, the library CWiid provides comprehensive support for
many Wii devices[<sup>**1**</sup>](#Footnotes).

Hcwiid is a library that provides bindings for CWiid. While the capabilities of
[Hcwiid](https://github.com/ivanperez-keera/hcwiid) are behind those of CWiid
or its newer fork, the API provided is enought to use Wiimotes, access button,
infrared and accelerometer information.

In this section we will learn how to:
* Create a Haskell program that connects to a Wiimote.
* Poll the wiimote regularly for the information we are interested in.
* Present that information on the screen.
* Process the information to obtain more sophisticated and useful data.

At the end of this chapter you should be able to use a Wiimote to control the
games and examples provided in others lessons (eg. [SDL1]), and to create a
Haskell application that uses a Wiimote to interact with it. In chapter
[[Examples]] we will see how to create a small game and enable wiimote support.

:exclamation: **Portability**

> Currently cwiid is only available for Linux. If your game uses wii, consider
> allowing an alternative input method (if possible), and disabling all
> wii-related code on Windows and MacOSX. See
> [Haskanoid](https://github.com/ivanperez-keera/haskanoid) for an example of
> how to use the C preprocessor and cabal flags to implement conditional wii
> support for different OSs.

# Installation

To write Haskell programs with Wiimote support, you need a linux computer,
the cwiid development library and hcwiid. On Ubuntu, all you need to do is

``` bash
$ sudo apt-get install libcwiid-dev
$ cabal install hcwidd # Better to do it in a sandbox
```

# Contribute!

* As you can see, the hcwiid bindings are very incomplete. If you have a wiimote,
please improve wii support for Haskell and send a pull request to the 
[github project](https://github.com/ivanperez-keera/hcwiid).

* Wiimote support is currently only available on linux. Consider writing a
  small version of the bindings for a cross-platform wii library. See [this
wiki](http://wiibrew.org/wiki/Wiimote/Library) for a list of existing
libraries.

# Footnotes

1. From the [Wiibrew project](http://wiibrew.org/wiki/Wiimote/Library#Linux_CWiid): *"While
the original library ceased to be developed around 2010, in 2011 it has been forked
by the Linux Laptop Orchestra (L2Ork) project (http://l2ork.music.vt.edu) and
has since been upgraded to provide comprehensive support for all Nintendo brand
Wii controllers, including Wiimote, Nunchuk, MotionPlus, Classic, Wii Fit
board, and the newer version of the Wiimote with MotionPlus Inside."*
