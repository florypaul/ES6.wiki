* With classes Object prototypal inheritance problem is solved.              
  `function Car(options){`
     `this.title = options.title`
   `}                                                     `
  `Car.prototype.drive = function() { return "something" }`

if we create a new object Toyota and it wants all the methods of Car then we do as below:

`function Toyota(options){`
`Car.call(this, options)  // hooking Car into Toyota             `
`this.color = options.color;`
`}`
for inheriting Car drive() method
`Totyota.prototype = Object.create(Car.prototype);`
`Toyota.prototype.constructor = Toyota;`

`const toyota = new Toyota({color: 'red', title: 'Daily Driver'})`
`totyota.drive();`

------
* New way of writing Car class                                                  
`class Car {`
   `constructor({title}){`
   this.title: title
`}`

`drive(){`
 `return `
`}`
`}`
`const car = new Car({title: 'Toyota'});`
`car;`
`car.drive();`


----------------------------------
* New way of defining Toyota class and inheriting Car class

`class Totyota extends Car(){`
`constuctor(options){`
`super(options); // calling Car constructor method`
 `this.color : options.color;`
`}`

`honk(){`
`return 'beep';`
`}`
`}`

`const toyota = new Toyota({color : 'red'});`
`toyota.honk();`
`toyota.drive();`

* Classes are not absolute solution, we are still using prototypal inheritance
* Classes **extends** other classes for inheritance 
* constructor() - is used to initialization or setup
A constructor is a special function that creates and initializes an object instance of a class. In JavaScript, a constructor gets called when an object is created using the new keyword. The purpose of a constructor is to create a new object and set values for any existing object properties.

* super() method means to use the constructor() method of the extended class. When calling super method pass the constructor method arguments to super as well. No destructuring in super

### When to use classes
Use when you want to create reusable components

Examples:    Create Monster class, Initialize health to 100 and receive name as an object  

Create a subclass of Monster called Snake, snake should have a bite method and the only argument to this method is another instance of Snake, instance of Snake that is passed in should have their health deducated by 10                                                                      

`class Monster {`
  `constructor(options){`
      `this.health= 100;`
      `this.name = options.name`
  `}`
`}`
`const monster =  new Monster({name: "Jane"}`
`)`
`monster;`

`class Snake extends Monster(){`
 `constructor(options){`
  `super(options)`
`}`
  `bite(snake){`
    `return snake.health -=10;`
  `}`
`}`

`const snake2 = new Snake ({name: 'Frank'})`
