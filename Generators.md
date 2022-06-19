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
* Array helpers like map() and forEach do not work in generators. We can only use for..of loop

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
![image](https://user-images.githubusercontent.com/101526610/174502025-aa0976ed-3758-4a3c-8b41-1928c3568ef3.png)
                                                             
* Generators works perfectly with for .. of loop. 
so every single time inside our generators we yield a value it creates a single run of our for..of loop and all yield values are added to the myColors array. .next() is not required with for of loop

![image](https://user-images.githubusercontent.com/101526610/174502035-dd7abe9e-62e8-4979-b13a-d870cb1001b8.png)

* We can build up objects that will iterate through any type of data structure. 
* We can use generators to iterate through any data structure that we want.

### Generators can be used to iterate through an array or an object or any type of data structures.
                                                                             
Example: 'we only want to interate2 through the diff employees'
`const engineeringTeam = {`
  `size: 3,`
  `department: 'UI',`
  `lead: 'Jill',`
  `manager: 'Alex',`
  `engineering: 'Dave'`
`}`

`function* TeamIterator(team){`
  `yield team.lead;`
  `yield team.manager;`
  `yield team.engineer;`  
`}`

`const names= [];`
`for(let name of TeamIterator(engineeringTeam)){`
  `names.push(name);`
`}`
`names;`

![image](https://user-images.githubusercontent.com/101526610/174502359-634094b5-c18e-4542-8d3a-f270fae86ff4.png)

### Delegation of generators
Practical example - including testing team member names as well
 
* yield* inside a generator function will let the code know to execute yield statements from another generator function 

![image](https://user-images.githubusercontent.com/101526610/174502780-91f460d3-061b-48e0-bf21-43e149c63b61.png)

// Output - 
["Jill","Alex","Dave","Amanda","Bill"]

### Symbol.iterator with generator
* A tool that teaches objects how to respond to a for..of loop
* Just like the yield* (yield star) syntax, symbol.iterator is a key that tells for..of loop how to iterate the given object. This is also called key interpolation 
 
![image](https://user-images.githubusercontent.com/101526610/174503126-be78b9d6-4b0f-4054-93a6-1cc6f27ae5b6.png)

Some refactoring 

![image](https://user-images.githubusercontent.com/101526610/174503325-1558d30f-fde2-468f-8380-c6868f7de3a5.png)

### When would we use generators                                                 
Trees - parent node and children nodes and then that children nodes having their child or children's

Reddit.com example - post having root comment and child comment etc
comment section in reditt.com

* Find all the users or authors from a given thread
` 'Tree data structure'`
`'------------------------'`
`class Comment {`
  `constructor(content, children) {`
    `this.content = content;`
    `this.children = children;`
    
  `}`
`//syntax of Symbol.iterator in a class`
  
  `*[Symbol.iterator](){`
    `yield this.content;`
    `for (let child of this.children){`
      `yield* child;`
    `}`
  `}`
`}`

`const children = [`
    `new Comment('good comment',[]),`
    `new Comment('bad comment',[]),`
    `new Comment('mehs',[]),`
  `];`

`const tree = new Comment('Great post!', children);`


`'--------------'`
 `'----generator function to iterate through this tree---'`

`const values = [];`
`for(let value of tree){`
  `values.push(value);`
`}`
`'------list of all the comments---------'`
`values;`

![image](https://user-images.githubusercontent.com/101526610/174503931-674dfc16-ee64-4dff-aeab-58b98cbcfcf0.png)
