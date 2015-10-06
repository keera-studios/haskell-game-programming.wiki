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

