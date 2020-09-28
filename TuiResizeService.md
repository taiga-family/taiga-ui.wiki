A service to watch for element resize, based on [`ResizeObserver`](https://developer.mozilla.org/en-US/docs/Web/API/Resize_Observer_API) using [@ng-web-apis/resize-observer](https://github.com/ng-web-apis/resize-observer) falling back to polling when not supported. Can be used through [[TuiResizeDirective]].

### How to use
```ts
@Directive({
  selector: '[selector]',
  providers: [TuiDestroyService, TuiResizeService],
})
export class MyDirective {
  constructor(
    readonly resize$: TuiResizeService,
    readonly destroy$: TuiDestroyService,
  ) {
    resize$
      .pipe(takeUntil(destroy$))
      .subscribe(() => {
        console.log('resized');
      });
  }
}
```