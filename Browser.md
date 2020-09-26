A set of functions to check User-Agent string for a browser

The following functions are available:

- isIE
- isFirefox
- isEdge
- isEdgeOlderThan

User-Agent string can be obtained with `USER_AGENT` token from [@ng-web-apis/common](https://github.com/ng-web-apis/common)

### How to use

```ts
import {isIE} from '@taiga-ui/cdk';

// ...
areThereProblems = isIE(ua);
// ...
```