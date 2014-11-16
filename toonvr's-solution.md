Simple solution based on the developer's solution. Can beat levels 1-14 (although it cannot consistently beat the later ones).

Also, I have no experience with JavaScript, so no fancy stuff.

`{`
    `init: function(elevators, floors) {`
        `var rotator = 0;`
        `var reorder = true;`
        `var minimalfilled = 0;`
        `var orderelevators = false;`
        
        `_.each(floors, function(floor) {`
            `floor.on("up_button_pressed down_button_pressed", function() {`
                `var i = 0;`
                `var cont = true;`
                `while(i<elevators.length && cont){`
                    `i++;`
                    `var elevator = elevators[(rotator++) % elevators.length];`
                    `if(elevator.loadFactor() == 0)`
                        `cont = false;`
                `}`
                `elevator.goToFloor(floor.level);`
            `}); `
        `});`
        `_.each(elevators, function(elevator) {`
            `elevator.on("floor_button_pressed", function(floorNum) {`
                `elevator.goToFloor(floorNum);`
            `});`
            `elevator.on("idle", function() {`
                `var middle = Math.floor(floors.length/2);`
                `var floor;`
                `if (orderelevators){`
                    `var amtfloors = floors.length;`
                    `var amtelevators = elevators.length;`
                    
                    `var indexofelevator = elevators.indexOf(elevator);`
                    `floor = Math.floor(indexofelevator*amtfloors/amtelevators);`
                    
                `} else {`
                    `floor = 0;`
                `}`
                `elevator.goToFloor(floor);`

            `});`
            `elevator.on("stopped_at_floor", function() {`
                `if (elevator.loadFactor()<minimalfilled){`
                    `elevator.goToFloor(elevator.currentFloor(),true);`
                `}`
            `});`
            `elevator.on("passing_floor", function(floorNum, direction) {`
                `var i,`
                `arr = elevator.destinationQueue;`
                `console.log("Queue " + arr);`
                `len=arr.length,`
                `out=[],`
                `obj={};`

                `for (i=0;i<len;i++) {`
                    `obj[arr[i]]=0;`
                `}`
                `for (i in obj) {`
                    `out.push(i);`
                `}`
                `//duplicates removed`
                `if(reorder){`
                `out=out.sort();`
                `var out2=[];`
                `var out3=[];`
                `if(direction == "up"){`
                    `for(i in out){`
                        `if(out[i]>floorNum){`
                            `out2.push(out[i]);`
                        `} else {`
                            `out3.push(out[i]);`
                        `}`
                    `}`
                `} else {`
                    `out = out.reverse();`
                    `for(i in out){`
                        `if(out[i]<floorNum){`
                            `out2.push(out[i]);`
                        `} else {`
                            `out3.push(out[i]);`
                        `}`
                    `}`
                `}`
                `out = out2.concat(out3);`
                `console.log("ordered " + out);`
                `}`

                `elevator.destinationQueue = out;`
                `elevator.checkDestinationQueue();`
                `});`
                        
        `});`
    `},`
    `update: function(dt, elevators, floors) {`
    `}`
`}`