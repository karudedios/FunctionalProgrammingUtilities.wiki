### Description
Function whose only purpose is to return the same provided value.

### Example

```javascript
/* Regular Approach*/

let v = getRandomValue();
let oddAction = (n) => n * 2;

return v % 2 == 0 ? v : oddAction(v);

/* Identity Approach */

import { Identity } from "functional-programming-utilities";

let v = getRandomValue();
let oddAction = (n) => n * 2;

return (v % 2 === 0 ? Identity : oddAction)(v);
```

This isn't the best example, but there's probaby no *best* example, since Identity simply returns whatever you throw at him.