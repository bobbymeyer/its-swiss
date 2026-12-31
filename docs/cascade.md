# the cascade

Every file states its own layer, and the order is declared before the first
import:

```css
@layer its-swiss.tokens, its-swiss.faces, its-swiss.reset, its-swiss.type,
       its-swiss.grid, its-swiss.components, its-swiss.transitions;
```

Everything is inside `@layer`, so any application rule wins without effort. A
stylesheet the application adds after the library takes its place in the order
from where its layer is first named.

`its-swiss.css` is the whole library in one `<link>`; the Rails helper writes
the seven separately. Both resolve identically.
