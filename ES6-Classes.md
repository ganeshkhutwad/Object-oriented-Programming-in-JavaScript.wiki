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

### Hoisting
* In JavaScript, there are two ways to define functions.
1. Function Declaration
`function sayHello() { ... }`
Function Declaration are hoisted.
2. Function Expression
`const sayHello = function() { ... }`
Function Expression never be hoisted.

* We can define classes using declaration or an expression syntax.
1. Class Declaration
`class Circle {}`

2. Class Expression
`const Circle = class {}`

Note: Classes never be hoisted.

*Always prefer class declaration syntax.

### Static Methods
* In classical object oriented languages, we have two types of methods.
1. Instance Methods
2. Static Methods.

1. Instance Method
<pre><code>class Circle {
  constructor(radius) { this.radius = radius; }
  
  // Instance method
  // Because this method is available on an instance of a class which is an object.
  draw() { ... }
}
</code></pre>

2. Static Method
* Static methods are available on the class itself and not the object instance.
* We often use them to create utility functions that are not specific to a given object.
<pre><code>class Circle {
  constructor(radius) { this.radius = radius; }
  draw() { ... }
  
  // static method
  **static** parse(str) { ... }
}

// calling static method using Class itself.
Circle.parse();
</code></pre>

* Example is Math functions. Such as Math.min, Math.max etc.*

### The `this` Keyword
<pre><code>const Circle = function() {
  this.draw = function() { console.log(this); }
};

const c = new Circle();

// method call.
c.draw(); // Circle {draw: f};

const draw = c.draw;

// function call.
draw(); // Window {}
}
</code></pre>

** When we enable `strict mode`, if you call a method as a function, `this` by default will no longer point to the `global` object and it will be set to the `undefined`. And the reason for this is to prevent us from accidentally modifying the global object.**

* How `this` behaves in ES6 class.
<pre><code>class Circle {
  draw() { console.log(this); }
}

const c = new Circle();
const draw = c.draw;
draw(); // undefined.
</code></pre>

* We have received `undefined` because by default body of classes are executed in `strict` mode.

### Private Members Using Symbols
* To implement abstraction, we use `private` properties and methods.
<pre><code>class Circle {
  constructor(radius) { this.radius = radius; }
}
</code</pre>

** How to implement private properties and methods when using ES6 classes **
** Ans: ** There are basically `three` different approaches.
1. Using _ (underscore) as a naming convention ( not a good approach)
<pre><code>class Circle {
  constructor(radius) { this._radius = radius; }
}
</code</pre>
* But we can still access the radius outside because it is just a convention.

2. Symbols to implement private properties and methods.
* Symbol is a unique identifier.

<pre><code>const _radius = Symbol();
class Circle {
  constructor(radius) {
   this[_radius] = radius;
  }
}
</code</pre>

* With symbol we don't have direct access to `_radius or radius` property.
* But still we can access its value if you want

<pre><code>const c = new Circle(1)
const key = Object.getOwnPropertySymbols(c)[0];
console.log(c[key]); // 1
</code></pre>

* To implement private method
We can use computed property name concept for it.
<pre><code>const _draw = Symbol();
class Circle {
  [_draw]() {}
}
</code></pre>

### Private Members Using WeakMaps
* A WeakMap is essentially a dictionary where keys are objects and values can be anything.
* And reason we call them WeakMaps is because the keys are weak.
* So if there are no references to these keys, they will be garbage collected.
<pre><code>
const _radius = new WeakMap();
const _move = new WeakMap();
class Circle {
  constructor(radius) { 
    _radius.set(this, radius);
    _move.set(this, function() {
       console.log('move', this); // here `this` is undefined.
       // to use `this` value we can use arrow function instead of regular function.
    });
  }
 
  draw() {
   _move.get(this)();
    console.log(_radius.get(this)); // value of the radius property.
  }
}

const c = new Circle(1);
</code></pre>

* Technically, we can access this radius private property if we can get access to this weakMap but through modules we can hide them.

** Why are we using separate WeakMap for each property or method?
** Why don't we create just one WeakMap for all the private members?

**Example:**

<pre><code>const privateProps = new WeakMap();
privateProps.set(this, {
  radius: radius,
  move: () => { ... }
});
</code></pre>

**Ans: ** We can follow above approach but it is quite polluted and not a good approach.
But if you want, you can use it.

For better and readable code, we can use separate WeakMap for each property or method.

### Getters and Setters

<pre><code>const _radius = new WeakMap();
class Circle {
  constructor(radius) { _radius.set(this, radius); }
  
  // getter method.
  get radius() {
    return _radius.get(this);
  }

  // setter method.
  set radius(value) {
    if (value <=0) throw new Error('Invalid radius');
    _radius.set(this, value);
  }
}
</code></pre>

### Inheritance

<pre><code>class Shape {
  constructor(color) { this.color = color; }
  move() { console.log('move'); }
}

class Circle extends Shape {
 constructor(color, radius) { 
   // compulsory to call super here 
   super(color);
   this.radius = radius
 }
  draw() { console.log('draw'); }
}

const c = new Circle('red', 1);
</code></pre>

### Method Overriding

<pre><code>class Shape {
  move() { console.log('shape'); }
}

class Circle extends Shape {
  move() {
    super.move();
    console.log('circle move');
  }
}

const c = new Circle();
c.move();
</code></pre>
