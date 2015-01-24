This is my independently crafted solution, written without reading anyone else's solutions.

To copy the format from [[Solution-by-yk11]], this solution reached level 17 (perpetual demo);
after 1200s, converged on 1.99 transported/s, avg wait time of 6.9s and max wait time of 20.0s, and 11827 moves (roughly 10 moves/s). 2386 people transported.

On second run-through (to be also compatible with stats on [[Cheng's-Solution-(Balanced-Benchmarks)]]), after 1000s, 1.99 transported/s, avg wait time of 6.8s, max wait time of 19.8s, 10197 moves, 1991 people transported.

    {
        /* This is my (Joel Yliluoma's) solution to Elevator Saga at http://play.elevatorsaga.com/ */
        /* This code plows through all challenges from #1 to #17. However, note:
         * In challenge #6, you need to change one of the for-loops, below. (Indicated in comments.)
         * In the max-wait challenges, you may need to click Restart a few ones to get better luck.
         */
        /* Check out my programming-related YouTube channel! http://youtube.com/user/Bisqwit */
        init: function(elevators, floors) {
            var top=-1; var bot=999;
            var upOrder={}, dnOrder={};
            var age={}, totalage=0;
            
            for(var fi=0; fi<floors.length; ++fi) (function(f) {
                var fn = f.floorNum();
                // Find top and bottom floors
                if(fn > top) top = fn;
                if(fn < bot) bot = fn;
                f.on("up_button_pressed",   function() { upOrder[fn] = fn; } );
                f.on("down_button_pressed", function() { dnOrder[fn] = fn; } );
                age[fn] = 0;
            })( floors[fi] );
    
            //console.log("top = "+top+", bot = "+bot);
            // NOTE: Change this elevators.length into 1 for challenge #6
            for(var ei=0; ei<elevators.length; ++ei) (function(e) { 
                var pOrder = {}, curdir=0;
                // Keep both up & down indicators always shining. Turns out that in practice,
                // you will never want passengers to abstain from entering if the elevator is not full.
                e.goingUpIndicator(true);
                e.goingDownIndicator(true);
                // goTo: Register a new target
                e.goTo  = function(f, now) {
                    var cur = e.currentFloor();
                    //console.log("goto " + f, pOrder,dnOrder,upOrder);
                    if(f != cur) { if(f < cur) curdir=-1; else curdir=1; }
                    e.goToFloor(f, now);
                    // There's a promise we will go to this floor, so delete it
                    delete pOrder[f];
                    delete upOrder[f];
                    delete dnOrder[f];
                };
                e.on("floor_button_pressed", function(num){ pOrder[num]=num; });
                e.on("passing_floor", function(f,dir) {
                    //return; // Uncomment for challenge #17
                    if(pOrder[f] || (e.loadFactor() < 0.3 && (
                                      (/*dir=="up" &&*/ upOrder[f])
                                   || (/*dir=="down" &&*/ dnOrder[f]) )))
                    {
                        e.goTo(f, true);
                    }
                });
                e.on("stopped_at_floor", function(f) {
                    // Are we at top floor? We are going down next.
                    var cur = e.currentFloor();
                    if(cur == top) curdir = -1;
                    if(cur == bot) curdir = 1;
                    // We have arrived at this floor.
                    age[f] = ++totalage;
                });
                e.on("idle", function(){
                    var cur = e.currentFloor(),  bestscore=999, target=-1;
                    //console.log("cur="+cur, pOrder);
                    // Pick a target. Check each floor first.
                    var orders = [pOrder,upOrder,dnOrder];
                    if(e.loadFactor() >= 0.5) orders = [pOrder]; // too full
                    for(var oi in orders) {
                    for(var order in orders[oi])
                    {
                        if(order == cur) { /*bestscore=0; target=order;*/ continue; }
                        // The score (really penalty) is the distance to the current floor
                        var score = (1+Math.abs(order - cur)) * 8;
                        if(curdir != 0 && (curdir > 0) != (order > cur)) score += 120; // Orders to change direction are ranked low
                        score += age[order]; // Comment this line out for challenge #17 (perpetual)
                        if(score < bestscore) { bestscore=score; target=order; }
                    } }
                    // Now get the highest ranking candidate, and honor it
                    if(target != -1) e.goTo(target); else e.goTo(cur, true);
                });
            }) ( elevators[ei] );
        },
        update: function(dt, elevators, floors) {
            // We normally don't need to do anything here
        }
    }