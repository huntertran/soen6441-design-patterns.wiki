OBSERVER PATTERN (DEPRECATED IN JAVA 9)
---

<!-- TOC -->

- [1. Introduction](#1-introduction)
    - [1.1. Motivation](#11-motivation)
    - [1.2. Intent](#12-intent)
- [2. Diagram](#2-diagram)
- [3. Behaviors](#3-behaviors)

<!-- /TOC -->

# 1. Introduction
<a id="markdown-introduction" name="introduction"></a>

## 1.1. Motivation
<a id="markdown-motivation" name="motivation"></a>
* To notify about the changes of state in an object.
* Decouple as much as possible

## 1.2. Intent
<a id="markdown-intent" name="intent"></a>
* 1-to-many relationship between object and it's dependencies.
* Basic of MVC architectural design

# 2. Diagram
<a id="markdown-diagram" name="diagram"></a>

[[https://github.com/huntertran/soen6441-design-patterns/blob/master/out/patterns/observers/diagram/observers_pattern.png]]

* **_Subject_**: interface or abstract class defining the operation for attaching and detaching observers to the client. In java 8, this is [`Observable`](https://docs.oracle.com/javase/8/docs/api/index.html?java/util/Observable.html) class

* **_ConcreteSubject_**: hold the state of the observed object. This is the model in MVC architectural design.
* **_Observer_**: interface or abstract class defining the operation to be notified when the registered observable object changes it states. This is [`Observer`](https://docs.oracle.com/javase/8/docs/api/index.html?java/util/Observer.html) interface in Java 8.
* **_ConcreteObserver_**: This is the View in MVC architectural design, which is an implementation of [`Observer`](https://docs.oracle.com/javase/8/docs/api/index.html?java/util/Observer.html) interface.

# 3. Behaviors
<a id="markdown-behaviors" name="behaviors"></a>

1. Client initialize `ConcreteObservable` class (create the model)
2. Client initialize `ConcreteObserver` class (create the view)
3. Attach the view to the model (using `setChange()` and `notifyObservers()`)

Each time the observable state of the subject (model) changed, it notifies all the attached views.