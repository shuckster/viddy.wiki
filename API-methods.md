# `viddy` 🍊 docs

```js
import { viddy, viddyWell } from "viddy";
```

## API methods

- `viddy` methods return a single result, or `undefined`.
- `viddyWell` returns an array of results in order of likeliness.

Nearly all API methods share the same function signature:

| methods                            | resolves query to                                                                                                                                                                                                                                       |
| ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `viddy.for(Query)`                 | a DOM element                                                                                                                                                                                                                                           |
| `viddy.forCta(Query)`              | as `viddy.for`, but prefers `button` and `anchor` elements                                                                                                                                                                                              |
| `viddy.forInput(Query)`            | as `viddy.for`, but prefers `input` (non-buttons), `select`, and `textarea` elements                                                                                                                                                                    |
| `viddy.selectorOf(Query)`          | a unique CSS selector that points to the element                                                                                                                                                                                                        |
| `viddy.valueOf(Query)`             | uses `viddy.forInput` to find an input and return its value                                                                                                                                                                                             |
| `viddy.waitFor(Query)`             | Promise that returns a CSS selector, waiting first for the element to appear in the DOM if necessary, within a timeout set with option `{ timeoutInMs }` that defaults to 5 seconds                                                                     |
| `viddy.waitForCta(Query)`          | as `viddy.waitFor`, but prefers `button` and `anchor` elements                                                                                                                                                                                          |
| `viddy.waitForValue(value,Query)` | Waits for a form `input` (non-buttons), `select`, or `textarea` with the specified value, resolves a Promise with its CSS selector if found                                                                                                             |
| `viddy.waitForIdle(Query)`         | Waits for the DOM to stop updating within 500ms, timing out after 5 seconds. Change these with { withinMs: 500, timeoutInMs: 5000 } options                                                                                                             |
| `viddy.innerText(Query)`           | Extract the innerText of an element                                                                                                                                                                                                                     |
| `viddy.matchText(needle,Query)`   | Searches innerText of query for needle. If needle is a string, all innerText is returned. If needle is a RegExp, the portion of text matching it will be returned. If capture-groups are specified in the RegExp, the full match-array will be returned |
| `viddy.hasContent(Query)`          | true/false (for both `viddy`/`viddyWell`)                                                                                                                                                                                                               |

(Read about the [Query](https://github.com/shuckster/viddy/wiki#query-specification) spec.)

Note that the `viddy.waitForValue()` and `viddy.matchText()` signatures differ in that a string/RegExp is expected as the first argument, eg:

```js
const result = viddy.matchText(/uk/i, { pattern: "Country:" });
// "UK"

const css = await viddy.waitForValue("uk", "Country:");
// "select#country"
```