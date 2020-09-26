Filters an array by provided pure function and any additional arguments.

### How to use

* Import `TuiFilterPipeModule`
* Add function to your component code
```ts
readonly filter = (item: string, search: string) => String(item).includes(search);

query = '';

items = ['Item 1', 'Item 2', ... ];
```
* Add to template
```html
<div *ngFor="let item of items | tuiFilter: filter: query">
```