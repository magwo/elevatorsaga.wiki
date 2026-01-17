# Solutions

Post your programs for elevator control here! Please create a new page for your solution and link to it from here.

## Simple solutions

Programs with simple behaviour, typically less than 20 lines long.

* [[Developer testing solution|developer-testing-solution]] Used when developing elevatorsaga.
* [[Twentyliner|Twentyliner]] Complete solution for all 18 challenges in 20 lines of code
* [[Tribuadore solutions|tribuadore-solutions]] (v 0.9) Minimal solutions for each challenge.
* [efouts solution](https://gist.github.com/efouts/0cbbfa125519ef83b27d) Passes all challenges, some may take a few tries.
* [bschne solution](https://github.com/bschne/elevator-saga/blob/master/elevatorsaga.js) Simple event-driven solution built around a few basic rules, solves challenges one through twelve.
* [Basic Solution](https://github.com/magwo/elevatorsaga/wiki/Basic-Solution). Only solves challenges 1..4, but does show use of most of the API, including multiple floors and elevators, and direction indicators, and can be used as a basis of a more complex solution.
* [Aidan Stupid Simple Solution](https://github.com/magwo/elevatorsaga/wiki/Aidan-Stupid-Simple-Solution-Solves-1..7) Only solves 1..7 , but only adds 2 lines of code to the base layout.

* [[Ankita's detailedly explained easy solutions]] 
will get updates everyday with detailed explanation 
* [[Ankita's detailedly explained easy solutions part 2]] part with 4 - 5
* [[Ankita's detailedly explained easy solutions part 3]] #challenge 6



## Complex solutions

More advanced solutions here.

* [[pierrebai's solution|pierrebai's solution]] solves all levels. Sometimes requires multiple tries. On perpetual challenge: average 12.2s, max 40.1s.
* [[Good but can't beat all levels|Good-Ai(cannot-complete-all-levels)]]
* [[swiss chris' solution|swiss-chris'-solution]] Solves all levels 1 thru 18 (struggles with some)
* [_O(log(n))_-competitive solution](https://github.com/bgwines/elevator-saga)
* [Solution with working lights!|nichampagne's Solution](https://github.com/magwo/elevatorsaga/wiki/nichampagne's-Solution-w--Working-Lights!)
* [[Global Scheduler solution|Ariel's-Global-Scheduler]] (v 1.0)
* [[DeSjoerd solution|Solution-by-DeSjoerd]] (v 0.9)
* [[toonvr's solution|toonvr's-solution]] (v 1.2)
* [[Hacky solution to every "N-elevator moves or less" level|Christian-Genco's-hacky-solution-to-every-"N-elevator-moves-or-less"-level]] (v 0.1)
* [kballenegger's solution](https://gist.github.com/kballenegger/e275a99d50de2ee07f97)
* [[aonsager's solution|aonsager's-solution]]
* [indutny's solution](https://gist.github.com/indutny/b717bff602dd205b52c1)
* [[Alber70g's solution|Solution-by-alber70g]]
* [MarkusMattinen's solution](https://github.com/MarkusMattinen/elevatorsaga-solutions) (includes benchmarks for all challenges)
* [tasuk's solution](https://github.com/tasuk/elevatorsaga-solver) Worse than Markus Mattinen's solution.
* [benjamg's solution](https://github.com/magwo/elevatorsaga/wiki/All-puzzle-solution-by-@benjamg-%28struggles-with-2,-5-and-16%29) for 1 to 16
* [[yk11's solution|Solution-by-yk11]] for all levels
* [marado's solution](https://github.com/marado/elevator-saga-solutions/) for 1-12
* [[Cheng's Solution|Cheng's Solution (Balanced Benchmarks)]] with balanced benchmarks for level 17
* [[Bisqwit's solution|Solution-by-Bisqwit]] for all levels
* [Dustin's Solution](https://gist.github.com/dustinbarnes/7944c85e24011105c7c9)
* [Jayswain's solution](https://github.com/jayswain/elevator_saga_solution) for 1 - 7
* [Filype Pereira's solution](https://gist.github.com/fpereira1/cda14faa0cef65530b9f) for 1 - 7
* [jstnlef's solution](https://github.com/jstnlef/elevator-saga) for most levels
* [xoqem's solution](https://github.com/xoqem/ElevatorSagaSolution) for all levels (though not optimized for number of moves)
* [AzizHarrington's Solution](https://github.com/AzizHarrington/elevatorsaga/blob/master/solutions.js) Levels 1-12 
* [[paulhart's relatively naive solution|paulhart's relatively naive solution (all challenges)]]
* [Eric's Solution](https://github.com/ericdorsey/elevatorsaga) for levels 1-7
* [Markavian's Solution](https://github.com/magwo/elevatorsaga/wiki/Markavian's-Solution) for all levels, with a mode switch
* [Kaue's Solution](https://github.com/magwo/elevatorsaga/wiki/Kaue's-Solution) for level 17; each elevator is fair (ie no starvation); using direction lights; load balancing using the modulo operator (it is more effective than 'least loaded'); local scheduling.
* [jacqt and dvdhsu](https://github.com/jacqt/elevatorbot); for level 17. Basic solution that works surprisingly well on problem 17. Elevators go from 0 to 20 to 0 to 20 repeatedly
* [kisPocok's Solution](https://gist.github.com/kisPocok/50deb558c941552b04c8) for level 0-12; with Hungarian comments.
* [Xavi's solution](https://bitbucket.org/xavist/elevator-saga-solution): working direction lights, trying to model what I think is the right behaviour without going too crazy, works pretty well on most challenges
* [Tony's solution](https://github.com/tonym128/ElevatorSaga): Here's my initial solution it can solve 1 - 11 but struggles on 6 and 10 quite a lot. Basic idea is when a request comes in choose the least busy elevator based on queue. If you're passing a floor that is in the queue, stop at it on the way and remove it.
* [akadrac's solution](https://github.com/akadrac/elevatorsaga): Solves all levels bar 13
* [Bentheax's solution](https://github.com/bentheax/elevator_saga): Solves levels 1-9 and 16+. Dead zone in the middle is due to not optimizing for max wait time. Working towards it.
* [ophermit's solution](https://github.com/magwo/elevatorsaga/wiki/ophermit's-solution-without-direction-indicators.) (without direction indicators)
* [vibby’s proposal](https://gist.github.com/vibby/19dcc6192c04ed7839458f2924a8bb18): Does not solve 13 to 15, but best (as far as I have seen) for long term stats ;) Transported: 3006, Elapsed time:2016s, Transported/s:1.49, Avg waiting time:12.0s, Max waiting time:34.4s, Moves:21299
* [brunneng’s solution](https://github.com/brunneng/elevatorsaga): In Challenge #19, Avg waiting time after 6000 transported people: 10.9s (anybody less?)
* [Brandon's solution](https://github.com/magwo/elevatorsaga/wiki/Brandons-Hacked-together-answer-that-works-in-85-lines-of-code): Hacked together answer that works for all cases in 85 lines of code
* [Brandon's Solution v.2](https://github.com/magwo/elevatorsaga/wiki/Brandons-Solution-v2.0): shorter version of previous implementation
* [onozaty's solution](https://github.com/onozaty/elevator-saga-solution/blob/master/README.md): This code cleared all Challenges.  
[Challenge #19 when 10000 people were transported] Transported/s: 1.50, Avg waiting time: 10.9s
* [Kate Rose Morley’s solution](https://github.com/KateRoseMorley/elevator-saga-solution): An educational solution, with a clearly structured algorithm accompanied by extensive documentation. Achieves a long-term average waiting time of 11.8 seconds on the perpetual demo while keeping the maximum waiting time to around 40 seconds.
* [Kabosu’s solution](https://github.com/xiangzhengmao/elevator-saga): Simple but works on every level (<60 lines).
* [Zac Todd Solution](https://github.com/magwo/elevatorsaga/wiki/Zac-Todd-Solution): Direction and capacity based queueing.
* [wwboy6's Solution](https://github.com/magwo/elevatorsaga/wiki/wwboy6's-Solution). Event Driven. Solve all levels (Require many tries for level 13-15)
* [jamy015's solution](https://gist.github.com/jamy015/f11a00ca7aa0e3bb0b6a8e79d42530b8): can beat levels 1-11, sometimes after trying your luck a few times.
* [Altairchen's solution](https://github.com/cyclonemagnum/Solution-for-elevatorsaga): can beat challenge=18
* [qwertzguy's solution](https://github.com/magwo/elevatorsaga/wiki/qwertzguy's-solution): beats all levels, relies on "passing_floor" event, 75 lines of code.


## "Thinking Out of the Box" solutions

Programs that bend the rules.

* [santrancisco solution](https://github.com/magwo/elevatorsaga/wiki/Haxor_matrix_frustrated) Result of frustration so I hacked the matrix.
* [SKooDA's Solution](https://github.com/magwo/elevatorsaga/wiki/SKooDA's-very-ugly-%22manual-control%22-solution) for ** manually controlled ** game
* [somejeff's **healthy** solution](https://github.com/magwo/elevatorsaga/wiki/somejeff's-**healthy**-solution): Take the stairs!