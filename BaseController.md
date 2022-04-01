# BaseController

## Utility methods

### `async postConstructor()`
Any controller is unique inside Lynx, and any controller is not recreated to manage the a request.

This method is called only when the constructed has been completed. Since this method is async, it can be used to perform some initialization that needed the use of the await keyword.
It is possible to override this method to perform any async initialization.
#### Example
We typically use this method to create a logic folder inside the `Media` entity system, in order to manage uploaded media.
```typescript
...

```