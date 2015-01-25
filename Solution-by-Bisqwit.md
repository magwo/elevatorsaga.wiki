# Bisqwit's elevator algorithm #

This is my best solution so far. It does utilize the up and down indicators to choose which passengers to pick.

Stats in perpetual demo: after 1000s, 1.99 transported/s, avg wait time of 6.2s, max wait time of 17.3s, 10026 moves, 1986 people transported.

Approximate success rates:

    Challenge    1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16
    Win rate    10  5 10 10 10 *1 *2 10 10 10  8  9  8  3  3  5
    out of      10 10 10 10 10 10 10 10 10 10 10 10 10 10 10 10
    Type        sp sp sp sp sp mv mv wa wa wa wa wa wa wa wa wa

*) 10/10 if the pop() is enabled.

### Explanation for the algorithm ###

Each elevator makes standalone decisions, but they may signal another elevator to change their route.

#### When idle ####

Whenever an elevator is idle, it picks a new target floor from a set of candidates. Candidates are any floors that match the following criteria:
* A passenger aboard wants to go there, or someone in that floor is summoning an elevator, and our current arrows match that request.
* Check whether some other elevators are currently heading towards that floor. If there is another elevator that is targeting this floor, and is closer to that floor than we are, and we don't have passengers exiting in that floor, discard this candidate.
* If there were no candidates, the source floor is chosen as a candidate. In the beginning of the simulation, the serial index of each elevator becomes their source floor.

##### Candidate floor ranking #####

Candidates are ranked according to fitness, in order of importance:
* If our passenger wants to exit in that floor, the longer they've been waiting, the better the fitness.
* The closer the floor is to where we are now, the better the fitness.
* The longer it has been since someone last visited that floor, the better the fitness.

The best matching candidate is chosen as a new target floor, and the elevator departs towards the target floor.

#### Departing ####

Whenever an elevator departs, the passengers' destinations are checked. If there is a destination above our current target, we light the up-arrow. If there is a destination below our current target, we light the down-arrow. If we didn't decide to light either arrow, we light both arrows.

Whether the current target is above or below our current position plays no role in the arrow choice.

#### Passing or stopping ####

Whenever a moving elevator is about to pass a floor, it checks whether to make an unscheduled stop in that floor. 
* If there is a passenger who wants to exit in that floor, make a stop.
* If an elevator has been summoned in that floor and our current arrows match that request, and no other elevator is currently heading towards that floor, and we have room in the elevator, make a stop. Maximum weight is 0.7 if we have passengers exiting in that floor; 0.3 otherwise.

If a stop is made, the current target is replaced with the new floor: the elevator changes its target while moving. This counts as a departure, and the arrow lights are recalculated.

#### Arriving ####

Whenever an elevator arrives in a floor, the current floor is set as a new source floor for that elevator. If there remain no passengers, both its arrow lights will light up (passengers will be picked up towards any direction). Additionally, if there is another elevator still heading towards this floor, and all of the following criteria are met, the other elevator is forced to cancel its current route and calculate a new one (by entering its idle state, even though it is moving).
* The other elevator is not depositing passengers in that floor.
* The other elevator doesn't have arrow-lights on that we don't also have.

