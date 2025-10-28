# Tutorial6
In this tutorial, we’ll practice working with prototypes and the constructor function by creating 2-D points. Each point will have two co-ordinates, x and y.

## Task1
*The file you upload to gradescope should be named pointConstructorSolution.js*

In this task, we’ll try to understand the concept of the constructor function by comparing it with the ‘manual’ creation of an object based on a prototype.
  
- Create a template object to be used as a prototype for the point objects and give it the name PointPrototype
--- The prototype object should contain two properties to represent the x and y co-ordinates and a method that print those components in the proper format
--- The print method would need to access the other properties using the “this” keyword.

- Create a function that takes the values for the real and imaginary components as arguments and returns an object based on the PointPrototype initialized with the given values. 
--- Give this function the name createPoint
--- Don't change the code that creates and prints the points

- Create a constructor function that would be used with the new keyword to create point objects that would work the same way.
--- When you get to create the print method from within the constructor function you still need to access the x and y co-ordinate properties using the “this” keyword.
--- Use the constructor function with the new keyword to create similar point objects and print them.

## Task 2
*The file you upload to gradescope should be named pointFunctionSolution.js*

Change the Point constructor function so that it includes midpoint and scaleTo method that would take another point number as an object and return a point that's the result of applying the corresponding operation on the current object (accessed using this operator) and the object sent as an argument.

The midpoint method should take a point object as a parameter. In the equation below, we refer to the points in the first point object (the one from which the function is being called) as x1, y1, and the ones from the parameter object as 
x2, y2. The function should return a point object with coordinates:
- x = (x1 + x2)/2
- y = (y1 + x2)/2 

The scaleTo method should take a point object as a parameter. In the equation below, we refer to the points in the first point object (the one from which the function is being called) as x1, y1, and the ones from the parameter object as x2, y2. The function should also take a second parameter scalingFactor we'll refer to as s below. The function should return a point object with coordinates:

- x = x1 + (x2 - x1)*s
- y = y2 + (y2 - y1)*s
