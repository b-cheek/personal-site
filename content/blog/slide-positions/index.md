---
title: "SlidePositions"
description: "A web application for exploring trombone slide positions"
summary: "A web application for exploring trombone slide positions"
date: "2026-11-14T17:41:09-05:00"
draft: false

categories: ["Software", "Music"] # Software, Music Misc
tags: ["web dev", "acoustics", "react", "d3"] # lowercase field, technology, genre, instrument etc field, technology, genre, instrument etc
series: ["SlidePositions.com"] # only set after second post belonging to a series,
# and update links to use series instead of single post

cover:
  image: "slidePositions.webp"
  alt: "SlidePositions example plot." # end with a period
  caption: "SlidePositions example plot" # no period

showToc: true
showWordCount: true
showPostNavLinks: true
showCodeCopyButtons: true
---

## What is this?

### The origins

One day in the University of South Carolina school of music, my wonderful
girlfriend Taylor and I were discussing what slide positions may be
best to perform a certain trill on bass trombone. This led me to write
a python script to determine all the possible slide positions for these notes.
I don't remember the repertoire, and don't believe my advice was
particularly useful, but I enjoyed this process and thought it would be
cool to make a more full-featured tool for this kind of workflow.

### Some more detail

This project has evolved a lot from my original python script, and there
are a few different elements I think are worth explaining.

I think I would discuss different things depending on who I am talking
to. All are interesting to me, but this is my attempt
to keep things more brief.

{{< details summary="I'm a trombonist" >}}
I have always had issues with inconsistency and contradiction in existing
slide position information, primarily with how micro-positions
are described, and in what scenarios they are specified and used.
I wanted this app to provide an answer to those questions that is more
rooted in the underlying math behind slide positions, rather than
individual experience and performance practice.
{{< /details >}}

{{< details summary="I'm a developer" >}}
There were a few things I wanted to keep in mind from the start with this.
The main offering should be a plot that shows slide positions. I set out
to design this plot in a way that is highly configurable in its inputs
and display. I wanted to design around this and control any scope creep,
so I tried to limit to a reasonable number of features that I can go deep
with rather than wide. I also wanted a composable and atomic system,
that allows for easy reference, sharing, and functionality while
requiring minimal state.
{{< /details >}}

{{< details summary="I'm neither" >}}
I find this project to be helpful in a lot of situations where I want
to understand exactly how I should/could be playing the trombone.
However, I think the driving factor of this work is being a fun way
for me to engage with the math and fine details of music and acoustics.
There are a lot of questions (at least for me) along the lines of
"I wonder how ... if ...", and this tool makes a lot of those questions
much easier to reason about and understand.
{{< /details >}}

## The research

As I said before, a key point for me is accuracy; however, there are so many
factors that go into the pitch produced by an instrument that I had to draw a
line somewhere to balance practicality. These factors are roughly as follows
in order of importance / complexity:

### The core equation

Physically, a trombone is a cylinder open at both ends. The base equation used
to represent this is:

{{< theme-svg src="./assets/length-to-freq.svg" alt="Frequency to length equation" >}}

(Fletcher & Rossing, 1998)

- _f_ = Frequency
- _n_ = Partial (harmonic) number
- _v_ = Speed of sound
- _L_ = Length of the cylinder

This is how we can exactly say what notes can be produced in a certain slide position,
and vice versa. There are some extra details with the speed of sound that we will
get to later.

### Lip bending

You may have heard that brass instruments are resonators; when you buzz your lips, they
vibrate at a certain frequency, and when we put it against the mouthpiece the
instrument will amplify that frequency.

However, we know that to play certain notes we need to change slide positions. The
goal of this is to make the instrument a length that will resonate with the frequency
we are buzzing, based on the equation above. Some notes though require a length that
the trombone can not naturally be, so in these cases sometimes players will buzz the
desired note and then make the trombone length as close to that as possible.

I decided to support this in SlidePositions because there are certain low notes like C2
that are _technically_ not playable on a typical tenor trombone (even with an F attachment),
so on plots I show a dashed line extending beyond the instrument's length with an x to
indicate the extra distance the slide would need to go that is compensated by the lip bend.

{{< figure
src="./assets/lip-bend-example.webp"
alt="Lip bend in SlidePositions."
loading="lazy"
title="Example plot with lip bend"
caption="See on"
attr="SlidePositions"
attrlink="https://slidepositions.com/plot?notesString=C3-C2%28C%29&valvesString=Bb%2FF&topSlideNote=Bb1%2B15&bottomSlideNote=E1-10&lipBendStartNote=Db2&lipBendStopNote=Bb1&title=Lip+Bend+Example&subdivision=quarter&renderMode=plot&showNoteLabels=true" >}}

