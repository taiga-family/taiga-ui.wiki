A service to terminate subscriptions upon component/directive removal.

### How to use

```ts
import {TuiDestroyService} from '@taiga-ui/cdk';

@Directive({
  selector: '[selector]',
  providers: [TuiDestroyService],
})
export class MyDirective {
  constructor(
    destroy$: TuiDestroyService,
    {nativeElement}: ElementRef<HTMLElement>
  ) {
    fromEvent(nativeElement, 'click')
      .pipe(takeUntil(destroy$))
      .subscribe(() => {
        console.log('click');
      });
  }
}
```