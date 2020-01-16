### ES6 Classes
<pre><code>class Circle {
  // body of the class

  // use to initialize an object.
  constructor(radius) {
    this.radius = radius;
    this.move = function() {} // will not be a part of prototype chain.
  }

  draw() {
    console.log('draw');
  }
}

const c = new Circle(1);
</code></pre>

* If you don't want a method to end up on the prototype, then you need to define it in the constructor.

`typeof Circle // "function"`
