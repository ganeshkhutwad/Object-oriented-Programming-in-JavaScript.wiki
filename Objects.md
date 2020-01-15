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

