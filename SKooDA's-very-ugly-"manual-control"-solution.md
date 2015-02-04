# SKooDA's very ugly "manual control" solution
## Howto use
Just mouse click to place, where you want to call elevator.

## Why is this so ugly
This code is very ugly, so lazy to clean it and to do it right way. **Don't judge me :)**

## Code
```javascript
 {
    init: function(elevators, floors) {
        var shafts = [];
        
        var create = function(htmlStr) {
            var frag = document.createDocumentFragment(),
                temp = document.createElement('div');
                temp.innerHTML = htmlStr;
            while (temp.firstChild) {
                frag.appendChild(temp.firstChild);
            }
            return frag;
        }
        
        var worlds = document.getElementsByClassName('innerworld');
        var world = worlds[0];
        var elevator = elevators[0]; // Let's use the first elevator
        
        for (f = (floors.length - 1); f >= 0; f--) {
            shafts[f] = [];
            for (e = 0; e < elevators.length; e++) {
                shafts[f][e] = {hilight: function(f, e) {
                                    var element = document.getElementById("shaft-"+f+"-"+e);
                                    element.style.border = "1px solid red";
                                }
                               };
                fragment = create('<div id="shaft-'+f+'-'+e+'" style="background: rgba(222,222,222,0.'+f+'); position: absolute; z-index: 999; width: 44px; bottom: '+ f*50 +'px; height: 50px; left: 200px" onClick="world.elevators[0].goToFloor('+f+'); this.style.border=\'none\';"></div>') 
                world.insertBefore(fragment, world.childNodes[0]);
                var el = document.getElementById("shaft-"+f+"-"+e);
          
            }
        };
        
        elevator.on("floor_button_pressed",function(floorNum) {
            shafts[floorNum][0].hilight(floorNum,0);
        });
        
    },
    update: function(dt, elevators, floors) {
        // We normally don't need to do anything here
    }
}
```