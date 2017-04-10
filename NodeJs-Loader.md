##### Node
In order to use CaffeineScript files directly in node, first:

```javascript
require('caffeine-mc/register');
```

And then you can require any `.caf` file just like you would any `.js` file. Note that `.js` files with the same base-name have priority when in the same directory.
