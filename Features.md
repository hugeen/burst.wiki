## Core

### Event

A publish/subscribe library that works without polluting your objects with methods or properties.

* [Source](https://github.com/hugeen/Burst/blob/master/lib/core/event.js)
* [Specs](https://github.com/hugeen/Burst/blob/master/specs/core/event_spec.js)

````javascript
on(object, 'event name', listener);

emit(object, 'event name');

removeListener(object, 'event name', listener);
````

### Assert

A minimalist assertion library

* [Source](https://github.com/hugeen/Burst/blob/master/lib/core/assert.js)
* [Specs](https://github.com/hugeen/Burst/blob/master/specs/core/assert_spec.js)

````javascript
assert(true, 'should pass');
````

***

## DOM

### Traversing

Get elements

* [Source](https://github.com/hugeen/Burst/blob/master/lib/dom/traversing.js)
* [Specs](https://github.com/hugeen/Burst/blob/master/specs/dom/traversing_spec.js)

````javascript
getElements('div');
````

### Manipulation

Manipulate elements

* [Source](https://github.com/hugeen/Burst/blob/master/lib/dom/manipulation.js)
* [Specs](https://github.com/hugeen/Burst/blob/master/specs/dom/manipulation_spec.js)

````javascript
show(element);

hide(element);

addClass(element, 'article');

removeClass(element, 'article');

hasClass(element, 'article')

append(container, element);

prepend(container, element);

remove(element);

empty(element);
````

### Events

### Utils

### Accessors

Getters / setters for element styles and attributes

* [Source](https://github.com/hugeen/Burst/blob/master/lib/dom/accessors.js)
* [Specs](https://github.com/hugeen/Burst/blob/master/specs/dom/accessors_spec.js)

````javascript
getStyle(element, 'font-size');

getStyles(element);

setStyle(element, 'font-size', '16px');

setStyles(element, {top: '10px', left: '10px'});

getAttribute(element, 'title');

setAttribute(element, 'title', 'Hello World');

setAttributes(element, {title: 'Hello World', alt: 'Hello World'});
````

### Dimensions

Element size and position

* [Source](https://github.com/hugeen/Burst/blob/master/lib/dom/dimensions.js)
* [Specs](https://github.com/hugeen/Burst/blob/master/specs/dom/dimensions_spec.js)

````javascript
getHeight(element);

getWidth(element);

getSize(element);

getPosition(element);

getOffset(element);

getPositionFromViewport(element);
````

***

## Time

### Animation Loop

***

## Transports

### XHR