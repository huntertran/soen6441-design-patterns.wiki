<!-- TOC -->

- [1. Motivation](#1-motivation)
- [2. Intent](#2-intent)
- [3. Implementation](#3-implementation)
- [4. My personal thought](#4-my-personal-thought)

<!-- /TOC -->

# 1. Motivation
<a id="markdown-motivation" name="motivation"></a>

* Change the behaviors of an object at runtime, based on some conditions
* Add new behaviors without altering the class that is using it.

# 2. Intent
<a id="markdown-intent" name="intent"></a>

* Define a group of functionalities that applies to a family of classes
* Encapsulate each functionality separately
* Make the functionality interchangeable within that family

# 3. Implementation
<a id="markdown-implementation" name="implementation"></a>

[[https://github.com/huntertran/soen6441-design-patterns/blob/master/out/patterns/strategy/diagram/strategy_pattern.png]]

* `IStrategy` - interface to register a set of functions that must be implemented by each strategy
* `ConcreteStrategyA` - an implementation of the strategy
* `Context` - the class that using strategy. Contain the `IStrategy` object and have `setStrategy(IStrategy)` to set the strategy at runtime.

# 4. My personal thought
<a id="markdown-my-personal-thought" name="my-personal-thought"></a>

Because each `ConcreteStrategyX` is an implementation of the interface `IStrategy`, we may have a getter for strategy, and call it in the consuming class

```java
public class Calculator {
    private IStrategy strategy;

    public void setStrategy(IStrategy strategy) {
        this.strategy = strategy;
    }

    public void getStrategy() {
        return this.strategy;
    }
}

public class StrategyDriver {
    public static void main(String[] args) {
        Calculator calc = new Calculator();

        calc.setStrategy(new Add());
        int addResult = calc.getStrategy().execute(3, 4);
        System.out.println("Add result: " + addResult);
    }
}
```