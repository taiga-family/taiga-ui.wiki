Allows you to do some checks and report issues in Dev mode.

### Usage

```ts
export function clamp(value: number, min: number, max: number): number {
    tuiAssert.assert(!isNaN(value));
    tuiAssert.assert(!isNaN(min));
    tuiAssert.assert(!isNaN(max));
    tuiAssert.assert(max >= min);

    return Math.min(max, Math.max(min, value));
}
```

This will print assertion failed messages if `NaN` gets passed as an argument or `min` and `max` are swapped.

It helps you to spot issues in your logic where TypeScript can't help early and in runtime.