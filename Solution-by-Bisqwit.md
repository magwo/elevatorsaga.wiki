This is my best solution so far. It does utilize the up and down indicators to choose which passengers to pick.

Stats in perpetual demo: after 1000s, 1.99 transported/s, avg wait time of 6.2s, max wait time of 17.3s, 10026 moves, 1986 people transported.

Explanation for the algorithm:
* Each elevator makes standalone decisions, but they may signal another elevator to change their route.
* Whenever an elevator is idle, it picks a new target floor; a candidate.
    * Candidates are any floors that match the following criteria:
        * A passenger wants to go there.
        * Or someone has summoned the elevator there from the outside, and our current arrows match that request.
        * If summoning is the only criteria, we must have room in the elevator. Maximum weight is 0.3.
        * If summoning is the only criteria, we also check whether some other elevators are currently heading towards that floor. If there is another elevator that is closer to the target floor than we are, discard this candidate.
    * Matching candidates are ranked according to fitness:
        * The closer the floor is to where we are now, the better the fitness.
        * The longer time since someone last visited that floor, the better the fitness.
        * If our passenger wants to exit in that floor, the longer since that request was made, the better the fitness.
    * The best matching candidate is chosen as a new target floor, and the elevator starts moving towards the target floor.
    * If there were no candidates, the current source floor is chosen as a candidate. In the beginning of the simulation, the source floor for each elevator is their serial index.
* Whenever a moving elevator is about to pass a floor, it checks whether to make an unscheduled stop in that floor.
    * If there is a passenger who wants to exit in that floor, make a stop.
    * If an elevator has been summoned in that floor and our current arrows match that request, and no other elevator is currently heading towards that floor, and we have room in the elevator, make a stop. Maximum weight is 0.7 if we have passengers exiting in that floor; 0.3 otherwise.
* Whenever an elevator arrives in a floor, the summons and passenger-exits are cleared, and the current floor is set as a new source floor for that elevator. Additionally, if there is another elevator still heading towards this floor, check the following criteria. If all criteria are met, cancel that elevator's route and have it calculate a new one.
    * The other elevator is not depositing passengers in that floor.
    * The other elevator doesn't have arrow-lights on that we don't also have.
* Whenever an elevator arrives in a floor, and there remain no passengers, both its arrow lights will light up (passengers will be picked up towards any direction).
* Whenever an elevator departs, the passengers' destinations are checked. If there is a destination above our current target, we light the up-arrow. If there is a destination below our current target, we light the down-arrow. If there are no passengers, we light both arrows.

end list.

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
                e.couldPickPassengersUp = function(f, ignore_others)
                {
                    if(summonUp[f] && e.goingUpIndicator() && e.loadFactor() < (e.pOrder[f] ? 0.7 : 0.3))
                    {
                        if(ignore_others) return true;
                        // If some other elevator is already on it, don't take it
                        var sum = 0;
                        elevators.forEach(function(e2) { if(e2.currentTarget == f && e2.goingUpIndicator()) ++sum });
                        if(!sum) return true;
                    }
                    return false;
                };
                e.couldPickPassengersDn = function(f, ignore_others)
                {
                    if(summonDn[f] && e.goingDnIndicator() && e.loadFactor() < (e.pOrder[f] ? 0.7 : 0.3))
                    {
                        if(ignore_others) return true;
                        // If some other elevator is already on it, don't take it
                        var sum = 0;
                        elevators.forEach(function(e2) { if(e2.currentTarget == f && e2.goingDnIndicator()) ++sum });
                        if(!sum) return true;
                    }
                    return false;
                };
                e.on("passing_floor", function(f,dir) {
                    // If we're passing by a floor, check if there's
                    // a good reason to make an unscheduled stop there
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
                    if(!Object.keys(e.pOrder).length)
                      { e.goingUpIndicator(true); e.goingDnIndicator(true); }
                    if(e.goingUpIndicator()) delete summonUp[f]; // Elevator is no longer summoned here.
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
                        if(!e.pOrder[f])
                        {
                            // Ignore floor if there's nothing we can do there
                            if(!e.couldPickPassengersUp(f,true)
                            && !e.couldPickPassengersDn(f,true))
                                continue;
                            // Check if we're closer to the target floor than whoever is handling it
                            // If we are, consider robbing the task
                            var competition = top*5;
                            elevators.forEach(function(e2){
                               // They are, and it's not because they have passengers leaving there.
                               if(e2.currentTarget == f && !e2.pOrder[f])
                                   competition = Math.min(competition, Math.abs(f - e2.currentFloor()));
                            });
                            // Ignore task if they are better equipped to deal with it
                            if(competition < Math.abs(f - e.currentFloor())) continue;
                        }
                        
                        // The score is how eager we are to take this particular floor
                        // Math.abs(f - cur)  = the distance to the current floor.
                        // totalage-age[f]    = How many ticks since someone last landed in that floor
                        // totalage-pOrder[f] = How long have customers been waiting this floor
                        var score = Math.abs(f - cur)*-10 + (totalage-age[f]);
                        if(e.pOrder[f]) score += 500*(totalage - e.pOrder[f]);
                        score -= (f > e.currentOrigin ? e.upCost : e.dnCost); // Rank direction-changes
                        if(score > bestscore) { bestscore=score; target=f; }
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