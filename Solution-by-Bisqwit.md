This is my best solution so far. It does utilize the up and down indicators to choose which passengers to pick.

Stats in perpetual demo: after 1000s, 1.99 transported/s, avg wait time of 6.6s, max wait time of 17.7s, 9198 moves, 1987 people transported.

    {
        /* This is my (Joel Yliluoma's) solution to Elevator Saga at http://play.elevatorsaga.com/ */
        /* This code plows through all challenges from #1 to #17. However, note:
         * In challenge #6, you need to change one of the for-loops, below. (Indicated in comments.)
         * In the max-wait challenges, you may need to click Restart a few ones to get better luck.
         */
        /* Check out my programming-related YouTube channel! http://youtube.com/user/Bisqwit */
        
        init: function(elevators, floors) {
            var bot=999, top=-999, age={}, totalage=1;
            var summonUp={};  // List of floors where any elevator has been summoned to go up
            var summonDn={};  // List of floors where any elevator has been summoned to go down
    
            floors.forEach(function(f) {
                var fn = f.floorNum();
                // Find top and bottom floors (I thought there might be elevators that only go between certain floors)
                if(fn > top) top = fn;
                if(fn < bot) bot = fn;
                f.on("up_button_pressed",   function() { summonUp[fn] = true } );
                f.on("down_button_pressed", function() { summonDn[fn] = true } );
                age[fn] = 0;
            });
            
            var numElevatorsHandlingUpSummon = function(f)
            {
                var sum = 0;
                elevators.forEach(function(e) { if(e.currentTarget == f && e.goingUpIndicator()) ++sum });
                return sum
            };
            var numElevatorsHandlingDnSummon = function(f)
            {
                var sum = 0;
                elevators.forEach(function(e) { if(e.currentTarget == f && e.goingDnIndicator()) ++sum });
                return sum
            };
    
            var elevno=0;
            //elevators.pop(); // uncomment to pass challenges #6 and #7 easily
            elevators.forEach(function(e) { 
                e.goingDnIndicator = e.goingDownIndicator; // Create a function alias.
                // Keep both up & down indicators always shining. Turns out that in practice,
                // you will never want passengers to abstain from entering if the elevator is not full.
                e.elevatorNo = elevno;
                e.goingUpIndicator(true);
                e.goingDnIndicator(true);
                e.pOrder = {};  // List of floors where passengers currently want to go.
                e.currentOrigin = elevno++;  // Where we last stopped.
                e.currentTarget = -1; // Our current heading (floor number)
                e.upCost   = 0; // Cost for moving up (used for reschedulingg/direction changes)
                e.dnCost = 0; // Cost for moving down
                e.on("floor_button_pressed", function(f){ e.pOrder[f] = totalage++; });
                // reschedule: Cancel whereever the elevator is currently heading
                //             f: New floor number (-1 = choose with algorithm)
                e.reschedule = function(f)
                {
                    //console.log("Elevator " + e.elevatorNo + " rescheduled from " + e.currentOrigin + "->" + e.currentTarget + " to " + f, summoned, e.pOrder)
                    // Cancel the current target
                    e.destinationQueue = [];
                    // Calculate which passengers we would like to pick
                    // - If we have a pOrder that is above current floor, set up-indicator
                    // - If we have a pOrder that is below current floor, set dn-indicator
                    // - If we don't have any pOrders at all, set both indicators
                    var up = false, dn = false;
                    for(var order in e.pOrder)
                    {
                        if(order == f) continue;
                        if(order > e.currentFloor()) up = true;
                        if(order < e.currentFloor()) dn = true;
                    }
                    e.goingUpIndicator(up || !dn);
                    e.goingDnIndicator(dn || !up);
                    // Update direction-change costs
                    e.upCost = e.currentTarget > e.currentOrigin ? 0 : 300;
                    e.dnCost = e.currentTarget < e.currentOrigin ? 0 : 300;
                    // And set a new heading!
                    e.currentTarget = f;
                    if(f >= 0)
                        e.goToFloor(f);    // Go to this floor
                    else
                        e.trigger("idle"); // Calculate a new target
                };
                e.on("passing_floor", function(f,dir) {
                    // If we're passing by a floor, check if there's
                    // a good reason to make an unscheduled stop there
                    if(f == e.currentTarget) return;
                    if(e.pOrder[f]    // If the elevator must stop in this floor (but is currently heading some other floor)
                    || ((e.loadFactor() < (e.pOrder[f] ? 0.7 : 0.3)) // Are we likely able to pick up passengers?
                      && ( (summonUp[f] && !numElevatorsHandlingUpSummon()) // Summoned and nobody else is handling it?
                        || (summonDn[f] && !numElevatorsHandlingDnSummon())
                      )) )
                    {
                        e.reschedule(f);
                    }
                });
                e.on("stopped_at_floor", function(f) {
                    //console.log("Elevator " + e.elevatorNo + " stopped at floor "+f+"; summoned=",summoned)
                    // We have arrived at this floor.
                    if(e.goingUpIndicator()) delete summonUp[f]; // Elevator is no longer summoned here.
                    if(e.goingDnIndicator()) delete summonDn[f];
                    delete e.pOrder[f];   // Nobody aboard anymore who wants to exit here.
                    e.currentTarget = -1; // We're actually going nowhere right now.
                    e.currentOrigin = f;  // And this is our new point of origin.
                    // Either way is fine.
                    e.upCost = 0;
                    e.dnCost = 0;
                    age[f] = ++totalage;  // Age will be used to prioritize floors.
                    // Check whether some other elevator is heading to this floor
                    elevators.forEach(function(e2){
                        // They are, and it's not because they have passengers leaving there.
                        if(e2.currentTarget == f && !e2.pOrder[f]
                        && e.goingUpIndicator() >= e2.goingUpIndicator()
                        && e.goingDnIndicator() >= e2.goingDnIndicator())
                        {
                          e2.reschedule(-1);
                        }
                    });
                    // If we don't have any passengers anymore, set both indicators
                    if(!Object.keys(e.pOrder).length)
                      { e.goingUpIndicator(true); e.goingDnIndicator(true); }
                });
                e.on("idle", function(){
                    var cur = e.currentFloor(),  bestscore=-1e30, target = e.currentOrigin;
                    // Pick a target. Evaluate each floor.
                    var evaluateOrders = function(orders) { for(var order in orders)
                    {
                        // Ignore requests to go to a floor we're already in, unless we're currently moving
                        if(order == cur && e.currentTarget == -1) { continue; }
                        // Ignore requests that someone else is already handling, unless only we can
                        if(!e.pOrder[order])
                        {
                            // Check if we're closer to the target floor than whoever is handling it
                            // If we are, consider robbing the task
                            var competition = top*5;
                            elevators.forEach(function(e2){
                               // They are, and it's not because they have passengers leaving there.
                               if(e2.currentTarget == order && !e2.pOrder[order])
                                   competition = Math.min(competition, Math.abs(order - e2.currentFloor()));
                            });
                            // Ignore task if they are better equipped to deal with it
                            if(competition < Math.abs(order - e.currentFloor())) continue;
                        }
                        
                        // The score is how eager we are to take this particular floor
                        // Math.abs(order - cur)  = the distance to the current floor.
                        // totalage-age[order]    = How many ticks since someone last landed in that floor
                        // totalage-pOrder[order] = How long have customers been waiting this floor
                        var score = Math.abs(order - cur)*-10 + (totalage-age[order]);
                        if(e.pOrder[order]) score += 500*(totalage - e.pOrder[order]);
                        score -= (order > e.currentOrigin ? e.upCost : e.dnCost); // Rank direction-changes
                        if(score > bestscore) { bestscore=score; target=order; }
                    }};
                    // Consider passengers' wishes only if there are enough passengers.
                    if(e.loadFactor() > 0.0) evaluateOrders(e.pOrder);
                    // Consider summons only if we're quite empty.
                    if(e.loadFactor() < 0.8 && e.goingUpIndicator()) evaluateOrders(summonUp);
                    if(e.loadFactor() < 0.8 && e.goingDnIndicator()) evaluateOrders(summonDn);
                    // Get the highest ranking candidate, and honor it.
                    e.reschedule(target);
                });
            });
        },
        update: function(dt, elevators, floors) {
            // We normally don't need to do anything here
        }
    }