### Source code ###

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
            
            var elevno=0;
            //elevators.pop(); // uncomment to pass challenges #6 and #7 easily
            elevators.forEach(function(e) { 
                e.pOrder = {};  // List of floors where passengers currently want to go.
                e.currentOrigin = elevno++;  // Where we last stopped.
                e.currentTarget = -1;        // Our current heading (floor number)
                e.upCost = 0;   // Cost for moving up (used for rescheduling/direction changes)
                e.dnCost = 0;   // Cost for moving down
                e.goingDnIndicator = e.goingDownIndicator; // Create a function alias.
                e.goingUpIndicator(true); // Start with both up & down indicators shining.
                e.goingDnIndicator(true);
                // pOrder records passengers' wishes and the time of their request.
                e.on("floor_button_pressed", function(f){ e.pOrder[f] = totalage++; });
                // reschedule: Cancel whereever the elevator is currently heading
                //             f: New floor number (-1 = choose with algorithm)
                e.reschedule = function(f)
                {
                    // Cancel the current target
                    e.destinationQueue = [];
                    // Calculate which passengers we would like to pick
                    // - If we have a pOrder that is above current floor, set up-indicator
                    // - If we have a pOrder that is below current floor, set dn-indicator
                    // - If we don't have any pOrders at all, set both indicators
                    var up = false, dn = false;
                    for(var order in e.pOrder)
                    {
                        if(order == f) continue; // Ignore the current heading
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
                // couldPickPassengers: Determine whether we could pick passengers in given floor
                e.couldPickPassengersUp = function(f, robbing)
                {
                    if(summonUp[f] && e.goingUpIndicator() && e.loadFactor() < (e.pOrder[f] ? 0.7 : 0.3))
                    {
                        // Check if some other elevator is also acting on this request.
                        var bad = false;
                        elevators.forEach(function(e2) {
                            // Even if they are, but they are farther than we are, consider robbing their task.
                            if(e2.currentTarget == f && e2.goingUpIndicator()
                            && (!robbing || e2.pOrder[f] || Math.abs(e2.currentFloor() - f) < Math.abs(e.currentFloor() - f)))
                                bad = true;
                         });
                        if(!bad) return true;
                    }
                    return false;
                };
                e.couldPickPassengersDn = function(f, robbing)
                {
                    if(summonDn[f] && e.goingDnIndicator() && e.loadFactor() < (e.pOrder[f] ? 0.7 : 0.3))
                    {
                        // Check if some other elevator is also acting on this request.
                        var bad = false;
                        elevators.forEach(function(e2) {
                            // Even if they are, but they are farther than we are, consider robbing their task.
                            if(e2.currentTarget == f && e2.goingDnIndicator()
                            && (!robbing || e2.pOrder[f] || Math.abs(e2.currentFloor() - f) < Math.abs(e.currentFloor() - f)))
                                bad = true;
                         });
                        if(!bad) return true;
                    }
                    return false;
                };
                e.on("passing_floor", function(f,dir) {
                    // If we're passing by a floor, check if there's/ a good reason to make an unscheduled stop there.
                    // However, don't rob another elevator, or the candidate scoring in idle() is for nothing.
                    if(f == e.currentTarget) return;
                    if(e.pOrder[f]    // If the elevator must stop in this floor (but is currently heading some other floor)
                    || e.couldPickPassengersDn(f,false)
                    || e.couldPickPassengersUp(f,false))
                    {
                        e.reschedule(f);
                    }
                });
                e.on("stopped_at_floor", function(f) {
                    // We have arrived at this floor.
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
                    if(!Object.keys(e.pOrder).length) { e.goingUpIndicator(true); e.goingDnIndicator(true); }
                    // An elevator is no longer being summoned here.
                    if(e.goingUpIndicator()) delete summonUp[f];
                    if(e.goingDnIndicator()) delete summonDn[f];
                });
                e.on("idle", function(){
                    var cur = e.currentFloor(),  bestscore=-1e30, target = e.currentOrigin;
                    // Pick a target. Evaluate each floor.
                    for(var f = bot; f <= top; ++f)
                    {
                        // Ignore requests to go to a floor we're already in, unless we're currently moving
                        if(f == cur && e.currentTarget == -1) { continue; }
                        // Ignore requests that someone else is already handling, unless only we can
                        if(e.pOrder[f]
                        || e.couldPickPassengersUp(f,true)
                        || e.couldPickPassengersDn(f,true))
                        {
                            // The score is how eager we are to take this particular floor
                            // Math.abs(f - cur)  = the distance to the current floor.
                            // totalage-age[f]    = How many ticks since someone last landed in that floor
                            // totalage-pOrder[f] = How long have customers been waiting this floor
                            var score = Math.abs(f - cur)*-10 + (totalage-age[f]);
                            if(e.pOrder[f]) score += 500*(totalage - e.pOrder[f]);
                            score -= (f > e.currentOrigin ? e.upCost : e.dnCost); // Rank direction-changes
                            if(score > bestscore) { bestscore=score; target=f; }
                        }
                    }
                    // Get the highest ranking candidate, and honor it.
                    e.reschedule(target);
                });
            });
        },
        update: function(dt, elevators, floors) {
            // We normally don't need to do anything here
        }
    }