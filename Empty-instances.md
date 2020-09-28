There is an opportunity to import the following empty entities:

```ts
export const EMPTY_QUERY = new QueryList<any>();
export const EMPTY_ARRAY: [] = [];
export const EMPTY_FUNCTION: Function = () => {};
export const EMPTY_VALIDATOR: ValidatorFn = () => null;
```

### How to use

```ts
import {EMPTY_QUERY} from '@tinkoff-ui/angular-cdk';

// ...
@ContentChildren(TuiTabDirective)
private readonly tabs: QueryList<TuiTabDirective> = EMPTY_QUERY;
```