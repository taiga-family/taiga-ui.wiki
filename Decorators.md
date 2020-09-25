## tuiPure

Memoization decorator that can be used on getters and pure methods to
eliminate unnecessary calculations

### Usage

```ts
@tuiPure
get lazy(): T {
    return computeT(this.value); // <-- calculates and remembers it after requested for the first time
}

get filtered(): G[] {
    return this.filter(this.value);
}

@tuiPure
private filter(value: G[]): G[] { // <-- does not recalculate unless value has changed
    return value.filter(pureCondition);
}
```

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