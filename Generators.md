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
* inside the generator function we use **yield** function
* when we call the generator/execute our code we called it with .next() property which returns false first then second time when called returns true
*

Example: Story of walking on the side walk then getting in the store with money to buy food, then walking back to the side walk  with groceries. 

`function* shopping(){`
`//stuff on the sidewalk`
`// walking down the sidewalk`

`// go into the store with cash (exiting from sidewalk and going to store is done with the yield keyword)`
 `const stuffFromStore = yield 'cash';`

`// walking back home on the sidewalk`

`return stuffFromStore;`
`}`

`//stuff inside the store`
`const gen = shopping();`
`(1st call) gen.next(); // leaving our house`
`gen.next('groceries'); // leaving the store with groceries/ transition to go back on the sidewalk and we resume the function back again where yield is called and this time it will yield with groceries `
                                                            
Practical example:                                                               
*Generators were perfectly with for .. of loop. 


Generators are iteration through an array or an object
