### Rest
To accept infinite number of arguments.

function add(...numbers){}
add(1,2,3,4,5,6)

When to use Rest

- when getting arguments count to a function is unknown
function product(...numbers) {  
  return numbers.reduce(function(acc, number) {
    return acc * number;
  }, 1)
}
product(1,2,3)

### Spread
* To join 2 arrays together [...arr1, ...arr2, ...arr3] // it's flattening the arrays together
* In React when we update data with newly added form val
setUser([...users, {name: name, id: id }]);
* use instead of concat method

### We can mix Rest and Spread together.
function unshift(array, ...rest) {
  return [...rest, ...array];
}
