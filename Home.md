This wiki acts as an official documentation for the `<little-planet>` HTML element.

# How to include
TODO, because there are no good options right now.

# Basic usage

The easiest way to utilize the `<little-planet>` element is to simply declare it along with other HTML markup. You need to specify the source image URL and dimensions.

```html
<little-planet src="my-panorama.jpg" width="400" height="400"></little-planet>
```

There are more HTML attributes that can be specified (see below). Alternatively, the JS API offers full control.

# API

## HTML

Individual `<little-planet>` instances can be configured using attributes. Attribute values are only used to initialize the element, so it is pointless to modify them later. Also, JS properties are not reflected to attributes, so the DOM does not change during interaction.

All valid attributes are:
  - `width` and `height` specify rendering dimensions. See the FIXME example for an in-depth explanation and sizing options.
  - `src` is the source image URL. Can be both relative or absolute, but note that cross-origin images need to be served with [CORS headers](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS).
  - [`inert`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/inert) makes the planet/panorama non-interactive. This also means that scrolling (over the image) is propagated to a parent scrollable element, such as the page itself.
  - `mode` specifies one of the two cardinal viewing modes: `"planet"` or `"pano"`. When absent, the `"planet"` value is used.

## JS/DOM


## Events
