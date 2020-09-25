Helps you create services to show modal dialogs with [[TuiDialogHostComponent]].

Simply extend this class with your service and provide your dialog implementation options interface in place of generic.

Also implement `protected abstract readonly defaultOptions: T` for default values of those options.

Then provide your base dialog component with [[TUI_DIALOG]] and your newly created service as [[TUI_DIALOGS]].

Now you can inject your service and show dialogs with its public method:
```ts
open<G>(
    content: PolymorpheusContent<TuiBaseDialogContext<G> & T>,
    options: Partial<T> = {},
): Observable<G>
```