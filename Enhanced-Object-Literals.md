https://github.com/JulianoPadilha/udemy/blob/master/ES6.md#:~:text=Implement%20a%20'pluck'%20function.,'yellow'%2C%20'blue'%5D%3B

Enhanced object Literals helps us refactor / write object literals in a more compact fashion 

1. If key and value have same name like url: url, then we write only url
2. if we have a key value pair of function then we can omit function keyword and colon 
example - inventoryValue: function(){
  return this.inventory
}

we can write as 
inventoryValue(){
 return this.inventory
}

example - old

`const color = 'red';`

`const Car = {`
  `color: color,`
  `drive: function() {`
    `return 'Vroom!';`
  `},`
  `getColor: function() {`
    `return this.color;`
  `}`
`};`


changing to new

`const color = 'red';`

`const Car = {`
  `color,`
  `drive(){`
    `return 'Vroom!';`
  `},`
  `getColor() {`
    `return this.color;`
  `}`
`};`

