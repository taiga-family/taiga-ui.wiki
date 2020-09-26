Maps an item to a different thing through pure mapping function and any additional arguments.

### How to use

* Import `TuiMapperPipeModule`
* Add function to your component code
```ts
readonly mapper = (item, name: string) => {
  return {
    role: item.role,
    name,
  }
}

name = 'Alex';

raw = {
  role: 'Develper',
  enabled: true,
};
```
* Add to template
```html
<my-component [processed]="raw | tuiMapper : mapper : name">
```