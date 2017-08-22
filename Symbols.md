## Set a symbolic property

```js
import { Symbolic } from '@chialab/proteins';

const OWNER_SYMBOL = new Symbolic('owner');
const scope = {};

OWNER_SYMBOL.set(scope, 11);
console.log(scope.owner); // undefined
console.log(OWNER_SYMBOL.get(scope)); // 11
```

## Check if symbolic property is defined

```js
import { Symbolic } from '@chialab/proteins';

const OWNER_SYMBOL = new Symbolic('owner');
const scope = {};

console.log(OWNER_SYMBOL.has(scope)); // false
OWNER_SYMBOL.set(scope, 11);
console.log(OWNER_SYMBOL.has(scope)); // true
OWNER_SYMBOL.destroy(scope);
console.log(OWNER_SYMBOL.has(scope)); // false
```
