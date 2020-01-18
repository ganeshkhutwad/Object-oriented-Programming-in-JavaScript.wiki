### Modules

* We should split our code into multiple files and we called that files a module.

**Benefits of Modules**
1. Maintainability
2. Reuse
3. Abstract

Example:

##### circle.js
<pre><code>
const _radius = new WeakMap();

export class Circle {
  constructor(radius) {
    _radius.set(this, radius);
  }
  
  draw() {
    console.log('Circle with radius ' + _radius.get(this));
  }
}
</code></pre>

##### main.js
<pre><code>
import { Circle } from './circle';
const c = new Circle(10);
c.draw();
</code></pre>

##### Modules in ES5
* We didn't have ES5 in JavaScript. So, different solutions emerged to solve this problem.
* Some developers in community has introduce module formats to define modules.
* Following are popular module formats:
1. Asynchronous Module Definition (AMD): This is primarily used in Browser. 
2. CommonJS:  Used in NodeJS.
3. Universal Module Definition (UMD): This can be used both in the browser and in NodeJS.

**In ES6 JavaScript natively supports a module format.**
 
### CommonJS Modules
* Used in NodeJS.
* Basic rule of thumb about modularity.
**Things that are highly related should go together (cohesion).**

##### circle.js
<pre><code>
const _radius = new WeakMap();

export class Circle {
  constructor(radius) {
    _radius.set(this, radius);
  }
  
  draw() {
    console.log('Circle with radius ' + _radius.get(this));
  }
}

module.exports = Circle; // because exporting only single object.
</code></pre>

* By default defined into the module considered as private.

##### main.js
<pre><code>const Circle = require('./circle');
const c = new Circle(10);
c.draw();
</code></pre>

### ES6 Tooling
* When we are using modern JavaScript, we need two kinds of tools.
1. Transpiler
2. Bundler

* Transpiler: Translator + Compiler (Babel)
* Module bundler: It is responsible for combining all our JavaScript files into a single file, which we called a bundle.
* There are more popular bundler but most popular is **Webpack**.
* Webpack will combine them into a single file, it will minify our code by getting rid of all the white space and comments, and then it will uglify our code which basically means it will shorten the name of our identifiers, like classes, functions, objects, and so on.
* So this will reduce the size of the bundle that we will serve to the client.

### Babel

### Webpack

