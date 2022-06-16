### Features of an arrow function:
Helps write compact code 

const double = (number) => {
  return number * 2;
}

1. If we have single expression no need to use curly braces
const double = (number) => number * 2 

2. If there is only only argument in the argument list then we can omit the parenthesis
const double = number => number * 2 
double(8);

3. If I have no arguments then I still put empty parenthesis 
const double = () => 2 * 2 

### When to use arrow func
1. Use arrow function with the helper functions
example map() filter() etc

2. ** The use of **this** keyword in a normal function
say there is an object with name and we want to call a function inside the object to print that name. The function inside object will not point the this to main object but to the function itself thus use of this.name in the function will be undefined error

fat arrows solves the problem of this keyword, because this in arrow function will always point the parent from where it is called. 

fat arrows makes use of lexical-this pointing to the context where it is placed. 

** Fat arrow function is not always a solution - see below example works only with normal function
const profile = {
    name: 'Alex',
    getName: function(){
	    return `${this.name}`
    }
};
profile.getName();