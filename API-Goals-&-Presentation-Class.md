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

// Default 
let presentation = debut(document.querySelector('.my-presentation')) // debut('.my-presentation') should also work

presentation
  .step('.presentation-title', 'fade')
  .step('.presentation-title', 'slide', { side: 'right' })
  .step('.presentation-image', 'fade', { duration: 400 })
    .and('.image-caption', 'slide', { side: 'left', duration: 400 })
    .then('.presentation-image, .image-caption', 'css', { properties: { x: '100' } })
  .step('.presentation-image, .image-caption', 'fade', { reverse: true });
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

It is common to want to animate a bunch of things in series with the same animation, either with `step`, `then` or `and`. 

## DOM Hooks

