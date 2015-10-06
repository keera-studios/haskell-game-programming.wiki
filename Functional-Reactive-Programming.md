Functional Reactive Programming is an abstraction to define and operate with
*values that change over time*.

Games and interactive software produce not a one-time output, but a *continuous
output over a period of time*. Most of the time the output is determined
also by input that is provided not all at once, but progressively during the
execution.

Concepts in your program, such as the text of a widget, or the lives the player
has left, change as the program moves forward. This is true, in general, for
any part of your program that represents a changing state.

FRP is an abstraction to describe these changing values in terms of other
changing values, so that all get updated when any of them is.

:star: **Fancy language for fancy people with glasses**

> FRP aims at being **declarative** as opposed to being **operational**.  What
> this means is that you focus on *how to define a value* for all time, as
> opposed to deciding how to *update* it at any particular moment.  Meaning,
> not action.

There are two ideas captured in FRP:
* How to define *changing values* (defined in terms of other changing values), and
* how to make those values *depend on the past and the present*.

# It's all about time

FRP addresses the concerns above by introducing the idea of time. A value
that changes over time is a value that depends on time. A value that depends
on the past, depends on the other values (or itself) at previous times.
We call these changing values Signals:

Signal a = Time -> a

That is the basis of FRP. All the ideas, problems, optimisations, quirks, and
papers work on variations of that idea, on giving them precise meaning under
certain assumptions or in some environments, and on providing an efficient way
of working with those abtractions.

:star: **Remember the time**

> Remember, the keyword in Functional Reactive Programming is not *Reactive*,
> it's *Time*. Reactivity is a nice side effect of the model (and it's also the
> intended usage), but the core idea is the introduction of time in the
> equations. You can do IO-based reactive programming in Haskell without time.
>
> Many "FRP" implementations are actually F;RP, or just RP.
>
> FRP is a temporal abstraction.

## Continuous output

Let's imagine, for instance, that we want to describe continuous output. On
your computer, at any point in time, a still image is rendered on the screen.
To create an animation (as we do in games) we can just provide different
pictures at different times.

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/keera-studios/haskell-game-programming/images/The_Horse_in_Motion.jpg" width="240" />
<img src="https://raw.githubusercontent.com/wiki/keera-studios/haskell-game-programming/images/The_Horse_in_Motion-anim.gif" width="240" />
<br />
<sup><em>Photographer Eadwear Muybridge's pictures of </em>The Horse in Motion<em>, from
1878. Left, still images. Right, animation created from still images.</em></sup>
</p>

We could, of course, provide a list of frames and to be rendered at different
times, but we could also describe the image in terms of time.
For instance, a ball moving around the screen could be produced by rendering
the still picture of a ball at a different position every time. The position
**could** depend on the time:
``` haskell
rotatingBall :: Signal Picture
rotatingBall time = translate stillBall (x,y)
 where x = centerX + rotationRadius * cos time
       y = centerY + rotationRadius * sin time
       -- Config settings
       rotationRadius = ... -- pixels
```

What's interesting about this approach is that we could be as precise as we
want with time, and the rotating ball would always have a precise meaning and a
smooth, continuous animation. If we move from a machine that renders at 120 FPS
instead of the usual 60 Hz, the animation keeps working perfectly fine because
the actual time is used in the equations.

FRP is applied, in practice, as follows:

* Values that change over time are called *Signals*. Signals can be defined
  in terms of other signals, by applying functions. A signal can be evaluated
  at any particular time, and it exists for all time.

* The user's input is also a signal. Anything signal that depends on it has
  the potential to change as input progresses.

* The system's output is also a signal. Depending on the application, it can
  be a changing image (video), a changing frequency (sound), etc.

Games and interactive software are programs that produce a continuous output,
sometimes even without any input from the user, as opposed to non-interactive
command line programs, which read input, process it, produce one
output, and finish.

The are three ideas enclosed in previous sentence:
* Some software produces more than one output.
* The output at a time does not need to depend on the input at that time: it can
depent on previous input, and there may not be any input at all.
* The output can be produced at any point in time: it may be produced continuously
(or as much as we can approximate continuity with a computer), or in discrete
chunks.

# You could have invented FRP

FRP addresses the issues above in a very straightforward manner:

* The first one, by producing several outputs. This can be done by producing
a lazy list of outputs, for instance, although there are other techniques.

* The second one, by providing a stream of optional inputs. This can be
done by providing a list of optional inputs (`Maybe`), although again, there are
other techniques.

* 
Addressing the first problem can be done by producing 

