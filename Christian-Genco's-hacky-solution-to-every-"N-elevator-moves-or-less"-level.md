![illustration of this code being run](http://i.imgur.com/2zpxyhj.gif)

Alternate title: [The Chinese Subway](https://www.youtube.com/watch?v=xG-meaGqg-M)

This algorithm only uses the first elevator, waits ten seconds before moving (so the queue at every floor fills up), then moves up and down stopping at each floor.

In practice it beats the "N elevator moves or less" levels with considerable margin to spare.

```javascript
{
    init: function(elevators, floors) {
        // first, wait ten seconds for the queues to fill up on each floor
        setTimeout(function(){
            // use only the first elevator
            var e = elevators[0];
            
            // ...and open up its doors on the ground floor
            e.goToFloor(0);
            
            var direction = 1;
            e.on('idle', function(){
                // are we on the top floor? go down
                if(e.currentFloor() >= floors.length - 1) direction = -1;
                
                // are we on the ground floor? go up next time
                if(e.currentFloor() <= 0) direction = 1;
                
                // go to the next floor!
                e.goToFloor(e.currentFloor() + direction);
            });
        }, 10000);
    },
    update: function(dt, elevators, floors) {}
}
```