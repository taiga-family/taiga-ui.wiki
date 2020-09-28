Allows you to add styles in directives.

### How to use

```ts
const STYLE = '...';

@Directive({
  selector: '[selector]',
})
export class MyDirective {
  constructor(service: TuiDirectiveStylesService) {
    service.addStyle(STYLE, 'MyDirective');
  }
}
```