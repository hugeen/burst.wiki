## Core

### Event

A publish/subscribe library that works without polluting your objects with methods or properties.

````javascript
on(object, 'event name', listener);

emit(object, 'event name');

removeListener(object, 'event name', listener);
````

* [Source](https://github.com/hugeen/Burst/blob/master/lib/core/event.js)
* [Specs](https://github.com/hugeen/Burst/blob/master/specs/core/event_spec.js)

### Assert

A minimalist assertion library

````javascript
assert(true, 'should pass');
````

* [Source](https://github.com/hugeen/Burst/blob/master/lib/core/assert.js)
* [Specs](https://github.com/hugeen/Burst/blob/master/specs/core/assert_spec.js)

***

## Dom

### Traversing

Get elements

````javascript
getElements('div');
````

* [Source](https://github.com/hugeen/Burst/blob/master/lib/dom/traversing.js)
* [Specs](https://github.com/hugeen/Burst/blob/master/specs/dom/traversing_spec.js)

### Manipulation

### Events

### Utils

### Accessors

Getters / setters for element styles and attributes

````javascript
getStyle(element, 'font-size');

getStyles(element);

setStyle(element, 'font-size', '16px');

setStyles(element, {top: '10px', left: '10px'});

getAttribute(element, 'title');

setAttribute(element, 'title', 'Hello World');

setAttributes(element, {title: 'Hello World', alt: 'Hello World'});
````

* [Source](https://github.com/hugeen/Burst/blob/master/lib/dom/accessors.js)
* [Specs](https://github.com/hugeen/Burst/blob/master/specs/dom/accessors_spec.js)

### Dimensions

Element size and position

````javascript
getHeight(element);

getWidth(element);

getSize(element);

getPosition(element);

getOffset(element);

getPositionFromViewport(element);
````

* [Source](https://github.com/hugeen/Burst/blob/master/lib/dom/dimensions.js)
* [Specs](https://github.com/hugeen/Burst/blob/master/specs/dom/dimensions_spec.js)

***

## Time

### Animation Loop

***

## Transports

### XHR