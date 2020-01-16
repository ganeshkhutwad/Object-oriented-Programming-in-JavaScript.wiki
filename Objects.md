### Object Literals
* Object literal is a simple way to define an object.
* But we can also define an object using factories and constructors.

<pre><code>const circle = {
  radius: 1,
  location: {
    x: 1,
    y: 1
  },
  draw: function() {
    console.log('draw');
  }
}

circle.draw(); // draw
</code></pre>

### Factories
* Object literal syntax is not a good way to create an object and duplicate it if this object has at least one method.
* If an object has one or more methods, we say that object has behavior, like a person that can do different things, so it has behavior.
* In such case, we should use factories or constructor.

<pre><code>function createCircle(radius) {
  return {
    radius,
    draw: function() {
     console.log('draw');
    }
  }
}

const cirlce = createCircle(1);
circle.draw() // draw
</code></pre>

### Constructors
<pre><code>function Circle(radius) {
  this.radius = radius;
  this.draw = function() {
    console.log('draw');
  }
}

const another = new Circle(1);

When we use `new` operator here, 3 things happens
* It creates new empty object.
* It will set `this` to point to that object.
* And finally it will return that object from `Circle` function.

another.draw(); // draw
</code></pre>

### Constructor Property
* Every object in JavaScript has a property called `constructor` and that references the function that was used to construct or create an object.

Example:
`console.log(another.constructor) // Circle{}`
`console.log(Circle.constructor) // Object`

Note: When we create an object using object literal syntax then internally JavaScript uses Object constructor function to create that object.

Example:
`let x = {};`
Here, JavaScript internally convert above code into:
`let x = new Object();`

### Functions are Objects
* Functions are first class objects in a JavaScript.
<pre><code>function Circle() {}
Circle.name // "Circle"
Circle.length // 1
Circle.constructor // Function() {}
</code></pre>

<pre><code>function Circle() {
  this.radius = radius;
}

This code convert into

const Circle = new Function('radius', `
this.radius = radius;
`);
</code></pre>

<pre><code>const another = new Circle(1);
internally convert into:
Circle.call({}, 1);
</code></pre>

### Value vs Reference Types
* In JavaScript we have two categories of types.
1. Value Types (Primitive)
  Number
  String
  Boolean
  Symbol
  undefined
  null

2. Reference Types
  Object
  Function
  Array

**Pass By Value**
<pre><code>let x = 10;
let y = x;
x = 20;
console.log(x); // 20
console.log(y); // 10
</code></pre>

**Pass By Reference**
<pre><code>let x = { value: 10 };
let y = x;
x.value = 20;
console.log(x); // { value: 20 }
console.log(y); // { value: 20 }
</code></pre>

### Adding/Removing Properties
* Sometimes we need to add or delete properties run time from an object.

<pre><code>function Circle(radius) {
this.radius = radius;
this.draw = function() {
console.log('draw');
}
}

const circle = new Circle(10);
circle.location = { x: 1 };
console.log(circle);

// another way: bracket notation.
circle['location'] = { x: 1 };
// But this notation is useful
// when we want to access property dynamically.
const propertyName = 'location';
circle[propertyName] = { x: 1 };

// another use when we are using property name which is not a valid identifier
const propertyName = 'center location';
circle[propertyName] = { x: 1 };

// to delete an property.
delete circle['location'];

### Enumerating Properties
* Sometimes you need to iterate over or enumerate properties in an object. We can do that using a for-in loop.
<pre><code>for(let key in circle) {
console.log(key, circle[key]); // print key and values.
}

// to get keys only
Object.keys(circle); // returns array of keys

// to get values
Object.values(circle) // returns array of values.

// to check object has a property.
if ('radius' in circle) {
console.log('Circle has radius.');
}

### Abstraction and Private properties and methods.
* We should hide the details and complexity and shows only essentials.

<pre><code>function Circle(radius) {
  this.radius = radius;
  this.defaultLocation = { x: 0, y: 0 };  // problem
  this.computeOptimumLocation = function() {
    // ...
  } // problem

  this.draw = function() {
    this.computeOptimumLocation();
    console.log('draw');
  }
}
</code></pre>

<pre><code>function Circle(radius) {
  this.radius = radius;
  let defaultLocation = { x: 0, y: 0 };  // private property
  let computeOptimumLocation = function() {
    // ...
  } // private function.

  this.draw = function() {
    computeOptimumLocation(); // closure...
    console.log('draw');
  }
}
</code></pre>

### Getters and Setters
<pre><code>function Circle(radius) {
  this.radius = 10;
  let defaultLocation = { x: 0, y: 0 };
  this.draw = function() {
    console.log('draw');
  }
  
  // for setter and getter
  Object.defineProperty(this, 'defaultLocation', {
    get: function() {
      return defaultLocation;
    },
    set: function(value) {
      if (!value.x || !value.y) {
         throw new Error('Invalid location.');
      }
      defaultLocation = value;
    }
  });
}

const circle = new Circle(10);
circle.defaultLocation = 1; // throws an error.
circle.draw(); // draw
