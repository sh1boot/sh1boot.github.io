---
layout: post
title: Things I would improve about Scratch
---
I've thing that stands out about structuring logic in scratch is that variables are annoying to create and manage, so one tries to avoid using them, but a lot of operations kind of need them anyway; so I'm always looking at how to golf them away.

Extra built-in operators:
* atan2() function ( (x,y) -> angle )
* min/max

Custom blocks should be able to return values.

A drop-anchor block, leaving a reference point for go-to, point-towards, distance-to, all the foreign-object sensing operations, etc.  You can solve a lot of trig with this, more intuitively than with actual trig functions.  Make it a stack so you can raise anchor at the end of a block (or don't if your block is supposed to drop and anchor).

AND and OR blocks on the shape of a bucket or list, rather than having to stack up
pairwise.  Maybe graphically rendered, with serial or parallel
connections.  Sums, too.  And right-click "negate" option on variables.

Built in "spread" effect, like scale, but origins of unconnected pieces
move without themselves changing size (useful for particle effects and
explosions and stuff like that).

Variables should be presented in container boxes, representing scope
(global, local), where you can drag them from one container to another.

Different blocks for "with screen refresh", rather than this arcane
checkbox you only see at creation.

Double-click on function blocks to go to where they're defined.  Maybe
variables too (where there's a set-var-to).

Also:
* diff-ability and revision control
* obviously lots more sprite/clone finding
* queries and iterable filters?
