The `Presentation` class is a wrapper around all of our abstractions that ties it to the DOM. The default export for the `debut` module is a function that creates a new Presentation object and returns it.

## Basic Presentation

We can define a series of animations to be executed on advancing of the presentation (step), with the previous animation (and) and directly after the previous animation (then).

Notice that we have a `css` animation that animates the `x` property. CSS doesn't have an `x` property. This should be an abstraction of the [`transform`](https://developer.mozilla.org/en-US/docs/Web/CSS/transform) property to make manipulating objects a lot easier. Using `x` would translate into `transform: translate(x, 0)`. [jQuery Transit](http://ricostacruz.com/jquery.transit/) handles this in a very similar way, and we should look there for inspiration.

```html
<div class="my-presentation">
  <h1 class="presentation-title">My Presentation</h1>
  <p class="presentation-body">Some text for my presentation</p>
  <img src="image.png" class="presentation-image" />
  <p class="image-caption">This image should appear with this caption, then slide to the right</p>
</div>
```

```js
import debut from 'debut';

let presentation = debut(document.querySelector('.my-presentation')) // debut('.my-presentation') should also work

presentation
  .step('.presentation-title', 'fade')
  .step('.presentation-title', 'slide', { side: 'right' })
  .step('.presentation-image', 'fade', { duration: 400 })
    .and('.image-caption', 'slide', { side: 'left', duration: 400 })
    .then('.presentation-image, .image-caption', 'css', { properties: { x: '100' } })
  .step('.presentation-image, .image-caption', 'fade', { reverse: true });

presentation.ready();
```

## What to animate?

From inspection, it may seem that the animation functions `step`, `and`, and `then` accept a CSS selector as a string, an animation name and an optional set of parameters. In reality the signature is

```js
presentation.step([animatee, ]animator[, options])
```

**Question:** Would it make sense to swap `animatee` and `animator` as `animator` is the only required argument?

The animatee is what is being animated (an object), the animator is an Action performing that and the options is an arbitrary object.

In the case where animatee is a string, it is resolved to a set of HTML elements using `document.querySelectorAll`. If it is an object, it is passed as is. If it is an array, or is array-like, it is split into multiple, identical calls to `step` so each object is actioned on individually.

If the animator is a string, it will be resolved under `debut.actions`. If it is an Action object, it will be used as-is. If it is a function, an Action object will be wrapped around it.

Essentially, animatee eventually resolves to an arbitrary object, and animator eventually resolves to an Action object.

## Lists and Other Repeated Items

It is common to want to animate a bunch of things in series with the same animation, either with `step`, `then` or `and`. There should be a way to stagger an array of animations easily.

## DOM Hooks

The true ease of writing presentations comes with the ability to do it with as little JS as possible.

Say we had a presentation:

 - For every `.full-slide`, we faded it in
 - For every `.slide-list li`, we slid it in from the left
 - At the end of every `.full-slide`, we fade it out
 - We have a few custom animations that we want to run on particular list elements

We want to accomplish this without hindering the flexibility of direct manipulation of the animation queue.

Dom hooks allow us to do this. We can specify a filter to find elements that should have an animation run on them when they are "reached" in the presentation. We can determine when they are reached by progressing _forwards_ through the DOM when a `step` is called. This is best illustrated with an example.

Given the above presentation, we can write the following HTML:

```html
<div class="presentation">
  <section class="full-slide">
    <h1 class="slide-title">Slide 1</h1>
    <ul class="slide-list">
       <li>An item</li>
       <li>Another item</li>
       <li>A third item</li>
    </ul>
  </section>
  
  <section class="full-slide">
    <h1 class="slide-title">Slide 2</h1>
    <ul class="slide-list">
      <li>One item</li>
      <li class="special-2">Two item. This will have a special animation</li>
      <li class="special-1">This item will also have a special animation</li>
      <li>Another item</li>
    </ul>
  </section>
</div>
```

We can achieve the required presentation like so:

```
import debut from 'debut';

let presentation = debut(document.querySelector('.presentation'));

// Add hooks
presentation.addHook('.full-slide', (pres, element) => {
  pres.step(element, 'fade');
});

// This hook should only happen when we reach the end of an element
presentation.addHook('.full-slide', (pres, element) => {
  pres.step(element, 'fade', { reverse: true });
}, { on: 'end' });

presentation.addHook('.slide-list li', (pres, element) => {
  pres.step(element, 'slide', { from: 'left' });
});

// Special animations
presentation
  .step('.special-1', 'css', { properties: { scale: 2 } })
  .step('.special-2', 'css', { properties: { scale: 0.5 } });

presentation.ready();
```

Here's what happens:

1. The presentation is created and appropriate hooks are added. These add no actions
2. We call a step on `.special-1`. The presentation object then walks from where it currently is (at the root of `.presentation`) to the list item
  1. It finds a `.full-slide` so it adds a fade
  2. It finds 3 `.slide-list li` elements, each of them have slides added for them in turn
  3. The presentation then has to leave a `.full-slide`, so it adds a fade out
  4. It comes across another `.full-slide`, so a fade is added for it
  5. It finds 3 `.slide-list li` (including `.special-1`), and animates a slide in for all of them. We have now reached our desired element
3. The custom animation is added to `.special-1`
4. We call a step on `.special-2`. As it is _before_ the element we are up to, no action is taken on the iterator
5. We call `presentation.ready()`, indicating to the iterator that it should iterate through the rest of the elements on the tree

Our presentation has been constructed as we desired!

Some considerations:

- We should come up with other means of filtering - in particular the `addHook` method should allow a filter _function_
- There should be a notion of priority of the hooks to determine what order they are added in if two match the same element. In particular, considering the order that a hook and a step are added in (as it may make sense to do either), si important
- In this example, we had one element fading out as one `step` and then another fading in in another as past of transitioning from one `.full-slide` to another. In actuality, we would want the second one to be an `and` so they happen concurrently. However, the exception to this would be the _first_ fade in. How do we handle such cases easily?
- There should be a way of disabling a hook for an element
- For one reason or another, we may not want a `step` to invoke a walk of the DOM (for example, we animate a fixed header that is placed at the end of the element). This could be done on a case-by-case basis, but it is more maintainable to define streams that are only considered if elements in them are iterated. There should be support for multiple streams. Do all streams have the same hooks as the presentation or do they have different ones?

## Extending Debut

Easy. A plugin is a function that accepts a presentation object:

```
presentation.use(plugin);
```

The plugin can add event listeners, modify elements, define actions and add hooks (or whatever else it wants to do).