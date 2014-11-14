Below are my minimal solutions to the Elevator Crush Saga challenges.

> 78 characters **(solves 1, 6, 7, 17)**

`{init:eval,update:function(D,E,F){E[0].goToFloor(~~(Math.random()*F.length))}}`

> 103 characters **(solves 3)**

`{init:eval,update:function(D,E,F,I){I=E.length;while(I--){E[I].goToFloor(~~(Math.random()*F.length))}}}`