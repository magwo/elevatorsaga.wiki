The global scheduler algorithm is a "dream" I had long ago, and this game finally gave me the medium to test it out! The algorithm's performance metrics were measured on level 17 to yield:

Elapsed Time: 1000s
Transport / sec: **2.46**
Avg wait time: 12.4 sec
Max wait time: 36.9
Moves: 6216

**Algorithm concept:**
Model the behavior of an elevator as a graph and assign costs to navigation of the elevator.  Using a simple BFS-style command & conquer, each elevator finds an individual optimal plan.  This plan is periodically updated as new requests arrive (either on-board the elevator or on the floors).  An elevator is assigned request by a higher level arbiter.  This arbiter evaluates which elevator will endure the least cost to take on any new requests before making a judgement call.

Even though this algorithm works pretty well... It's quite dumb.  In fact, it'd probably be BAD in the real world given my current heuristics.  There are circumstances in which an individual can get stuck on an elevator indefinitely (but that's ok because it's not part of the metrics :P).  With some fine heuristic tuning and adjustments to the elevator modeling steps, this could be on hell of an algorithm.

But until then... Enjoy :)

`
TEST
`