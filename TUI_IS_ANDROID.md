A token with a factory. It takes [[TUI_IS_MOBILE]] and [[TUI_IS_IOS]], returns `true` if the device is mobile but not iOS (technically includes Windows Phone, Blackberry etc.)

### How to use
```ts
import {TUI_IS_ANDROID} from '@taiga-ui/cdk';

// ...
constructor(@Inject(TUI_IS_ANDROID) isAndroid: boolean) {}
// ...
```