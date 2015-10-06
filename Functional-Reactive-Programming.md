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

Sure, continuous time can only be approximated, and the machine will use
sampling, and time will (probably) have limited precision. What's interesting
about this approach is that we could be *as precise as we want with time*, and
the rotating ball would always have a precise meaning and a smooth animation
(as smooth as the machine can provide). If we move from a machine that is twice
as fast, the animation keeps working perfectly fine because the actual time is
used in the equations, and simply renders more precisely.

We can also apply time transformations to signals, for instance, we could delay
the animation by just doing:

``` haskell
slowRotatingBall :: Signal Picture
slowRotatingBall time = rotatingBall (time / 2)
```

Definitions like this one show that we can go backwards and forwards in time,
to roll time back, and rerun a specific part of the simulation slower and with
more precision.  Not only are we transforming time here, but we are also using
a signal to create another signal.

:green_book: **Vocabulary**

> Some FRP papers call these changing values *Behaviors*, and they also
> talk about events. Do not despair, we will get to that. In the current text
> you can think of Signals as equivalent to Behaviors.

# Continuous input

Using this abstraction one can also model system input. For instance, the mouse
is **always** at some position (as long as it is plugged), even if our system
polls the mouse at a specific rate.

We can express equations based on this time-dependent mouse position, and
thus focus on their true meaning.

``` haskell
ballAtMousePos :: Signal Picture
ballAtMousePos time = translate stillBall (mousePosition time)
 where -- Config settings
       rotationRadius = ... -- pixels
```

PLACE FOR AN IMAGE

Now we would have a ball that is always where the mouse is. We can even
combine the two, and present a ball circling around the mouse:

``` haskell
ballAroundMousePos :: Signal Picture
ballAroundMousePos time = translate stillBall (x,y)
 where (mX, mY) = mousePos time
       x        = mX + rotationRadius * cos time
       y        = mY + rotationRadius * sin time
       -- Config settings
       rotationRadius = ... -- pixels
```

PLACE FOR AN IMAGE

Now, the above approach is all good, but it leaves a few open questions
(it's ok if you haven't thought about them, we forgive you):

* What happens if you ask for the mouse position 10 years in the future (or any time
in the future)? Should the system hang? Does it even make sense to ask for that?

* What happens if you ask for the mouse position 10 years in the past? Does it need
to remember all the past? Even those moments when the system was not even being
examined (in between frames)?

* Functions that do IO in Haskell have IO signatures. From their types, it is
  clear that they actually depend on (or change) the state of the world. While
  `rotatingBall` has a pure meaning for all time (it does not depend on external
  input), `ballAroundMousePos` does, but both have the same type.  What are the
  consequences and possible issues? How are testability, equational reasoning and
  referential transparency affected?
