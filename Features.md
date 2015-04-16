## Core

### Event

A publish/subscribe library that works without polluting your objects with methods or properties.

* [Source](https://github.com/hugeen/Burst/blob/master/lib/core/event.js)
* [Specs](https://github.com/hugeen/Burst/blob/master/specs/core/event_spec.js)

````
on(object, 'event name', listener);

emit(object, 'event name');

removeListener(object, 'event name', listener);
````

### Assert

A minimalist assertion library

* [Source](https://github.com/hugeen/Burst/blob/master/lib/core/assert.js)
* [Specs](https://github.com/hugeen/Burst/blob/master/specs/core/assert_spec.js)

````
assert(true, 'should pass');
````

### Queue

A minimalist queue processor

* [Source](https://github.com/hugeen/Burst/blob/master/lib/core/queue.js)
* [Specs](https://github.com/hugeen/Burst/blob/master/specs/core/queue_spec.js)

````
startQueue(items, 3);

callNextItem(items);

on(items, 'complete', listener);
````

***

## Dom

Collection of libraries to handle DOM elements.

### Traversing

* [Source](https://github.com/hugeen/Burst/blob/master/lib/dom/traversing.js)
* [Specs](https://github.com/hugeen/Burst/blob/master/specs/dom/traversing_spec.js)

````
getElements('div');
````

### Manipulation

* [Source](https://github.com/hugeen/Burst/blob/master/lib/dom/manipulation.js)
* [Specs](https://github.com/hugeen/Burst/blob/master/specs/dom/manipulation_spec.js)

````
show(element);

hide(element);

addClass(element, 'article');

removeClass(element, 'article');

hasClass(element, 'article');

append(container, element);

prepend(container, element);

remove(element);

empty(element);
````

### Event

Handle dom events

* [Source](https://github.com/hugeen/Burst/blob/master/lib/dom/events.js)
* [Specs](https://github.com/hugeen/Burst/blob/master/specs/dom/events_spec.js)

````
enableDomEvents();

disableDomEvents();

on(element, 'click', clickHandler);

removeListener(element, 'click', clickHandler);

domReady(initFunction);
````

### Utils

* [Source](https://github.com/hugeen/Burst/blob/master/lib/dom/events.js)
* [Specs](https://github.com/hugeen/Burst/blob/master/specs/dom/events_spec.js)

````
eachElement(elements, iterator);

is(element, 'div');

isElement(element);

isWindow(window);
````

### Accessors

Getters / setters for element styles and attributes

* [Source](https://github.com/hugeen/Burst/blob/master/lib/dom/accessors.js)
* [Specs](https://github.com/hugeen/Burst/blob/master/specs/dom/accessors_spec.js)

````
getStyle(element, 'font-size');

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

````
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

Request animation frame wrapper

* [Source](https://github.com/hugeen/Burst/blob/master/lib/time/animation_loop.js)
* [Specs](https://github.com/hugeen/Burst/blob/master/specs/time/animation_loop_spec.js)

````
enableAnimationLoop(object);

on(object, 'enter frame', listener);

disableAnimationLoop(object);
````

***