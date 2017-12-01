I've learned little about how to read floors and elevators, so I made some direct solution:
### for #1:
```
{
    init: function(elevators, floors) {
        var elevator = elevators[0];
        elevator.on("idle", function() {
            elevator.goToFloor(0);
            elevator.goToFloor(1);
            elevator.goToFloor(2);
        });
    },
    update: function(dt, elevators, floors) {
    }
}
```
### for #2:
```
{
    init: function(elevators, floors) {
        var elevator = elevators[0];
        elevator.on("idle", function() {
            elevator.goToFloor(0);
            elevator.goToFloor(1);
            elevator.goToFloor(2);
            elevator.goToFloor(0);
            elevator.goToFloor(3);
            elevator.goToFloor(4);
        });
    },
    update: function(dt, elevators, floors) {
    }
}
```
passes at a chance about 1/2 or so.
### for #3:
```
THE SAME AS #2
```
even easier, it passes at nearly 100% percent.
### for #4:
```
{
    init: function(elevators, floors) {
        var elevator = elevators[0]; // Let's use the first elevator
        var elevator1 = elevators[1];
        // Whenever the elevator is idle (has no more queued destinations) ...
        elevator.on("idle", function() {
            elevator.goToFloor(0);
            elevator.goToFloor(2);
            elevator.goToFloor(4);
            elevator.goToFloor(6);
            elevator.goToFloor(0);
            elevator.goToFloor(1);
            elevator.goToFloor(3);
            elevator.goToFloor(5);
            elevator.goToFloor(7);
        });
        elevator1.on("idle", function() {
            elevator1.goToFloor(0);
            elevator1.goToFloor(1);
            elevator1.goToFloor(3);
            elevator1.goToFloor(5);
            elevator1.goToFloor(7);
            elevator1.goToFloor(0);
            elevator1.goToFloor(2);
            elevator1.goToFloor(4);
            elevator1.goToFloor(6);
        });
    },
        update: function(dt, elevators, floors) {
            // We normally don't need to do anything here
        }
}
```
The order doesn't mean much in fact, we just need belief to try a score times or more...
### for #5:
```
{
    init: function(elevators, floors) {
        var elevator = elevators[0]; // Let's use the first elevator
        var elevator1 = elevators[1];
        var elevator2 = elevators[2];
        var elevator3 = elevators[3];
        // Whenever the elevator is idle (has no more queued destinations) ...
        elevator.on("idle", function() {
            this.goToFloor(0);
            this.goToFloor(1);
            this.goToFloor(2);
            this.goToFloor(0);
            this.goToFloor(3);
            this.goToFloor(4);
            this.goToFloor(5);
        });
        elevator1.on("idle", function() {
            this.goToFloor(0);
            this.goToFloor(1);
            this.goToFloor(2);
            this.goToFloor(0);
            this.goToFloor(3);
            this.goToFloor(4);
            this.goToFloor(5);
        });
        elevator2.on("idle", function() {
            this.goToFloor(0);
            this.goToFloor(1);
            this.goToFloor(2);
            this.goToFloor(0);
            this.goToFloor(3);
            this.goToFloor(4);
            this.goToFloor(5);
        });
        elevator3.on("idle", function() {
            this.goToFloor(0);
            this.goToFloor(1);
            this.goToFloor(2);
            this.goToFloor(0);
            this.goToFloor(3);
            this.goToFloor(4);
            this.goToFloor(5);
        });
    },
    update: function(dt, elevators, floors) {
        // We normally don't need to do anything here
    }
}
```
Hmmmmmm.... Also belief-oriented, but we noticed the fact that ground floor has more guests, so we visit it more frequently.
**I don't know how long could this way go, but if we can make it simple, we make it simple.**