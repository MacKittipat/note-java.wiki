### Access modifier

| Modifier    | Class         | Package       | Subclass      | World         |
| ----------- |:-------------:| -------------:| -------------:| -------------:|
| public      | Y             | Y             | Y             | Y             |
| protected   | Y             | Y             | Y             | N             |
| no modifier | Y             | Y             | N             | N             |
| private     | Y             | N             | N             | N             |

### `this` Keyword
* `this` is a reference to the current object 

### `static` Keyword

* Static field : Class variable, Every instance of the class shares a class variable.
* Static method : Class method,  Can be invoked with the class name, without the need for creating an instance of the class.

### Constant 
```java
static final double PI = 3.141592653589793;
```

### Static Initializers
* A class can have any number of static initialization blocks, and they can appear anywhere in the class body.
* The runtime system guarantees that static initialization blocks are called in the order that they appear in the source code.
* Executed before Instant Initialization Blocks and Constructor.

```java
static {
    // whatever code is needed for initialization goes here
}
```
### Instance Initializers
* Executed before Constructor.

```java
{
    // whatever code is needed for initialization goes here
}
```

### Nested Class

* Define a class within another class

```java
class OuterClass {
    ...
    class NestedClass {
        ...
    }
}
```

* There are 2 type : 
  - Static nested classes
  - Non-static nested classes are called inner classes

### Static nested classes

```java
OuterClass.StaticNestedClass nestedObject = new OuterClass.StaticNestedClass();
```

* Static nested classes do not have access to other members of the enclosing class but have access to static member of the enclosing class.

### Inner classes

```java
OuterClass.InnerClass innerObject = outerObject.new InnerClass();
```

* Non-static nested classes (inner classes) have access to other members of the enclosing class, even if they are declared private.
* There are 2 type : 
  - Local class
  - Anonymous class 

### Overload
 - Method have difference signature that is method name are the same but parameter list are different.

### Override
 - Extend method from parent class.