### Creating Your Own Prototypical Inheritance

* In JavaScript we have a method for creating an object with a given prototype.
Circle.prototype = Object.create(Shape.prototype);

<pre><code>function Shape() { }

Shape.prototype.duplicate = function() {
  console.log('duplicate');
};

function Circle(radius) {
  this.radius = radius;
}

Circle.prototype = Object.create(Shape.prototype);

Circle.prototype.draw = function() {
  console.log('draw');
};

let shape = new Shape();
let circle = new Circle(1);
</code></pre>

### Resetting the Constructor
* We can create object using prototype.constructor function also.
`new Circle.prototype.constructor(1)` // returns Circle object.

* When we change the `Circle.prototype` definition using `Object.create()` while prototype inheritance. We don't see `Circle.prototype.constructor` property.
* We get that property in its prototype object. But constructor is of its parent. (Shape function)
* `Circle.prototype.constructor` but here we get a `Shape` object.

**Solution:**
* Whenever, we reset the `prototype` of an object, we should also reset the constructor.
<pre><code>Circle.prototype = Object.create(Shape.prototype);
Circle.prototype.constructor = Circle;
</code></pre>

### Calling the Super constructor
<pre><code>function Shape(color) {
  this.color = color;
}

Shape.prototype.duplicate = function() {
  console.log('duplicate');
}

function Circle(radius, color) {
  Shape(color); // it didn't work, doesn't throw any error too.
  // Why above like didn't work
  // When we use new operator, three things happen, this new operator creates new empty object, and then sets `this` to 
  // point to that object. So, here we set the latest property to that new object. And finally that new object will be 
  // returned from this constructor. If you don't use new operator `this` by default will be global object.
  
  // So, here we are calling `Shape` function and by default `this` is a global object, so we set it `color` in window 
  // object. We can't use `new` operator here because it will create new object.
  // So, to fix this problem: Shape.call(this, color); // this way we call super constructor.
  this.radius = radius;
}

Circle.prototype = Object.create(Shape.prototype);
Circle.prototype.constructor = Circle;

Circle.prototype.draw = function() {
  console.log('draw');
}

const s = new Shape();
const c = new Circle(1, 'red');
</code></pre>

### Intermediate Function Inheritance
<pre><code>function Shape(color) {
  this.color = color;
}

Shape.prototype.duplicate = function() {
  console.log('duplicate');
}

function Circle(radius, color) {
  Shape.call(this, color); // it didn't work, doesn't throw any error too.
  this.radius = radius;
}

Circle.prototype = Object.create(Shape.prototype);
Circle.prototype.constructor = Circle;

Circle.prototype.draw = function() {
  console.log('draw');
}

function Square(size) {
  this.size = size
}

// these two lines are noise and we need to refactor it.
// need to write a function and wrap these lines inside it and reuse that function.
Square.prototype = Object.create(Shape.prototype);
Square.prototype.constructor = Circle;

const square = new Square(10);
const s = new Shape();
const c = new Circle(1, 'red');
</code></pre>

Solution:
<pre><code>function Shape(color) {
  this.color = color;
}

Shape.prototype.duplicate = function() {
  console.log('duplicate');
}

function extend(Child, Parent) {
 Child.prototype = Object.create(Shape.prototype);
 Child.prototype.constructor = Child;
}

function Circle(radius, color) {
  Shape.call(this, color); // it didn't work, doesn't throw any error too.
  this.radius = radius;
}

extend(Circle, Shape);

Circle.prototype.draw = function() {
  console.log('draw');
}

function Square(size) {
  this.size = size
}

extend(Square, Shape);

const square = new Square(10);
const s = new Shape();
const c = new Circle(1, 'red');
</code></pre>

* This `extend` function we called intermediate function inheritance.

### Method Overriding
* We override method that is defined in the base object.
<pre><code>Circle.prototype.duplicate = function() {
  Shape.prototype.duplicate.call(this); // to call base object method.
  console.log('duplicate the circle');
}
</code></pre>

### Polymorphism
<pre><code>function Square() { }
extend(Square, Shape);
Square.prototype.duplicate = function() {
  console.log('duplicate square');
}

const shapes = [
  new Circle(),
  new Square()
];

for (let shape of shapes) {
  shape.duplicate();
}
</code></pre>

### When to use Inheritance
* Should not use inheritance unnecessary and small project.
* We should prefer first `composition` to reuse the code.
* Avoid creating inheritance hierarchies.
* Favor **Composition** over **Inheritance**.
* In composition, we compose few objects together to create a new object.
* In JavaScript we use `mixins` to achieve `Composition`.

### Mixins
<pre><code>function mixin(target, ...sources) {
  Object.assign(target, ...sources);
}

const canEat = {
  eat: function() {
   this.hunger--;
   console.log('eating');
  }
};

const canWalk = {
  walk: function() {
    console.log('walking');
  }
};

const canSwim = {
  swim: function() {
    console.log('swim');
  }
}
function Person() { ... }
// To create the composition.
// This method is use to copy one object properties and methods to another object.
// params
// 1. target
// 2. one or more source objects.
mixin({}, canEat, canWalk);

// With constructor function
mixin(Person.prototype, canEat, canWalk);
const person = new Person();

function GoldFish() {}

mixin(GoldFish.prototype, canEat, canSwim);

const goldFish = new GoldFish();
console.log(goldFish);
</code></pre>
