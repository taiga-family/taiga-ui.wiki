A token with a factory. It takes [USER_AGENT](https://github.com/ng-web-apis/common) token and parses it with a complex Regex to detect users with mobile devices

### How to use
```ts
import {TUI_IS_MOBILE} from '@taiga-ui/cdk';

// ...
constructor(@Inject(TUI_IS_MOBILE) isMobile: boolean) {}
// ...
```