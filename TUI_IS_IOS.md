A token with a factory. It takes [[TUI_IS_MOBILE]] and if it is true detects iOS devices with a regex

### How to use
```ts
import {TUI_IS_IOS} from '@taiga-ui/cdk';

// ...
constructor(@Inject(TUI_IS_IOS) isIos: boolean) {}
// ...
```