# Snowfall.js

Snowfall.js is a little script that draws falling snow on top of a page, using a `<canvas>` and JavaScript.

## Usage

Load the ES module and create an instance after the page body and landing targets exist:

```html
<div class="snow-target">Snow can settle here.</div>

<script type="module">
  import Snowfall from './snowfall.js';

  const snowfall = new Snowfall([...document.querySelectorAll('.snow-target')]);
</script>
```

The argument is an array of elements for snow to land on. Use `new Snowfall()` for falling snow without landing targets.

Serve the project over HTTP to run the included demo:

```sh
python3 -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000) in your browser.

## Lifecycle and layout

- `snowfall.refresh()` immediately remeasures the page and landing targets.
- `snowfall.removeAnimation()` stops the animation while retaining the overlay and its resources.
- `snowfall.destroy()` stops the animation and removes the overlay, listeners, and observers. Repeated calls are safe.

Layout measurements refresh automatically on window resize, relevant DOM changes, observed element size changes, and scrolling, including for sticky or fixed landing targets. Call `refresh()` as needed during CSS transforms or animations that require continuous tracking. Changes to landing target geometry clear accumulated snow so old piles do not float in place; unchanged measurements and ordinary page scrolling preserve it.

The canvas covers the viewport and uses document coordinates for the snow simulation. Positioned page bodies are supported, and Snowfall does not change the page's overflow styles.

Inspired by [Gargron/Snowfall](https://github.com/Gargron/Snowfall).

## Gyroscope steering

On devices with motion sensors, the snow trajectory follows the tilt of
the device: lean it sideways and the flakes blow that way (bigger flakes
catch more wind); lean the top away and they fall faster, lean it back
and they drift down slowly. Landscape rotation is accounted for, so the
snow always slides toward the low side of the screen.

It is on by default. Options:

```js
const snowfall = new Snowfall(targets, {
  gyro: true,        // set false to disable tilt steering
  gyroStrength: 1,   // multiplier for the sideways wind
});

snowfall.disableGyro();  // back to straight-down snow
await snowfall.enableGyro(); // ask permission / resume
```

iOS Safari only grants motion access from a user gesture, so permission
is requested automatically on the first tap; call `enableGyro()` from
your own button to ask sooner. Devices without sensors (most desktops)
simply get straight-down snow.

The main layout table (`body > table`) never catches snow. For sites
built out of nested layout tables, there is a toggle to ignore every
table instead:

```js
const snowfall = new Snowfall(targets, { ignoreTables: true });
```

With `ignoreTables: true`, a landing target is ignored if it is a
`<table>`, sits inside one, or contains one, so flakes fall straight
through all tables and only land on targets completely outside any
table. The default (`false`) ignores only the main table.
