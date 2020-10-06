A set of utils to calculate math

- **round**, **floor** and **ceil** with fixed common problems of the native implementation
- **inRange** checks if the value is in range
- **normalizeToIntNumber** normalizes any number to an integer within inclusive range
- **quantize** rounds a number to the closest value in a fixed discrete series
- **clamp** clamps a value between two inclusive limits

### How to use

```
import {clamp} from '@tinkoff-ui/angular-cdk';

// ...
clamped = clamp(value, min, max)
// ...
```