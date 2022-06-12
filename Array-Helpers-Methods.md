## Array Helper Methods 
- helps in avoiding writing manual **for** loops
- we write less code
- we don't have to write the complete logic


1. forEach
2. Map
3. filter
4. find
5. every
6. some
7. reduce

### forEach
In for each we pass an anonymous function. This function gets called for every element in an array. The forEach() method is not executed for empty elements.

this anonymous function inside forEach is called **iterator function**

`var colors = ['red', 'green', 'yellow']`

`colors.forEach(function(color){`
`console.log(color);`
`})`

`colors.forEach((color)=>console.log(color))`




