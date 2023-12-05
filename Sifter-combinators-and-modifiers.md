## Sifter combinators

Sifter combinators composes multiple event-sifters to make a complex event-sifting logic from small parts.

All combinators are in `sifters` package.

### `Pipeline(...sifters)`

Combines a list of sifters into one. The resulting sifter accepts an input if *all* sub-sifters accept it. 

If any sub-sifter rejects the input, the combined sifter rejects with the result from the rejecting sub-sifter.

### `OneOf(...sifters)`

Combines a list of sifters into one. The resulting sifter accepts an input if *one of* sub-sifters accepts it.

If all sub-sifters rejects the input, the combined sifter rejects with message: `"blocked: any of sub-sifters didn't accept the event"` by default. You can customize rejection behavior by calling `.RejectWithMsg()/.RejectWithMsgFromInput()/.ShadowReject()` methods on it.


## Sifter modifiers

Sifter modifiers modifies behavior of the underlying sifter when it is composed via sifter combinators.

You can start modification by wrapping a sifter with `sifters.WithMod(sifter)`, then chain method calls on the wrapper.

### `.AcceptEarly()`

If a sifter modified by `.AcceptEarly()` are used in `Pipeline(...)` and the modified sifter accepts an event, the overall pipeline accepts it immediately, and all sifters after that sifter are skipped.

### `.OnlyIf(cond)`

If a sifter modified by `.OnlyIf(cond)` are used in `Pipeline(...)` or `OneOf(...)`, the combined sifter first applies `cond` to an input. Then,
- if `cond` *accepts* the input, the modified sifter is applied to the input normally.
- if `cond` *rejects* the input, the modified sifter is *skipped* and move to next.

`cond` can be arbitrary event-sifter. 

### `.OnlyIfNot(cond)`

The opposite of `.OnlyIf(cond)`.

- if `cond` *rejects* the input, the modified sifter is applied to the input normally.
- if `cond` *accepts* the input, the modified sifter is *skipped* and move to next.
