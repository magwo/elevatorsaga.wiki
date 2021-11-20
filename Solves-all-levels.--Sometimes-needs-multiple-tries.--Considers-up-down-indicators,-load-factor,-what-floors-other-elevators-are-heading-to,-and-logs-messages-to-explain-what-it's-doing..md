{
    init: function(elevators, floors) {
        var upButtonFloors = [];
        var downButtonFloors = [];
        var assignedUpFloors = [];
        var assignedDownFloors = [];
        var direction = [];

        function recalc(elevator, index) {

            if (elevator.destinationDirection() == "stopped" ) {

                var assignedUpFloors = elevators
                    .filter(e => e !== elevator && e.destinationQueue.length > 0)
                    .filter(e => upButtonFloors.includes(e.destinationQueue[0]))
                    .map(e => {return e.destinationQueue[0]});

                var assignedDownFloors = elevators
                    .filter(e => e !== elevator && e.destinationQueue.length > 0)
                    .filter(e => downButtonFloors.includes(e.destinationQueue[0]))
                    .map(e => {return e.destinationQueue[0]});

                var upDestsAbove = elevator.getPressedFloors()
                    .concat(upButtonFloors.filter(e => !assignedUpFloors.includes(e) && (elevator.loadFactor() < 0.7)))
                    .filter(e => e > elevator.currentFloor());

                var downDestsBelow = elevator.getPressedFloors()
                    .concat(downButtonFloors.filter(e => !assignedDownFloors.includes(e) && (elevator.loadFactor() < 0.7)))
                    .filter(e => e < elevator.currentFloor());

                var closestDests = elevator.getPressedFloors()
                    .concat(upButtonFloors.filter(e => !assignedUpFloors.includes(e) && (elevator.loadFactor() < 0.7)))
                    .concat(downButtonFloors.filter(e => !assignedDownFloors.includes(e) && (elevator.loadFactor() < 0.7)))
                    .filter(e => e != elevator.currentFloor())
                    .sort((a,b) => Math.abs(elevator.currentFloor() - a + .1) - Math.abs(elevator.currentFloor() - b + .1));  // favor higher floors when equal distance

                var nextUpFloorAbove = -1;
                var nextDownFloorBelow = -1;
                var closestFloor = -1;
                var nextFloor = Number.MAX_SAFE_INTEGER;
                var challengeNum = Math.max(document.URL.split('=').slice(1) - 1, 0);
                var minimizeMoves = challenges[challengeNum].condition.description.includes("elevator moves or less");

                if (upDestsAbove.length > 0) nextUpFloorAbove = upDestsAbove.sort((a,b) => a-b)[0];
                if (downDestsBelow.length > 0) nextDownFloorBelow = downDestsBelow.sort((a,b) => a-b).at(-1);  
                if (closestDests.length > 0) closestFloor = closestDests[0];

                var currentFloor = elevator.currentFloor();

                if (direction[index] == "up") {
                    if (nextUpFloorAbove != -1) 
                        nextFloor = nextUpFloorAbove;
                    else if (upButtonFloors.includes(currentFloor) || downButtonFloors.includes(currentFloor))
                        nextFloor = currentFloor;
                    else if (closestFloor != -1) 
                        nextFloor = closestFloor;
                }
                else if (direction[index] == "down") {
                    if (nextDownFloorBelow != -1)  
                        nextFloor = nextDownFloorBelow;
                    else if (upButtonFloors.includes(currentFloor) || downButtonFloors.includes(currentFloor) )
                        nextFloor = currentFloor;  
                    else if (closestFloor != -1) 
                        nextFloor = closestFloor;
                }

                if (currentFloor < nextFloor) {
                    direction[index] = "up";
                }
                else if (currentFloor > nextFloor) {
                    direction[index] = "down";
                }
                else if (currentFloor == nextFloor) {
                    // set direction to pick up passengers waiting on this floor
                    if (downButtonFloors.includes(currentFloor))
                        direction[index] = "down";
                    else if (upButtonFloors.includes(currentFloor))
                        direction[index] = "up";
                }

                elevator.goingUpIndicator(direction[index] == "up");
                elevator.goingDownIndicator(direction[index] != "up");

                if (nextFloor != currentFloor && nextFloor != Number.MAX_SAFE_INTEGER 
                    && (!minimizeMoves || elevator.loadFactor() > 0.3 )) // when minimizing moves, wait for 2 or more passengers to board
                {
                    elevator.destinationQueue = [];
                    elevator.goToFloor(nextFloor);
                    elevator.checkDestinationQueue();
                    console.log("=== Elevator " + index + ": Going To Floor: " + nextFloor);
                }

                console.log("Elevator " + index + ":")
                console.log("   direction: " + direction[index]);
                console.log("   elevator.currentFloor(): " + elevator.currentFloor())
                console.log("   elevator.destinationDirection(): " + elevator.destinationDirection());
                console.log("   elevator.goingUpIndicator(): " + elevator.goingUpIndicator());
                console.log("   elevator.goingDownIndicator(): " + elevator.goingDownIndicator());
                console.log("   elevator.getPressedFloors(): " + elevator.getPressedFloors());
                console.log("   elevator.loadFactor(): " + elevator.loadFactor());
                console.log("   elevator.destinationQueue: " + elevator.destinationQueue);
                console.log("   upButtonFloors: " + upButtonFloors);
                console.log("   downButtonFloors: " + downButtonFloors);
                console.log("   upDestsAbove: " + upDestsAbove);
                console.log("   downDestsBelow: " + downDestsBelow);
                console.log("   closestDests: " + closestDests);
                console.log("   nextUpFloorAbove: " + nextUpFloorAbove);
                console.log("   nextDownFloorBelow: " + nextDownFloorBelow);
                console.log("   closestFloor: " + closestFloor);
                console.log("   nextFloor: " + nextFloor);
            }
        }

        floors.forEach((floor) => { 

            floor.on("up_button_pressed", function() {
                upButtonFloors.push(floor.floorNum());
                console.log("=== Up Button Pressed on Floor: " + floor.floorNum());
                elevators.forEach((elevator, index) => { recalc(elevator, index) });
            });

            floor.on("down_button_pressed", function() {
                downButtonFloors.push(floor.floorNum());
                console.log("=== Down Button Pressed on Floor: " + floor.floorNum());
                elevators.forEach((elevator, index) => { recalc(elevator, index) });
            });

        });

        elevators.forEach((elevator, index) => { 

            direction[index] = "up";

            elevator.on("stopped_at_floor", function(floorNum) {
                console.log("=== Elevator " + index + ": Stopped at Floor: " + floorNum);
                recalc(elevator, index);
                if (direction[index] == "up") 
                    upButtonFloors = upButtonFloors.filter(e => e != elevator.currentFloor());
                else 
                    downButtonFloors = downButtonFloors.filter(e => e != elevator.currentFloor());
            });        

            elevator.on("floor_button_pressed", function(pressedNum) {
                console.log("=== Elevator " + index + ": Passenger Pressed Floor Button: " + pressedNum);
                recalc(elevator, index);
            });

            elevator.on("idle", function() {
            });

        });

        console.clear();
    },
        
    update: function(dt, elevators, floors) {
    }
}