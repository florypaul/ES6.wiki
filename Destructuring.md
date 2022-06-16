`var expense ={`
   `type : "Business",`
   `amount : "5"`
`}`

- in ES5
 
`var type = expense.type`

`var amount = expense.amount`

- in ES6 - destructuring

`const {type , amount } = expense;`

`const { type } = expense`


this example simply means that I want to declare a variable called type
and pass it reference of type in expense  object

* the name of the variable whilst destructing **should match** the property name in the object 
* we can destructure an object and also an array

Array destructuring - order is important, in object order is not important
const companies = ['Google', 'Facebook', 'Uber'];

const [name, name2, name3, name4] = companies;

name // output Google
name2 // output Facebook
typeof name4 // output undefined

* to destructure properties we use curly braces { } and for an element we use [ ] square braces
* we can also use rest while destructuring an array
[name, ...rest] = companies;

* Array destructing - we can use in for displaying a graph where the values of x and y coordinates is sent in an array
const points = [
[4,5],
[1,10],
[0,40]
]
convert the above to an object with x and y properties
points.map(([x , y])=>{
  return {x : x, y: y}
})
// output - [{"x":4,"y":5},{"x":1,"y":10},{"x":0,"y":40}]

![image](https://user-images.githubusercontent.com/101526610/174190371-9585eed9-61d2-4001-82a7-a48a9b3f3c85.png)


### Mixing array and object destructuring
const companies = [
 {name: 'Google', location: 'Mountain View'},
 {name: 'Facebook', location: 'Menlo Park'},
 {name: 'Uber', location: 'San Francisco'},
]

// here we want to get location of first element 
const [{location}] = companies;
location //output Mountain view

