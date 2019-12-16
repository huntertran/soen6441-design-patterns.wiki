Builder pattern separate the construction of an object from its representation.

This allow the same construction process construct different representation.

[[https://github.com/huntertran/soen6441-design-patterns/blob/master/out/patterns/builder/diagram/builder_pattern.png]]

* **_AbstractBuilder_**: an abstract interface for creating the object
* **_ConcreteBuilder_**: construct the object by implementing the `AbstractBuilder`. Also defines and keeps track of the representation created and provide the interface for retrieving the product.
* **_Director_**: construct the object using `Builder Pattern`
* **_Product_**: the object to be constructed

The process of constructing the object as follow

[[https://github.com/huntertran/soen6441-design-patterns/blob/master/out/patterns/builder/interaction/builder_sequence.png]]

1. Create new ConcreteBuilder
2. Create new Director with the created ConcreteBuilder
3. Call the director's construct() method to build the product
4. Retrieve the product.