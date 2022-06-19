### for... of loop
* Iterating through an array of data
* Used to display data, summing up of numbers

`const colors = ['red', 'green', 'blue'];`
`for(let color of colors){`
  `console.log(color);`
`}`
//output will be red,green,blue

`const numbers = [1,2,3,4];`
`let total = 0;`
`for(let number of numbers){`
  `total += number;`
`}`
`total // output 10`

### Generators
* A generator is a function that can be entered and exited multiple times
*  Normally when we run a function, it executes returns a value and done!
* With generators , we can run some code, return a value and then go right back into the function at the same place that we left it.
* Two ways of writing generator functions
1. function* numbers(){ }
2. function *numbers(){ }



Example:                                                                  



Generators are iteration through an array or an object