{{< figure
src="./assets/lip-bend-example-zoom.webp"
alt="Lip bend (zoomed in) in SlidePositions."
width=50%
loading="lazy"
title="Lip bend display"
caption="See on"
attr="SlidePositions"
attrlink="https://slidepositions.com/plot?notesString=C3-C2%28C%29&valvesString=Bb%2FF&topSlideNote=Bb1%2B15&bottomSlideNote=E1-10&lipBendStartNote=Db2&lipBendStopNote=Bb1&title=Lip+Bend+Example&subdivision=quarter&renderMode=plot&showNoteLabels=true" >}}

### Speed of sound

This is technically not a relevant factor, but it was a significant part of the research and
I think it is worth discussing. We saw that the speed of sound is a part of that earlier
equation to determine frequency based on length. However the speed of sound can vary
depending on the temperature of the air (and humidity, CO₂, and more).
impacting that equation. Why do I say it is not a relevant factor then? Because in
SlidePositions everything is measured with respect to pitch. Two slide positions are
separated by the exact distance to go down one semitone (half step, minor 2nd, 100 cents, etc.).
As a result, changing the speed of sound to whatever we like will not impact the relative
distance between slide positions.

Another consideration that I did _not_ take is that the temperature (and thus speed of sound)
is different inside a trombone as you blow through it, compared to the air outside,
and will typically be a decreasing gradient from the mouthpiece to the end of the bell.
For the reasons stated above, I did not consider this in the calculations,
opting to use a reasonable speed of sound value (345 m/s) from UNSW's
[excellent page on brass acoustics](https://www.phys.unsw.edu.au/jw/brassacoustics.html).
This value is used sparsely elsewhere in the research of Henri Boutin, presumably
as an approximation slightly more accurate for the air inside a trombone compared
to the typical value of 343 m/s.

{{< figure
src="assets/f(t).webp"
alt="Graph of the change in resonant frequency while warming up."
loading="lazy"
title="Graph of the change in resonant frequency while warming up"
caption="Red for flow-controlled generators (flutes), black for pressure controlled (other wind instruments like trombones). Dashed lines are standard deviations. See more at the"
attr="UNSW website"
attrlink="https://www.phys.unsw.edu.au/jw/warming.html" >}}

### False tones

Now begins the things that I chose not to factor in (yet). Another technique trombonists use to play
notes in registers that their instrument will not physically resonate with is through the use of
false tones, where the instrument is made to resonate at a different harmonic than the fundamental.
This results in a note that (typically) slots a major third lower than the slide position should allow.

I still need to do some more research on this, but hopefully I can get a straight answer on how false
tones may vary depending on the tuning (full length in first position) of the instrument.

### End correction

In the [Speed of sound section](#speed-of-sound) referring to length I called it the distance
from the mouthpiece to the end of the bell. This is not entirely accurate; in reality, the true
"length" will be slightly longer than this, depending on the diameter of the tube (Fletcher & Rossing, 1998).
Since this varies between trombones, I did not consider it, especially due to
its marginal relevance to our task as discussed in the previous section.

### Manufacturing differences

In addition to end correction, internal geometry such as the mouthpiece shape, leadpipe taper, bell shape,
etc. will also lead to variation in tuning on certain harmonics. This in combination with the unique mouth
and technique of individual players account for individual factors that would be impossibly tedious to
consider. Perhaps one day I could be inspired to have some sort of system that uses video (observe slide motion)
and audio (observe tuning at certain slide lengths) to attempt to create a more complete model of tuning
for a certain individual and instrument, but that would justify its own project.

{{< figure
src="assets/impedance-variation.webp"
alt="Graph of the impedance curve for three trombones."
loading="lazy"
title="Measured impedance plots for Rath R10 (blue), R4 (red) & R9 (black)"
attr="A. Braden, Bore optimisation and impedance modelling of brass musical instruments"
attrlink="https://www.acoustics.ed.ac.uk/wp-content/uploads/Theses/Braden_Alistair__PhDThesis_UniversityOfEdinburgh_2006.pdf" >}}

## The software

### Optimal slide path calculation

The original concept of the optimal slide path was to find a path in which the slide travels the least distance possible.
The simplest decision here was to implement the [Viterbi algorithm](https://en.wikipedia.org/wiki/Viterbi_algorithm), which uses dynamic programming to efficiently
determine a most probable sequence given certain emission and transition costs. For minimum slide travel, this is a
simple transition cost based on the change in slide position.

However there are far more factors that trombonists consider when picking slide positions. For example favoring positions
that are further in on the slide, when to use the F attachment, the tempo at which the notes are played, and more.
this led to adding more complex cost functions for emission and transitions, but having multiple factors at play adds
a new complication: determining how important each is compared to each other. As more factors or "weights" need to
be considered, determining the values for these weights that satisfies what we consider "optimal" becomes
exponentially more complicated (see curse of dimensionality). So instead of picking weights manually,
I wrote a script to run a [Monte Carlo](https://en.wikipedia.org/wiki/Monte_Carlo_method) method to solve for a set of weights that satisfy our existing checks
(manually defined cases where "optimal" slide positions are fairly clear) to be used as ground truth.

Now that I have begun to use terminology such as weights, curse of dimensionality, ground truth, using machine learning
stands out as a promising solution. This is going to require an overhaul of the process that I hope to implement
alongside a few other improvements.

My to do list:

- expand ground truth data set
- implement N-best Viterbi implementation to present multiple options
- averaged [structured Perceptron](https://en.wikipedia.org/wiki/Perceptron) approach to improve algorithm tuning
- L2 regularized linear CRF ([conditional random field](https://en.wikipedia.org/wiki/Conditional_random_field)) approach to get confidence values
- tuning of implementation per user based on their own preferences

### Design

I had planned to write a few things about design decisions, but I don't
think I really did anything particularly special here. I do want to
document just a little bit of my philosophy and approach though so I
can probably look back and laugh in the future.

For most of the work, the goal is to leverage some existing tool
to write boilerplate in line with best practice. For this project
this is what that looked like:

- state / UI / routing: [React](https://react.dev/)
- component library: [Mantine](https://mantine.dev/)
- input / validation: [React Hook Form](https://react-hook-form.com/) + [Zod](https://zod.dev/)
- rendering: [D3](https://d3js.org/) + [Verovio](https://www.verovio.org/index.xhtml)

Also these days probably always worth talking about AI. I have been working on this on and
off for a while, and my usage of AI has changed throughout. Towards the start I was using pretty
much no AI, only in an advisory capacity. I was using AI significantly at work and mostly just
wanted to figure some stuff out on my own. In retrospect, having the AI actually write some more
of the "bones" of the site might have led to a better design, but eh it works. Towards the end
I used AI in a few of the places where I was not as experienced with like trying to fix more niche
D3, Verovio, or other UI bugs. I did not use AI for the logo though! I actually hand wrote the
SVG code based on a drawing. Probably not the best way to do it, but it worked for me.

{{% opinion %}}
It is ok to use AI how you like. But use forethought depending on scope, like any other tool.
{{% /opinion %}}

### Going forward

This has been a fun project and I hope to continue touching up some stuff on it as I go,
even if it is infrequent. I think the improvements to the optimal slide path will
warrant a blog post if I decide to go the full ML route (I should probably collect some more
ground truth for better naive path algorithm...). Other than that, obviously there
are lots of small improvements, but I as I mentioned above I have had some thoughts of a
tool to help identify
the tuning tendencies of instruments and players. Maybe I'll rewrite the core calculation
library a third time and use it on audio + video (mocap on the slide) so that we can
reasonably determine what the pitch should be vs. what it is. Probably pretty difficult
but I'm just spitballin' here.

## Sources

Boutin, H., Smith J. and Wolfe, J. (2020) "[‘Warming up’ a wind instrument: The time-dependent effects of exhaled air on the resonances of a trombone](https://www.phys.unsw.edu.au/jw/reprints/warming.pdf)" J. Acoust. Soc. America, 148, 1817-1823.

Braden, A.C. (2006). [Bore optimisation and impedance modelling of brass musical instruments](https://www.acoustics.ed.ac.uk/wp-content/uploads/Theses/Braden_Alistair__PhDThesis_UniversityOfEdinburgh_2006.pdf).

Fletcher, N. H., & Rossing, T. D. (1998). [The physics of musical instruments (2nd ed.)](https://csclub.uwaterloo.ca/~pbarfuss/The_Physics_of_Musical_Instruments.pdf). Springer.

\- Brayden
