# 1. Motivation

Act as a bridge between two objects that have the same functionality, but different specification to their interface.

> Real world example: Adapter for power supplies, memory cards, video cables, etc.

# 2. Intention

Convert the interface of an class to another.

# 3. Types

## 3.1. Object Adapter

[[https://github.com/huntertran/soen6441-design-patterns/blob/master/out/patterns/adapter/object/diagram/object_adapter_pattern.png]]

Convert the `Adaptee` to `Target`

Use when:
* Cannot change the existing code of `Target` or `Adaptee`
* Client invokes methods in `Target`, but `Adaptee` implement the same service
* Need a bridge between `Client` and `Adaptee`

## 3.2. Class Adapter

[[https://github.com/huntertran/soen6441-design-patterns/blob/master/out/patterns/adapter/classes/diagram/class_adapter_pattern.png]]

Class adapter can convert in 2 way, using multiple inheritance.

The object must implement an interface, the adapter will implement all the interface of the object it wants to convert.