# Why not just take the stairs! 
In exchange for never waiting for an elevator, everyone just chooses to take the stairs.
Every flight up gets a bit more challenging.

Challenges likely to fail:
* 5: With 5 flights, some people just take took long
* 10 & 17: I doubt that many people could travel up to that many flights that quick
* 18: This challenge is the real toss up.

``` javascript
{
    init: function(elevators, floors) {
        
        // Draw some stairs
        $(".floor").each(function (i) {
           $(this).append($(`<svg width="49" height="49" xmlns="http://www.w3.org/2000/svg"><path d="${i%2?'M0 49 V40 H9 V31 H18 V22 H27 V13 H36 V4 H45':'M49 49 V40 H40 V31 H31 V22 H22 V13 H13 V4 H4'}" stroke="white" fill="none" stroke-width="2"/></svg>`));
        });
       
        User.prototype.takeTheStairs = function(floor, destinationFloorNum) {

            this.spawnTimestamp = world.elapsedTime; // Reset Wait time: No one really waits for the stairs
            
            this.speed = this.speed || Math.random()+1; // how fast can the User travel up the stairs
            const upDirection = floor.level<destinationFloorNum; // direction of travel
            const nextFloorNum = upDirection ? floor.level+1 : floor.level-1;
            const nextFloorObj = floors.find(f=>f.level==nextFloorNum);
            // cosmetic
            const leftToRight = (upDirection&&floor.level%2) || (!upDirection&&floor.level%2); 
            const offset = upDirection?0:leftToRight?20:-20; 
            // walk across the floor
            this.moveToOverTime((leftToRight?70:140) + offset,floor.getSpawnPosY(),1,linearInterpolate ,()=>{
                  if(upDirection) {
                      // slow down every flight UP, because we all get a bit more tired
                      this.speed+=Math.random()
                  }
                  // walk up or down the stairs
                  this.moveToOverTime((leftToRight?120:90) + offset,nextFloorObj.getSpawnPosY(),this.speed ,coolInterpolate,()=>{
                      if(nextFloorNum==destinationFloorNum) {
                        this.handleStairExit(destinationFloorNum)
                      } else {
                        this.takeTheStairs(nextFloorObj, destinationFloorNum);
                      }
                })  
            })  


        }
        // Override:  Don't push the elevator button! Take the stairs!
        User.prototype.appearOnFloor = function(floor, destinationFloorNum) {
            this.moveTo(null,floor.getSpawnPosY())
            this.takeTheStairs(floor, destinationFloorNum);
        };
        
        
        User.prototype.handleStairExit = function(floorNum) {
            this.trigger("exited_elevator"); // for the world to count it as Transported
            this.moveToOverTime(this.x + 100, null, 1 + Math.random()*0.5, linearInterpolate, () => {
                this.removeMe = true;
                this.trigger("removed");
            });

        };
    },
    update: function(dt, elevators, floors) {
    }
}
```