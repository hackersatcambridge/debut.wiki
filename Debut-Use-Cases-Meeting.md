Debut Use Cases
===============
## 1. HTML only presentation w/ headings. (shouldn’t require plugin)

```html
<div class="presentation" data-debut-theme="Broadway">
  <section class="slide">
  	<h2>First Heading</h2>
	<ul>
		<li>This</li>
		<li>That</li>
		<li>Something</li>
		<li>Else</li>
	</ul>
    <!-- Content here -->
  </section>
  
  <section class="slide">
	<h2>Second Heading</h2>
	<!-- Graph -->
	
  </section>
  
  <section class="slide">
  	<!-- content here -->
  </section>
</debut>
```

## 2. Markdown only presentation (require plugin)?

- Option 1
```markdown
<div class="presentation" data-debut-theme="Broadway">
  <section class="slide">
    ## My presentation
	
	- Look
	- At
	- My
	- List
  </section>
	
  <section class="slide">
    ## Second thing
	
	![My Image]("Hello")
  </section>
</div>
```

- Option 2: Simiilar to above but different files for each "slide"?
## 3. Drawing diagrams




## 4. Set of opinions for markup for core themes to use

- Graphs
- Images
- Videos


## 5. Existing frameworks/presentation tools to follow

### RevealJS presentation

Requires _nested actions_ and methods to control them

Otherwise can use DOM hooks

### Prezzie Presentation

## 6. Presenter View


## 7. Broadcast

```html 
<html>
<head>

</head>
<body>
<div class="presentation" data-debut-theme="Broadway">
  <section class="debut-chat"> <!-- embeds presentation in twitch-like-chat -->
  <section class="slide miletone">
  	<h2>First Heading</h2>
	<ul>
		<li>This</li>
		<li>That</li>
		<li>Something</li>
		<li class="debut-presenter">Else</li> <!-- only appears to presenter -->
	</ul>
    <!-- Content here -->
  </section>
  
  <section class="slide">
  	<!-- Creates a poll, viewers select -->
	<h2>Second Heading</h2>
	<ul class="debut-poll">
		<li> Tabs </li>
		<li> Spaces </li>
	</ul>
  </section>
  
  <section class="slide milestone debut-sketchable">
  	<!--sketchable allows presenter to "overlay"! -->
    $$$
	Expressions
	  \begin{align*}
      e\ ::=\ &n\ |\ b\ |\ e_1\ op\ e_2\
	    |\ \mathbf{if}\ e_1\ \mathbf{then}\ e_2\ \mathbf{else}\ e_3\\
	    |\ &l\ :=\ e\ |\ !l\ |\ \mathbf{skip}\ |\ e_1;\ e_2\ |\
         \mathbf{while}\ e_1\ \mathbf{do}\ e_2\
	  \end{align*}
	$$$
  </section>
  </section>
</debut>
</body>
</html>
```

```js
let presentation = debut('.presentation', {});
let debutBroadcast = require('debut-broadcast');

presentation.use(debutBroadcast);
```

```bash
# presentation in index.html
broadcast index.html
> Welcome to Broadcast
> Your presentation is live at a02s.localtunnel.me
```
## 8. Interacting with a presentation

Drawing over the top

Drag and drop and manipulating

## 9. API Calls

```js
// Creates presentation with options
let presentation = debut('.presentation', { });

// Add a new action as a function
presentation.step((context) => { });
// Add a new action as an action template and something to act upon (options as well!)
presentation.step('slide', '.slide', { });
// Add a new action to run concurrently or directly after the previous one
presentation.{and|then}

/**
 * Possible reserved options
 * duration
 * reverse
 * easing
 * delay
 * type: 'step|and|then'
 * stagger: 'step'|{ type: 'step', delay: 200 }
 * view? eg: presenter, audience
 */
 
 // Stagger option
 presentation.step('slide', '.list li', {
 	stagger: 'step'
 })

// Nested steps
presentation.step(...)
	.nested()
		.step(...)
		.step(...)
		.step(...)
	.endNested();
// Action API needs to support this

// DOM hooks
presentation.on('.slide', (element, presentation) => {

}, { });

// extending
let plugin = require("plugin")
presentation.use(plugin);
```

## 10. Stagger

```js
presentation.stagger('step', '.slide', {});
```

## 11. Unit Tests


