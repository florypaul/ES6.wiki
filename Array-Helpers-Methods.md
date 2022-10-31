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

## forEach()
In forEach() - we pass an anonymous function. This function gets called one time for every element in an array. The forEach() method is not executed if the collection/list/array is empty, example `var colors = [];` will not execute the forEach method

this anonymous function inside forEach is called **iterator function**

`var colors = ['red', 'green', 'yellow']`

`colors.forEach(function(color){`
`console.log(color);`
`})`

`colors.forEach((color)=>console.log(color))`

`var nums = [1,2,3,4,5]`
`var sum = 0;`
`nums.forEach(function(num){ console.log(sum +=num); })`

### When to use forEach in a real application?
* Whenever we want to call a method multiple times - passing in different argument each time then consider using forEach() helper/ 
example:
1. deleting few emails from our email list in spam folder. Delete all selected emails 
emails.forEach((email)=>deleteEmail(email))
2. calculating area 
`var images = [`
  `{ height: 10, width: 30 },`
  `{ height: 20, width: 90 },`
  `{ height: 54, width: 32 }`
`];`
`var areas = [];   `
  `images.forEach(function(image){`
    `areas.push(image.height * image.width)  `
  `})`
`console.log(areas);`

## map() 
For each element in an array we run an iterator function and we stuff the result in a brand new array. Return in a map is very critical, if we don't return then map will assume undefined value.  Map is used whenever we want to modify data in list of records

### When to use map() in a real application?
* map is used for rendering lists of data

`var cars = [`
  `{model:'Honda', price:"expensive"},`
  `{model: 'Toyota', price: "so-so"}`
  `]`
`var prices = cars.map(function(car){`
 `return car.price;  `
`})`
`prices; //output ["expensive","so-so"]`

------------------------------------

Implement a 'pluck' function. Pluck should accept an array and a string representing a property name and return an array containing that property from each object. 
here cake is an array and flavour and size are properties

`var cakes = [ { flavour: 'lemon' , size: 'small' }, { flavour: 'orange', size: 'medium' }, { flavour: 'strawberry', size: 'large' }];`

`pluck(cakes, 'size');//output will be `
`["small","medium","large"]`

`pluck(cakes, 'flavour');//`
`["lemon","orange","strawberry"]`

`// pluck function`

`function pluck(array, property){`
	`var newarr = array.map(function(arr){`
	`return arr[property];`
`})`
`return newarr`
`}`
 


`// pluck function for more args`
`function pluck(array, ...args){ `
   `var newarr = array.map(function(arr){ `
     `var newpop=  args.map(function(arg){`
      `return arr[arg]   `
    `})`
    `return newpop;`
`})`
`return newarr }`
`var cakes = [ { flavour: 'lemon' , size: 'small', occ: 'bday' },`
             `{ flavour: 'orange', size: 'medium', occ: 'wed' }, `
             `{ flavour: 'strawberry', size: 'large', occ: 'party' }];`
`pluck(cakes, 'flavour', 'size', 'occ');`

## filter()
we pass the elements in the iterator function and if we get a truthy condition then that element is added to the new resulted array, if the match is false then the element is not added in resulted array
* filter returns all the elements that matches / all true
* always return the value

var product =[
{name: "orange", type: "fruit"},
{name: "cucumber", type: "vegetable"},
{name: "banana", type: "fruit"},
{name: "carrots", type: "vegetable"},
]

products.filter(function(product){
  return product.type === 'fruit';
})

### When to use filter() in a real application?
* Filter based on a particular property example- in a product list, filter all products that are of type-fruit
* Remove/delete products that are not fruits - delete data
always use a new array and push the values in it.
* for calculating in-stock veg (when price is greater than 0 and type is veg)

## find()
Find helpers purpose is to search through an array and look for a particular element in the array, as soon as the record is found  with the given criteria then find will return that element. Use just for finding a **single element**

with find we walk through every element in an array through a iterator function, function will return true or false. As soon as the match is found it function returns true and stops finding. 

Example - we are finding name with John 
`var users = [`
 `{name: 'Alex'},`
`{ name: 'John'},`
`{name: 'Bill'}`
`]`

`users.find(function(user){`
	`return user.name === "John"`
`})`
`// output - `
`{"name":"John"}`

* find can be used only to locate a unique element, like unique id, name etc. because if it finds the first match the search stops. 
example - In below example we are finding age=20. but if list has many people with age 20, find will return only the first match. 
var users = [ {name: 'Jill', age: '10'}, { name:'Bill', age: '20'}, {name:'John', age: '20'} ]
users.find(function(user){ return user.age === "20" }) 
//output - returns first match - {"name":"Bill","age":"20"}

### When to use find() in a real application?
 * Find 1 single element 
* products list - find 1 unique product item details from the list
example: We are displaying list of products on page, just name, image and more links and on click of more link we want to display complete details of that single product

so we find() the product id from the list and display details of that product

## every()
- returns boolean value
- All the elements in the array object is passed through an iterator function and based on the condition true or false is returned. 
every individual element returns either true or false and a combined true or false is returned
- example: var computer =[{ name:'hp', ram:'24'}, {name:'mac', ram:'4'}, {name:'len0va', ram:'32'}] 
if we are checking for all computers with ram > 16 
first element is true
2nd element is false
3rd element is true

then every() will combine all 3 returned val and give a final return condition
**true && false && true = false//final ans**

## some()
- returns boolean value
- some would return true if any one element matches the condition
- In the above example, some will combine all 3 val with OR operator 
**true || false || true = true//final ans**

### When to use every() and some ()in a real application?
1. For validating form fields. example In a login form - we want to check if the input boxes are not empty, if empty then display error messages

function validate(){
return this.length > 0;
}

var fields = [username, password, birthdate];

var isFormValid = fields.every(function(field){
  return field.validate();
})

if(isFormValid ){
// display error messages
}

2) To get names with age > 5
const ages = [1, 2, 10, 1];
const higherThanFive = ages.some(age => age > 5);
console.log(higherThanFive);
//Returns ---> true

## reduce()
The reduce() method reduces all the elements in an array into a single output value. The output value can be a number, object, or string. reduce() method has two arguments. The first one is a callback function and the second one is the initial value.
- in the iterator function we pass 2 variables 1, for the initial value 2, for the individual elements of array
In the below example we are assigning sum initial val = 0;

example = Finding sum of all the numbers in an array
var numbers = [10, 20, 30];
numbers.reduce(function(sum, number){
  return sum+number;
}, 0)//initial val

The reduce() method executes a reducer function for array element.
The reduce() method returns a single value: the function's accumulated result.
The reduce() method does not execute the function for empty array elements.
The reduce() method does not change the original array.

### When to use reduce() in a real application?
1. sum array of numbers
2. subtract array of numbers
3. grouping objects by properties, In an array of objects having subject and marks - we can use reduce to check how many subjects passed and how many failed. the link below has the example of code
https://javascript.plainenglish.io/5-use-cases-for-reduce-in-javascript-61ed243b8fef
4. remove duplicates in an array - https://code.tutsplus.com/articles/5-real-life-uses-for-the-javascript-reduce-method--cms-39096
5. getting max and min value from an array
6. flattening a list of arrays see example - https://code.tutsplus.com/articles/5-real-life-uses-for-the-javascript-reduce-method--cms-39096

