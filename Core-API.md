## Project Setup

This project assumes you have NodeJS. You should also have npm installed as well (npm usually comes packaged with Node). Once you have it cloned, you should run `npm install` to get all the dependencies.

Finally, run one of the following commands in the cloned directory:

- `npm run dev`: This starts a dev server with autoreload on the port `8080`.
- `npm run build`: This creates the `dist` files.

## JavaScript

In order to bootstrap the WebSlides you'll need to create a instance of it:

```javascript
const ws = new WebSlides();
```

That'll make everything run without any hassle. Note that we're using a _convention over configuration_ here, for WebSlides to actually work you need a container with an `id` of `webslides' and `<section>` elements inside of it. If in doubt, check [any of our demos](https://webslides.tv/demos/) for inspiration and guidance.

### Options

WebSlides constructor accepts an object with options.

| Param | Type | Default | Description |
|-----------|----------------|-----------|-------------------------------------------------------------------------------|
| `autoslide` | `number` or `boolean` | `false` | Amount of milliseconds to wait to go to next slide automatically. |
| `changeOnClick` | `boolean` | `false` | If true, clicking on the page will go to the next slide unless it's a clickable element. See [ClickToNav docs](./click-to-nav.md) for more info. |
| `loop` | `boolean` | `true` | Lets WebSlides loop the slides so once it reaches the end, going next will make it go to the first slide. |
| `minWheelDelta` | `number` | `40` | Controls the amount of scroll needed to trigger a navigation. Lower this number to decrease the scroll resistance. |
| `navigateOnScroll` | `number` | `40` | Whether scroll can trigger navigation or not. |
| `scrollWait` | `number` | `450` | Controls the amount of time needed to wait for a scroll transition to happen again. |
| `slideOffset` | `number` | `50` | Amount of sliding needed to trigger a new navigation. |
| `showIndex` | `boolean` | `true` | Controls if the index can be shown. |

```javascript
const ws = new WebSlides({
  autoslide: false,
  changeOnClick: false,
  loop: true,
  minWheelDelta: 40,
  navigateOnScroll: true,
  scrollWait: 450,
  slideOffset: 50,
  showIndex: true
});
```

### API

Do you want to get your hands dirty? This is the API for the WebSlides module:

<dl>
    <dt><a href="#goToSlide">goToSlide(slideIndex, forward)</a></dt>
    <dd><p>Goes to a given slide.</p></dd>
    <dt><a href="#goNext">goNext()</a></dt>
    <dd><p>Goes to the next slide.</p></dd>
    <dt><a href="#goPrev">goPrev()</a></dt>
    <dd><p>Goes to the previous slide.</p>
    </dd>
    <dt><a href="#registerPlugin">registerPlugin(key, cto)</a></dt>
    <dd><p>Registers a plugin to be loaded when the instance is created. It allows
        (on purpose) to replace default plugins.</p>
    </dd>
</dl>

<a name="goToSlide"></a>

### `goToSlide(slideI, forward)`
Goes to a given slide.

| Param | Type | Description |
| ----- | ---- | ----------- |
| slideIndex | <code>number</code> | The slide index. |
| forward | <code>boolean</code> | Whether we're forcing moving forward/backwards. This parameter is used only from the `goNext`, `goPrev` functions to adjust the scroll animations. |

<a name="goNext"></a>

### `goNext()`
Goes to the next slide. If the page is vertical, it will animate the scroll down.

<a name="goPrev"></a>

### `goPrev()`
Goes to the previous slide. If the page is vertical, it will animate the scroll up

<a name="registerPlugin"></a>

### `registerPlugin(key, cto)`

Register a plugin to be loaded when the instance is created. It allows (on purpose) to replace default plugins.

Those being:

- `autoslide`
- `clickNav`
- `grid`
- `hash`
- `keyboard`
- `nav`
- `scroll`
- `touch`
- `video`
- `youtube`

| Param | Type | Description |
| --- | --- | --- |
| key | <code>string</code> | They key under which it'll be stored inside of the instance, inside the plugins dict. |
| cto | <code>function</code> | Plugin constructor. |

You can [read more](Plugin-development) about plugin development.

### Public properties

These properties are inside of the WebSlides instance and they could be useful to achieve new behaviors.

- `el`: The DOM node to which WebSlides is attached.
- `isMoving`: A Boolean indicating whether a transition is happening.
- `slides`: An array of `Slide` instances. A new `Slide` instance is created for every `section` inside of `el`.
- `isVertical`: A Boolean indicating whether WebSlides is in vertical mode.
- `plugins`: Plugins dict which allows you to manually control some of them.
- `options`: An object with all the options given to the constructor (as seen above).
- `initialised`: A Boolean indicating whether WebSlides has finished the initialisation or not.

### Events

WebSlides fires events on the WebSlide's element.

#### `ws:init`

Called once WebSlides has been initialised and the `initialised` flag is set to `true`. This happens _after_ all plugins have been created and all Slides have been parsed (in that order).

> This will happen *synchronously* at the same time the instance is created so make sure you place your event listener *before* the constructor is instantiated.

#### `ws:slide-change`

Called once the slide **has finished** transitioning into view. The `event.detail` contains the following information:

```javascript
{
  slides: Number, // Number of slides on WebSlides (this wont change)
  currentSlide0: Number, // Current slide index (0 based)
  currentSlide: Number // Current slide index
}
```

## `Slide` class

Unless doing [plugin development](Plugin-development) there should be no need to deal with Slides.

### API

<dl>
    <dt><a href="#hide">hide()</a></dt>
    <dd><p>Hides the node and removes the class that makes it "active".</p></dd>
    <dt><a href="#show">show()</a></dt>
    <dd><p>Shows the node and adds the class that makes it "active".</p></dd>
    <dt><a href="#moveAfterLast">moveAfterLast()</a></dt>
    <dd><p>Moves the section to the bottom of the section's list.</p></dd>
    <dt><a href="#moveBeforeFirst">moveBeforeFirst()</a></dt>
    <dd><p>Moves the section to the top of the section's list.</p></dd>
    <dt><a href="#enable">enable()</a></dt>
    <dd><p>Fires an enable event.</p></dd>
    <dt><a href="#disable">disable()</a></dt>
    <dd><p>Fires a disable event.</p></dd>
    <dt><a href="#Slide.isCandidate">Slide.isCandidate(el)</a></dt>
    <dd><p>Checks whether an element is a valid candidate to be a slide by ensuring it's a "section" element.</p></dd>
    <dt><a href="#Slide.getSectionFromEl">Slide.getSectionFromEl(el)</a></dt>
    <dd><p>Gets the section element from an inner element.</p></dd>
</dl>

<a name="hide"></a>

### `slide.hide()`
Hides the node and removes the class that makes it "active".

<a name="show"></a>

### `slide.show()`
Shows the node and adds the class that makes it "active".

<a name="moveAfterLast"></a>

### `slide.moveAfterLast()`
Moves the section to the bottom of the section's list.

**Emits**: <code><a href="#Slide.domLeave">dom:leave</a></code>, <code><a href="#Slide.domEnter">dom:enter</a></code>
<a name="moveBeforeFirst"></a>

### `slide.moveBeforeFirst()`
Moves the section to the top of the section's list.

**Emits**: <code><a href="#Slide.domLeave">dom:leave</a></code>, <code><a href="#Slide.domEnter">dom:enter</a></code>
<a name="enable"></a>

### `slide.enable()`
Fires an enable event.

**Emits**: <code><a href="#Slide.enable">slide:enable</a></code>
<a name="disable"></a>

### `slide.disable()`
Fires a disable event.

**Emits**: <code><a href="#Slide.disable">slide:disable</a></code>
<a name="Slide.isCandidate"></a>

### `Slide.isCandidate(el)` ⇒ <code>boolean</code>
Checks whether an element is a valid candidate to be a slide by ensuring it's a "section" element.

**Returns**: <code>boolean</code> - Whether is candidate or not.

| Param | Type | Description |
| --- | --- | --- |
| `el` | <code>Element</code> | Element to be checked. |

<a name="Slide.getSectionFromEl"></a>

### `Slide.getSectionFromEl(el)` ⇒ <code>Object</code>
Gets the section element from an inner element.

**Returns**: <code>Object</code> - A map with the section and the
position of the section.

```javascript
{
  section: Element, // Section DOM node
  i: Number // Section position on the list
}
```

### Properties

- `el`: The DOM node to which the Slide represents.
- `parent`: The section's parent Node. Usually the WebSlides container.
- `i`: Position of the slide.

### Events

Slides fire events on the slide's element. **All** of the events have a `slide` property on the `detail` which contains the instance.

```javascript
slide.addEventListener('slide:enable', event => {
  // event.detail.slide contains the instance with all the methods and properties listed
});
```

<a name="Slide.domEnter"></a>

#### `dom:enter`

Fired whenever the Slide enters the DOM again. This is useful to restore any elements that were affected by DOM Leave (below).

<a name="Slide.domLeave"></a>

#### `dom:leave`

Fired whenever the Slide leaves the DOM. This is useful to deal with elements that may need special treatment if the Slide leaves the DOM. For example, `iframe` elements are reloaded whenever this happen.

<a name="Slide.disable"></a>

#### `slide:disable`

Fired when the slide gets inactive (navigated away).

<a name="Slide.enable"></a>

#### `slide:enable`

Fired when the slide gets active (navigated into).