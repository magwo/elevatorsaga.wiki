This solution tracks the floor button states and the elevator button states and then uses the "passing_floor" event to decide whether to stop at a floor. It also makes sure that idle elevators are used efficiently.

```
{
    init: function(elevators, floors) {
        const floorPressUp = Array(floors.length).fill(false)
        const floorPressDown = Array(floors.length).fill(false)
        for (const e of elevators) {
            e.on("floor_button_pressed", function(floorNum) {
                e.goToFloor(floorNum)
            })
            e.on("stopped_at_floor", function(floorNum) {
                e.destinationQueue = e.destinationQueue.filter(d => d != floorNum)
                e.checkDestinationQueue()
                if (e.destinationQueue.length > 0 && e.destinationQueue[0] > floorNum) {
                    e.goingUpIndicator(true)
                    e.goingDownIndicator(false)
                    floorPressUp[floorNum] = false
                } else if (e.destinationQueue.length > 0 && e.destinationQueue[0] < floorNum) {
                    e.goingUpIndicator(false)
                    e.goingDownIndicator(true)
                    floorPressDown[floorNum] = false
                } else {
                    if (floorPressUp[floorNum]) {
                        e.goingUpIndicator(true)
                        e.goingDownIndicator(false)
                        floorPressUp[floorNum] = false
                    } else if (floorPressDown[floorNum]) {
                        e.goingUpIndicator(false)
                        e.goingDownIndicator(true)
                        floorPressDown[floorNum] = false
                    } else {
                        e.goingUpIndicator(true)
                        e.goingDownIndicator(true)
                    }
                }
            })
            e.on("passing_floor", function(floorNum, direction) {
                if (e.destinationQueue.includes(floorNum)) {
                    e.goToFloor(floorNum, true)
                } else if (direction == "up" && floorPressUp[floorNum] && e.loadFactor() < (1 - (1 / e.maxPassengerCount())) * 0.9 && !elevators.find(e => e.destinationQueue.includes(floorNum))) {
                    e.goToFloor(floorNum, true)
                } else if (direction == "down" && floorPressDown[floorNum] && e.loadFactor() < (1 - (1 / e.maxPassengerCount())) * 0.9 && !elevators.find(e => e.destinationQueue.includes(floorNum))) {
                    e.goToFloor(floorNum, true)
                }
            })
            e.on("idle", function() {
                closest = floorPressUp.reduce((min, isPress, idx) => (isPress || floorPressDown[idx]) && Math.abs(e.currentFloor() - idx) < Math.abs(e.currentFloor() - min) && !elevators.find(eo => eo.destinationQueue.includes(idx) && Math.abs(eo.currentFloor() - idx) <= Math.abs(e.currentFloor() - idx)) ? idx : min, 1000)
                if (closest != 1000) {
                    e.goToFloor(closest)
                }
            })
        }
        for (const f of floors) {
            f.on("up_button_pressed", function() {
                floorPressUp[f.floorNum()] = true
                for (const e of elevators) {
                    if (e.destinationQueue.length == 0) {
                        closest = floorPressUp.reduce((min, isPress, idx) => (isPress || floorPressDown[idx]) && Math.abs(e.currentFloor() - idx) < Math.abs(e.currentFloor() - min) && !elevators.find(eo => eo.destinationQueue.includes(idx) && Math.abs(eo.currentFloor() - idx) <= Math.abs(e.currentFloor() - idx)) ? idx : min, 1000)
                        if (closest != 1000) {
                            e.goToFloor(closest)
                        }
                    }
                }
            })
            f.on("down_button_pressed", function() {
                floorPressDown[f.floorNum()] = true
                for (const e of elevators) {
                    if (e.destinationQueue.length == 0) {
                        closest = floorPressUp.reduce((min, isPress, idx) => (isPress || floorPressDown[idx]) && Math.abs(e.currentFloor() - idx) < Math.abs(e.currentFloor() - min) && !elevators.find(eo => eo.destinationQueue.includes(idx) && Math.abs(eo.currentFloor() - idx) <= Math.abs(e.currentFloor() - idx)) ? idx : min, 1000)
                        if (closest != 1000) {
                            e.goToFloor(closest)
                        }
                    }
                }
            })
        }
    },
    update: function(dt, elevators, floors) {

    }
}
```