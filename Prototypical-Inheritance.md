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
