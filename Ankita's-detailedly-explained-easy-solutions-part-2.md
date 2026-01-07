9# 4-5
{
    init: function(elevators, floors) {
        // The init function is empty; all logic is handled in the update loop.
    },
    update: function(dt, elevators, floors) {
        /* 1. COLLECT REQUESTS
           Creates an array 'arr' of all floors where a button (Up/Down) was pressed.
           - Up-calls are stored as positive integers: [1, 2]
           - Down-calls are stored as negative integers: [-1, -3]
           This allows the code to track the INTENDED direction as well as the floor number.
        */
        var arr = floors.filter(f => f.buttonStates.up).map(f => f.floorNum())
                  .concat(floors.filter(f => f.buttonStates.down).map(f => -1 * f.floorNum()));

        /* 2. DISTANCE FUNCTION
           Calculates absolute distance between two floors, 
           ignoring the "negative" sign used for down-calls.
        */
        var ds = (a, b) => Math.abs(Math.abs(a) - Math.abs(b));

        /* 3. PROCESS ELEVATORS
           - Sorts elevators: Biggest elevators (maxPassengerCount) are processed first.
           - .map() runs the logic for every elevator (e) in the array.
        */
        elevators.sort((a, b) => b.maxPassengerCount() - a.maxPassengerCount()).map((e, i) => {

            // Get current floor and the list of buttons pressed INSIDE the elevator.
            var [curr_floor, pressed] = [e.currentFloor(), e.getPressedFloors()];
            
            /* 4. DETERMINE DIRECTION
               Looks at the last pressed internal button to see if the elevator 
               is generally heading up (1), down (-1), or is idle (0).
            */
            var dir = Math.sign(pressed.filter(f => f != curr_floor).pop() - curr_floor) || 0;

            /* 5. FILTER ELIGIBLE FLOORS
               - If idle (dir == 0): All floor calls (arr) are possible.
               - If moving: Only pick up people calling from floors in the current direction 
                 of travel (e.g., if moving up, ignore people calling to go down).
            */
            var add = dir == 0 ? arr : arr.filter(el => 
                Math.sign(el) == dir && [dir, 0].includes(Math.sign(Math.abs(el) - curr_floor))
            );

            /* 6. CAPACITY CHECK
               If the elevator is more than 50% full (loadFactor >= 0.5), 
               it ignores new floor calls ('add' becomes empty) and only 
               focuses on the 'pressed' floors (dropping people off).
            */
            var possible_options = (e.loadFactor() < 0.5 ? add : []).concat(pressed);

            /* 7. FIND NEAREST DESTINATION
               Uses .reduce() to find the floor in 'possible_options' 
               that is mathematically closest to the current floor.
            */
            var floor = possible_options.reduce((m, f) => ds(curr_floor, m) < ds(curr_floor, f) ? m : f, Infinity);

            /* 8. EXECUTE MOVE
               If a valid floor is found:
               - Update indicators (Up/Down lights).
               - Move to the absolute floor number.
               - Remove that floor from the global 'arr' so other elevators don't go there.
            */
            if (isFinite(floor)) {
                // e.stop() clears the current queue so it can be replaced by the single best floor.
                arr = e.stop() || arr.filter(e => e != floor);
                e.goingDownIndicator(dir <= 0).goingUpIndicator(dir >= 0).goToFloor(Math.abs(floor));
            }
        })
    }
}
