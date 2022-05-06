# `viddy` 🍊 docs

```js
import { viddy, viddyWell } from 'viddy'
```

Scroll down for:

- [Query specification](#query-specification)
- [API methods](#api-methods)
- [Installation / Imports](#installation--imports)

## Query specification

`viddy` API methods accept objects in the following format:

```js
Query {
  pattern: String|RegExp
  selector: CSSSelectorString
  pickParent: CSSSelectorString
  near: Query
  above: Query
  below: Query
  leftOf: Query
  rightOf: Query
  containedBy: Query
}
```

More detail in the [index.d.ts](https://github.com/shuckster/viddy/blob/master/index.d.ts) file.

| props         | used for                                                                                 |
| ------------- | ---------------------------------------------------------------------------------------- |
| `pattern`     | Visible innerText to search. If a string, the match will be case-insensitive             |
| `selector`    | You can use a regular CSS selector instead of `pattern` (but not in conjunction with it) |
| `near`        | Filter elements by how close they are to this one                                        |
| `above`       | Choose only elements above this one                                                      |
| `below`       | Choose only elements below this one                                                      |
| `leftOf`      | Choose only elements to the left of this one                                             |
| `rightOf`     | Choose only elements to the right of this one                                            |
| `containedBy` | Choose only elements that are contained within this one                                  |
| `pickParent`  | Walk up the DOM tree from the result and return the parent that matches this selector    |

```js
let els = viddyWell.for({
  pattern: /open/,
  near: {
    pattern: 'your account',
    rightOf: 'blog title',
    near: 'settings'
  }
})
```

`pattern` is implicit if string/RegExp is the first argument:

```js
let els = viddyWell.for(/open/, {
  near: {
    pattern: 'your account',
    rightOf: 'blog title',
    near: 'settings'
  }
})
```

```js
let els = viddyWell.for(/open/, {
  near: ['your account', { rightOf: 'blog title', near: 'settings' }]
})
```

## API methods

- `viddy` methods return a single result, or `undefined`.
- `viddyWell` returns an array of results in order of likeliness.

Nearly all API methods share the same function signature:

| methods                               | resolves query to                                                                                                                                                                                                                                       |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `viddy.for(...query)`                 | a DOM element                                                                                                                                                                                                                                           |
| `viddy.forCta(...query)`              | as `viddy.for`, but prefers `button` and `anchor` elements                                                                                                                                                                                              |
| `viddy.forInput(...query)`            | as `viddy.for`, but prefers `input` (non-buttons), `select`, and `textarea` elements                                                                                                                                                                    |
| `viddy.selectorOf(...query)`          | a unique CSS selector that points to the element                                                                                                                                                                                                        |
| `viddy.valueOf(...query)`             | uses `viddy.forInput` to find an input and return its value                                                                                                                                                                                             |
| `viddy.waitFor(...query)`             | Promise that returns a CSS selector, waiting first for the element to appear in the DOM if necessary, within a timeout set with option `{ timeoutInMs }` that defaults to 5 seconds                                                                     |
| `viddy.waitForCta(...query)`          | as `viddy.waitFor`, but prefers `button` and `anchor` elements                                                                                                                                                                                          |
| `viddy.waitForValue(value, ...query)` | Waits for a form `input` (non-buttons), `select`, or `textarea` with the specified value, resolves a Promise with its CSS selector if found                                                                                                             |
| `viddy.waitForIdle(...query)`         | Waits for the DOM to stop updating within 500ms, timing out after 5 seconds. Change these with { withinMs: 500, timeoutInMs: 5000 } options                                                                                                             |
| `viddy.innerText(...query)`           | Extract the innerText of an element                                                                                                                                                                                                                     |
| `viddy.matchText(needle, ...query)`   | Searches innerText of query for needle. If needle is a string, all innerText is returned. If needle is a RegExp, the portion of text matching it will be returned. If capture-groups are specified in the RegExp, the full match-array will be returned |
| `viddy.hasContent(...query)`          | true/false (for both `viddy`/`viddyWell`)                                                                                                                                                                                                               |

Note that the `viddy.waitForValue()` and `viddy.matchText()` signatures differ in that a string/RegExp is expected as the first argument, eg:

```js
const result = viddy.matchText(/uk/i, { pattern: 'Country:' })
// "UK"

const css = await viddy.waitForValue('uk', 'Country:')
// "select#country"
```

## Installation / Imports

```
$ pnpm i viddy
```

```js
// ESM:
import { viddy, viddyWell } from 'viddy'

// CJS:
const { viddy, viddyWell } = require('viddy')
```

```html
<!-- Browser/UMD: -->
<script src="https://unpkg.com/viddy/dist/browser/viddy.browser.js"></script>
<script>
  const { viddy, viddyWell } = libViddy
</script>
```
