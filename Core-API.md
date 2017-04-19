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
| `loop` | `boolean` | true | Lets WebSlides loop the slides so once it reaches the end, going next will make it go to the first slide. |
| `minWheelDelta` | `number` | `40` | Controls the amount of scroll needed to trigger a navigation. Lower this number to decrease the scroll resistance. |
| `scrollWait` | `number` | `450` | Controls the amount of time needed to wait for a scroll transition to happen again. |
| `slideOffset` | `number` | `50` | Amount of sliding needed to trigger a new navigation. |


```javascript
const ws = new WebSlides({
  autoslide = false,
  changeOnClick = false,
  minWheelDelta = 40,
  scrollWait = 450,
  slideOffset = 50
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
| --- | --- | --- | --- |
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
Registers a plugin to be loaded when the instance is created. It allows (on purpose) to replace default plugins.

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

These properties are inside of the WebSlides instance and they could be useful to achieve new behaviours.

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