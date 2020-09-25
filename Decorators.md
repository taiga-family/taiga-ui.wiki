## tuiPure

Memoization decorator that can be used on getters and pure methods to
eliminate unnecessary calculations

## tuiDefaultProp

A decorator for @Input to not allow `undefined` values to go through.
Resets value to initial if `undefined` is passed. Also prints assertion error
to console in Dev mode and supports custom assertion to be passed.

### Usage

```ts
export function volumeAssertion(volume: number): boolean {
    return isFinite(volume) && volume >= 0 && volume <= 1;
}

...
@Input()
@tuiDefaultProp(volumeAssertion, 'volume can only change between 0 and 1')
volume = 1;
```

## tuiRequiredSetter

Similar to `tuiDefaultProp` above but for setters