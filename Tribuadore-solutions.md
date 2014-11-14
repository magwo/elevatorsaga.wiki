Below are my minimal solutions to the Elevator Crush Saga challenges.

## Challenges 1, 6, 7, 17
> 78 characters

`{init:eval,update:function(D,E,F){E[0].goToFloor(~~(Math.random()*F.length))}}`

## Challenge 3
> 103 characters

`{init:eval,update:function(D,E,F,I){I=E.length;while(I--){E[I].goToFloor(~~(Math.random()*F.length))}}}`