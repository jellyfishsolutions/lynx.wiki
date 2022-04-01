# BaseController

## Utility methods

### `async postConstructor()`
Any controller is unique inside Lynx, and any controller is not recreated to manage the a request.

This method is called only when the constructed has been completed. Since this method is async, it can be used to perform some initialization that needed the use of the await keyword.
It is possible to override this method to perform any async initialization.
#### Example
We typically use this method to create a logic folder inside the `Media` entity system, in order to manage uploaded media.
```typescript
const UPLOAD_PATH = '/cms_assets/';

@Route('/admin/assets')
export default class AssetController extends BaseController {
    private static folder: Media;

    async postConstructor() {
        await super.postConstructor();
        AssetController.folder = await Media.mkdir(UPLOAD_PATH);
    }

    ...
}


```

### `public addToContext(req: Request, key: string, value: any)`
Add a value to the current request context. Any variable added with this method will available in the template context thought the `render` method.

Parameters:
* req: the current Request
* key: the key of the value to add
* value: the value to add

#### Example

```typescript
@Route("/")
export default class MainController extends BaseController {
    @Name("fe_index")
    @AsyncVerify(authUser)
    @GET("/")
    async goIndex(req: Request): Promise<Response> {
        this.addToContext(req, "title", this.tr("fe.titles.home-page", req));
        return this.render("frontend/index", req);
    }
}
```

Inside the template:
```njk
{% block body %}

  <h1 class="h3 mb-0 text-gray-800">{{ title }} </h1>
    
{% endblock %}
```