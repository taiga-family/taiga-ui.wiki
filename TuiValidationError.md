```ts
TuiValidationError<T extends object = {}>
```
is a wrapper class for error object with a context

### How to use

```ts
import {TuiValidationError} from '@taiga-ui/cdk';

// ...
export function superComputerValidator(field: AbstractControl): Validators | null {
    return field.value === '42'
        ? null
        : {
              other: new TuiValidationError('Wrong answer'),
          };
}
```