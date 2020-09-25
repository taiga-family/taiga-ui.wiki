A service to display content such as dropdowns in portal above all application content. Supports components and templates.

## Public API

* `add<C>(componentFactory: ComponentFactory<C>, injector: Injector): ComponentRef<C>`

* `remove<C>({hostView}: ComponentRef<C>)`

* `addTemplate<C>(templateRef: TemplateRef<C>, context?: C): EmbeddedViewRef<C>`

* `removeTemplate<C>(viewRef: EmbeddedViewRef<C>)`