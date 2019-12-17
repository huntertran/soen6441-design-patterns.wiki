<!-- TOC -->

- [1. Motivation](#1-motivation)
- [2. Intent](#2-intent)
- [3. Implementation](#3-implementation)
    - [3.1. `Decorator` abstract class's constructor](#31-decorator-abstract-classs-constructor)
    - [3.2. Decorators](#32-decorators)

<!-- /TOC -->

# 1. Motivation
<a id="markdown-motivation" name="motivation"></a>

To add dynamic data to an object at runtime.

# 2. Intent
<a id="markdown-intent" name="intent"></a>
* Allow adding new functionalities to an object without altering its structure.
* Create a Decorator class wrapping original class

# 3. Implementation
<a id="markdown-implementation" name="implementation"></a>

[[https://github.com/huntertran/soen6441-design-patterns/blob/master/out/patterns/decorator/diagram/decorator_pattern.png]]

* `IComponent` - interface of the object
* `Decorator` - abstract class that wrap the object (in this case, implement `IComponent` interface)
* `ConcreteDecoratorA` - concrete class that have decoration A (extends `Decorator` abstract class)
* `ConcreteComponent` - an implementation of `IComponent` interface

## 3.1. `Decorator` abstract class's constructor
<a id="markdown-decorator-abstract-classs-constructor" name="decorator-abstract-classs-constructor"></a>

The decorator's constructor init register an `IComponent` object and implement methods of `IComponent` interface.

```java
public abstract class CoffeeDecorator implements Coffee {
    protected final Coffee decoratedCoffee;

    public CoffeeDecorator(Coffee decoratedCoffee) {
        this.decoratedCoffee = decoratedCoffee;
    }

    @Override
    public double getCost() {
        return decoratedCoffee.getCost();
    }

    @Override
    public String getIngredients() {
        return decoratedCoffee.getIngredients();
    }
}
```

## 3.2. Decorators
<a id="markdown-decorators" name="decorators"></a>

Later on, all the decorators that extends the abstract class `Decorators` will call the super constructor, and add some extra data on implemented methods in super.

```java
public class Milk extends CoffeeDecorator {
    public Milk(Coffee decoratedCoffee) {
        super(decoratedCoffee);
    }

    public double getCost() {
        return super.getCost() + 0.5;
    }

    public String getIngredients() {
        return super.getIngredients() + ", Milk";
    }
}
```