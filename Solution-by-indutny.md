Does not work very well in limited moves mode.

```javascript
{
  init: function(elevators, floors) {
    var floorButtons = new Array(floors.length);
    var UP = 1;
    var DOWN = 2;
    var DISABLED = 4;
    for (var i = 0; i < floorButtons.length; i++)
      floorButtons[i] = 0;

    var freeElevators = [];
    floors.forEach(function(floor) {
      floor.on('up_button_pressed', function() {
        if (floorButtons[floor.floorNum()] & UP)
          return;
        floorButtons[floor.floorNum()] |= UP;
        summonElevator(floor);
      });

      floor.on('down_button_pressed', function() {
        if (floorButtons[floor.floorNum()] & DOWN)
          return;
        floorButtons[floor.floorNum()] |= DOWN;
        summonElevator(floor);
      });
    });

    function summonElevator(floor) {
      var elevator = freeElevators.shift();

      // All elevators busy
      if (!elevator)
        return;

      elevator.move(floor);
    }

    elevators.forEach(function(elevator, i) {
      new Elevator(elevator, i);
    });

    function Elevator(elevator, index) {
      this.proxy = elevator;
      this.dir = 0;
      this.buttons = new Array(floors.length);
      for (var i = 0; i < this.buttons.length; i++)
        this.buttons[i] = false;

      this.index = index;
      this.defaultFloor = floors[
        Math.floor((index / elevators.length) * floors.length)];

      var self = this;
      this.proxy.on('floor_button_pressed', function(floorNum) {
        if (floorNum !== self.proxy.currentFloor())
          self.buttons[floorNum] = true;
      });

      this.proxy.on('stopped_at_floor', function(floorNum) {
        floorButtons[floorNum] = 0;
        self.buttons[floorNum] = false;
      });

      this.proxy.on('passing_floor', function(floorNum) {
        self.onPassingFloor(floors[floorNum]);
      });

      this.proxy.on('idle', function idle() {
        self.onidle();
      });
    }

    Elevator.prototype.onidle = function onidle() {
      // No people - wait for a button press
      if (this.proxy.loadFactor() === 0)
        return this.onEmpty();

      // Not much people
      if (this.proxy.loadFactor() <= 0.5)
        return this.onHalfEmpty();

      this.onFull();
    };

    Elevator.prototype.updateDir = function updateDir(floor) {
      var cur = this.proxy.currentFloor();
      var floorNum = floor.floorNum();

      this.dir = floorNum > cur ? 1 : floorNum < cur ? -1 : 0;
    };

    Elevator.prototype.move = function move(floor) {
      floorButtons[floor.floorNum()] |= DISABLED;
      this.buttons[floor.floorNum()] = false;
      this.updateDir(floor);
      this.proxy.goToFloor(floor.floorNum());
    };

    Elevator.prototype.findButton = function findButton(buttons, otherButtons) {
      // Move to the closest floor button in current direction
      var currentFloor = this.proxy.currentFloor();

      // Select the direction first
      if (this.dir === 0) {
        var floor = null;
        var min = Infinity;
        for (var i = 0; i < buttons.length; i++) {
          if (!buttons[i])
            continue;
          if (buttons[i] & DISABLED)
            continue;

          var fit = i - currentFloor;

          // Boost floors with both buttons
          if (otherButtons && otherButtons[i])
            fit /= 2;

          if (Math.abs(min) <= Math.abs(fit))
            continue;

          min = fit;
          floor = floors[i];
        }

        // No floor buttons pressed - act like we are full
        if (floor === null)
          return null;

        // Button is pressed on current floor - just open the doors
        this.dir = min < 0 ? -1 : min > 0 ? 1 : 0;
        if (this.dir === 0)
          return floor;
      }

      // Find closest floor in the direction
      for (var j = 0; j < 2; j++) {
        for (var i = currentFloor;
             i < buttons.length && i >= 0;
             i += this.dir) {
          if (!buttons[i])
            continue;
          if (buttons[i] & DISABLED)
            continue;

          // Check that direction matches
          if (buttons[i] !== true) {
            if (this.dir > 0 && !(buttons[i] && UP))
              continue;
            if (this.dir < 0 && !(buttons[i] && DOWN))
              continue;
          }

          return floors[i];
        }

        // Swap the direction
        this.dir = -this.dir;
      }

      // No match
      this.dir = 0;
      return null;
    };

    // Modes

    Elevator.prototype.onEmpty = function onEmpty() {
      this.dir = 0;

      // Move to the closest floor button
      var floor = this.findButton(floorButtons);
      if (!floor)
        return freeElevators.push(this);

      this.move(floor);
    };

    Elevator.prototype.onHalfEmpty = function onHalfEmpty() {
      // Move to the closest floor button in current direction
      var floor = this.findButton(floorButtons);
      if (!floor)
        return this.onFull();

      this.move(floor);
    };

    Elevator.prototype.onFull = function onFull() {
      // Move to the closest elevator button in current direction
      var floor = this.findButton(this.buttons, floorButtons);

      // Stupid passengers
      if (!floor)
        return this.onEmpty();

      this.move(floor);
    };

    Elevator.prototype.onPassingFloor = function onPassingFloor(floor) {
      var button = floorButtons[floor.floorNum()];
      if (button === 0)
        return;
      if (button & DISABLED)
        return;

      // The direction should match (if any is present)
      if (this.dir > 0 && !(button && UP))
        return;
      if (this.dir < 0 && !(button && DOWN))
        return;

      // Full elevator
      if (this.proxy.loadFactor() > 0.5)
        return;

      // Stop!
      this.proxy.destinationQueue.unshift(floor.floorNum());
      this.proxy.checkDestinationQueue();
      floorButtons[floor.floorNum()] |= DISABLED;
    };
  },
  update: function(dt, elevators, floors) {
    // We normally don't need to do anything here
  }
}
```