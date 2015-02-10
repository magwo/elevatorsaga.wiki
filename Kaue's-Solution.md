* For level 17
* Each elevator is fair (ie no starvation), always goes all the way up before going down (and vice-versa), unless, of course, there is no need to go all the way
* Using direction lights to avoid picking up too many people
* Load balancing using the modulo operator (it is more effective than 'least loaded')
* Local scheduling (ie not global)

```javascript
{
    init: function(elevators, floors) {
        var floorTotal = floors.length;
        var elevatorTotal = elevators.length;
        var goingUp = []; // elevator -> boolean (up = true)
        var isDestination = [];  // elevator -> floor -> boolean (up = true)
        
        for (var i = 0; i < elevatorTotal; i++) {
            goingUp[i] = true;
            isDestination[i] = [];
            for (var j = 0; j < floorTotal; j++) {
                isDestination[i][j] = [];
                isDestination[i][j][false] = false;
                isDestination[i][j][true] = false;
            }
        }
        
        for (var i = 0; i < elevatorTotal; i++) {
            var closure = function(elevator, index) {
                return function(floorNum) {
                    // console.log('=> floor_button_pressed: ' + floorNum + ' elevator: ' + index);
                    isDestination[index][floorNum][floorNum > elevator.currentFloor()] = true;
                    // console.log('end floor_button_pressed elevator:' + index + '\n\n')
                }
            }
            var elevator = elevators[i];
            elevator.on("floor_button_pressed", closure(elevator, i));
        }
        
        for (var i = 0; i < floorTotal; i++) {
            var closure = function(floor, name, goingUp) {
                return function() {
                    var floorNum = floor.floorNum();
                    // console.log('=> ' + name + ': ' + floorNum);
                    var minLoadIndex = 0;
                    for (var j = 1; j < elevatorTotal; j++) {
                        if (elevators[j].loadFactor() < elevators[minLoadIndex].loadFactor() ||
                            (elevators[j].loadFactor() == elevators[minLoadIndex].loadFactor() &&
                             Math.abs(elevators[j].currentFloor() - floorNum) < Math.abs(elevators[minLoadIndex].currentFloor() - floorNum))) {
                            minLoadIndex = j;
                        }
                    }
                    // console.log('\n\n\n========\n');
                    // console.log('minLoadIndex: ' + minLoadIndex);
                    // isDestination[minLoadIndex][floorNum][goingUp] = true;
                     isDestination[floorNum % elevatorTotal][floorNum][goingUp] = true;
                    // isDestination[(floorNum + 1) % elevatorTotal][floorNum][goingUp] = true;
                    // isDestination[(floorNum + 2) % elevatorTotal][floorNum][goingUp] = true;
                    // console.log('end ' + name);
                }
            }
            floors[i].on("up_button_pressed", closure(floors[i], 'up_button_pressed', true));
            floors[i].on("down_button_pressed", closure(floors[i], 'down_button_pressed', false));
        }
        
        for (var i = 0; i < elevatorTotal; i++) {
            var closure = function(elevator, index) {
                return function() {
                    console.log('=> idle elevator: ' + index);
                    var current = elevator.currentFloor();
                    var done = false;
                    var next = -1;
                    isDestination[index][current][goingUp[index]] = false;
                    // isDestination[index][current][true] = false;
                    // isDestination[index][current][false] = false;
                    console.log('isDestination: '); console.log(isDestination[index]);
                    for (var iteration = 0; iteration < 3 && !done; iteration++) {
                        console.log('iteration: ' + iteration);
                        console.log('goingUp: ' + goingUp[index]);
                        console.log('current: ' + current);
                        if (goingUp[index]) {
                            for (next = current + 1; next < floorTotal && !done; next++) {
                                console.log('next: ' + next)
                                console.log('isDestination[next]:' + isDestination[index][next][goingUp[index]]);
                                if (isDestination[index][next][goingUp[index]]) {
                                    done = true;
                                    break;
                                }
                            }
                            if (!done) {
                                goingUp[index] = false;
                                current = floorTotal;
                            }
                        } else {
                            for (next = current - 1; next >=0 && !done; next--) {
                                console.log('next: ' + next)
                                console.log('isDestination[next]:' + isDestination[index][next][goingUp[index]]);
                                if (isDestination[index][next][goingUp[index]]) {
                                    done = true;
                                    break;
                                }
                            }
                            if (!done) {
                                goingUp[index] = true;
                                current = -1;
                            }
                        }
                    }
                    console.log('goingUp: ' + goingUp[index]);
                    console.log('next: ' + next)
                    
                    if (next == -1 || next == floorTotal) {
                        next = index % floorTotal;
                    }
                    
                    elevator.goingUpIndicator(goingUp[index]);
                    elevator.goingDownIndicator(!goingUp[index]);
                    if (elevator.currentFloor() == floorTotal - 1 || next == floorTotal -1) {
                        elevator.goingDownIndicator(true);
                    }
                    if(elevator.currentFloor() == 0 || next == 0) {
                        elevator.goingUpIndicator(true);
                    }
                    
                    if (next != -1) {
                        elevator.goToFloor(next);
                    }
                    // console.log('end idle elevator: ' + index + '\n\n');
                }
            }
            var elevator = elevators[i];
            elevator.on("idle", closure(elevator, i));
        }
    },
    update: function(dt, elevators, floors) {
        // We normally don't need to do anything here
    }
}
```

