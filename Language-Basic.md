### Variable

Variables kinds : 
* Local Variables
* Parameters
* Instance Variables (Non-Static Fields) : Values are unique to each instance of a class.
* Class Variables (Static Fields) : There is exactly one copy of this variable in existence, regardless of how many times the class has been instantiated.

Naming : 
* Case-Sensitive
* An unlimited-length sequence of Unicode letters and digits. 
* Beginning with a letter. Subsequent characters may be letters, digits, dollar signs, or underscore characters.

### Primitive Data Types
* byte
* short
* int
* long : `l`, `L`
* float : `f`, `F`
* double : `d`, `D`
* boolean
* char

### Wrapper Classes
* Wrapper classes provide a way to use primitive data types as objects.
* Autoboxing, The automatic conversion of primitive data type into its corresponding wrapper class
* Unboxing, The automatic conversion of wrapper type into its corresponding primitive type

### String 
* Immutable, which means that once created, their values cannot be changed.
* When we use double quotes to create a String, it first looks for String with the same value in the String pool, if found it just returns the reference else it creates a new String in the pool and then returns the reference.
* Benefits : 
  * Reduce memory usage. When String is created, it will be stored in String Pool. If create the same string, Java takes a reference from the pool and doesn’t create a new object.
  * Thread Safe because it's immutable.

### Constants
* Use `final` to denote a constant.
* `final` indicate that you can assign to variable once.

### Default Values
* Fields that are declared but not initialized will be set to a reasonable default by the compiler.
* The default will be zero or null, depending on the data type.
* Local variables does not have default value.

### Operator
`+` , `-` , `*` , `/` , `%` (Modulus)

### Numeric conversion

Below data type can convert without data loss.

```
byte -> short -> int -> long
int -> double
float -> double
```

```java
int i = 100;
double d = i;
```

Below data type conversion may lose precision.

```
int -> float
long -> float
long -> double 
```

```java
int i = 100;
float f = i;
```

The rest of conversion require explicit casting. 
Assign a value of larger data type to a smaller data type require explicit type casting : 

`double -> float -> long -> int -> short -> byte`

```java
int i = 100;
short s = (short) i;
```