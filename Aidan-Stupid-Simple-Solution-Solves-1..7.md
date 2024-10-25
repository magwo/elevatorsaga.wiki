# Stupid Simple Solution

This does nothing more than go to ground on idle and then go to the next button pressed on the elevator.

Solves 1-7, some after many attempts.

```javascript
{
    init: function(elevators, floors) {
        elevators.forEach(function (elevator, index) {
            elevator.on("idle", function() { elevator.goToFloor(0); });
            elevator.on("floor_button_pressed", function(floorNum) { elevator.goToFloor(floorNum); } );
        });
    },
    update: function(dt, elevators, floors) {
    }
}
```