 # challenge one
## read the documentation of elevatorsaga first 
### Try to understand how elevatorsaga works
///start here

`{
    init: function(elevators, floors) {
        // Apply logic to every elevator in the fleet
        elevators.forEach(function(elevator) {
            
            // 1. When a passenger inside the elevator presses a button
            elevator.on("floor_button_pressed", function(floorNum) {
                elevator.goToFloor(floorNum);
            });

            // 2. When the elevator has nothing to do, send it to the ground floor
            elevator.on("idle", function() {
                elevator.goToFloor(0);
            });
            
            // 3. Optional: Stop at floors where people are waiting
            // This ensures the elevator picks people up on the way
            elevator.on("passing_floor", function(floorNum, direction) {
                // Add logic here if you want to stop mid-journey
            });
        });

        // 4. When a floor button is pressed (Up or Down)
        floors.forEach(function(floor) {
            floor.on("up_button_pressed down_button_pressed", function() {
                // Find the first idle elevator or just assign to the first one
                elevators[0].goToFloor(floor.floorNum());
            });
        });
    },

    update: function(dt, elevators, floors) {
        // Usually stays empty
    }
}`


