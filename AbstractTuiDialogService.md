Helps you create services to show modal dialogs with [[TuiDialogHostComponent]].

## How to use

* Extend this class with your service and provide your dialog implementation options interface in place of generic.

* Implement `protected abstract readonly defaultOptions: T` for default values of those options.

* Implement `protected abstract readonly component: PolymorpheusContent<Dialog<T>>` with base component for your dialogs

* Provide your newly created service as [[TUI_DIALOGS]].

Now you can inject your service and show dialogs with its public method:
```ts
open<G>(
    content: PolymorpheusContent<TuiBaseDialogContext<G> & T>,
    options: Partial<T> = {},
): Observable<G>
```