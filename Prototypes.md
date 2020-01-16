### Inheritance
* It enables an object to take on the properties and methods of another object. And this makes it easy to reuse code in different parts of an application.

Note: In JavaScript we don't have classes, we only have objects. So, that's when prototypical inheritance comes in the picture.

### Prototype and Prototypical Inheritance
##### How can we implement inheritance only using objects?
**Ans:** 
* Let say, we have **shape** and **circle** objects. And add all the common behavior/methods in the **shape** object. And then somehow we can link a **circle** object to the **shape** object.
* Now, we refer the **shape** object as a **Prototype** of the **circle**.
* So, a prototype is essentially a parent of another object.

**Every Object In JavaScript (except **Object** object) has a prototype or parent. And inherits all the members we find in it's prototype.**

<pre><code>
let x = {};
// Look into a Chrome developer tool. Inside that object, we will see property called **__proto__** which is a faded property.
// Because it is a deprecated and we shouldn't directly access it. It only available to troubleshoot problems.
// Inside that property, we will see all common properties and behaviors.

x.toString();
</code></pre>

**Every object that we create in JavaScript directly or indirectly inherits from Object object. Object is the root of all objects in JavaScript**
**Object doesn't have a prototype or parent**

<pre><code>let x = {};
let y = {};
Object.getPrototypeOf(x) === Object.getPrototypeOf(y) // true

// OR

x.__proto__ === y.__proto__ // true but this method is deprecated, so use only for debug purpose.
</code></pre>

** When we access a property or a method on an object, JavaScript engine first looks for that property or method first on the object itself. If it can't find it, then it looks at the prototype for that object. Again, if it can't find that member, it will look at the prototype of that object all the way up to the root object which is **Object**. So, this is prototypical inheritance in action.

**A prototype is just a regular object!**


### Multi-level Inheritance
`let myArray = [];`

`myArray => Array => Object - It is a multi-level inheritance.`

### Property Descriptors
When we enumerate with object, some properties not able to list out from prototype chain because in JavaScript properties have attributes attached to them. Sometimes these attributes prevent a property from being enumerated.
Example:
<pre><code>let person = { name: 'Mosh' };
let objectBase = Object.getPrototypeOf(person);
let descriptor = Object.getOwnPropertyDescriptor(objectBase, 'toString');
console.log(descriptor); // { configurable: true, enumerable: false, value: f toString(), writable: true }
</code></pre>

**When we create own object, we can set some attributes to the properties.**
<pre><code>let person = { name: 'Mosh' };
Object.defineProperty(person, 'name', {
  writable: false  // read only, can not change the value.
  enumerable: false // not show up when we enumerate or iterate.
  configurable: false // never delete this property.
});
</code></pre>

### Constructor Prototypes
* To get the prototype of the object.
`Object.getPrototypeOf(myObject);`

* Constructor also have a prototype property.
<pre><code>let obj = {};
obj.__proto__ === Object.prototype // true
</code></pre>

### Prototype vs. Instance Members
<pre><code>function Circle(radius) {
this.radius = radius;
this.draw = function() {
console.log('draw');
}
}

const c1 = new Circle(1);
const c2 = new Circle(1);
</code></pre>

* In above example, c1 and c2 both object contains separate copy for `draw` method. This is unnecessary consuming the memory.
* To save a memory we can put `draw` method into prototype chain.

Example:
<pre><code>function Circle(radius) {
// Instance members.
this.radius = radius;
}

// Prototype members.
Circle.prototype.draw = function() {
console.log('draw');
}

const c1 = new Circle(1);
const c2 = new Circle(1);
</code></pre>

* We can overwrite methods in prototype chain.
<pre><code>Circle.prototype.toString = function() {
  return 'Circle with radius ' + this.radius;
}
</code></pre>

### Iterating instance and Prototype members
* To access instance members
`Object.keys(circle) // returns array with keys only`

* To access all the instance and prototype members
for (let key in circle) {} // iterate all properties (own + prototype)

* To check object has own property
`circle.hasOwnProperty('draw') // true`

### Avoid extending the built-in objects
- We should not modified built-in objects in prototype.
- It can breaks third party logic also.
