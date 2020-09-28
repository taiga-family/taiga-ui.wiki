A simple service to generate unique id strings.

### How to use

```ts
@Directive({
  selector: '[selector]'
})
export class MyDirective {
  @HostBinding('attr.id')
  readonly id = this.idService.generate():

  constructor(private readonly idService: TuiIdService) {}
}
```