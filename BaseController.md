# BaseController

## Index
* [Responses](#responses)
  * [`error`](#errorstatus-number-message-string-statuserror)
  * [`render`](#renderview-string-req-request-context-any-renderresponse)
  * [`redirect`](#redirectroutename-string-routeparams-any-redirectresponse)
  * [`download`](#downloadpath-string--media-options-fileoptions-fileresponse)
  * [`next`](#next-skipresponse)
  * [`xml`](#xmlview-string-req-request-context-any-xmlresponse)
* [Utility methods](#utility-methods)
  * [`postConstructor`](#async-postconstructor)
  * [`addToContext`](#public-addtocontextreq-request-key-string-value-any)
  * [`route`](#routename-string-parameters-any-string)
  * [`addFlashMessage`](#addflashmessagemsg-flashmessage-req-request)
  * [`addSuccessMessage`](#addsuccessmessagemsg-string-req-request)
  * [`addErrorMessage`](#adderrormessagemsg-string-req-request)
* [Send Emails](#send-emails)
  * [`sendRawMail`](#async-sendrawmaildest-string--string-subject-string-text-string-html-string)

## Responses

### `error(status: number, message: string): StatusError`

Utility method to generate an error with a status code. This method should be used instead of the usual throw new Error(msg). In this way, a proper HTTP status code can be used (for example, 404 or 500), instead of the default 400.

Parameters:
* status: the http status code to return
* message: the error message
* return a new @type StatusError object

#### Example

```typescript
@Route(APISettings.baseUrl + '/customers')
export default class CustomersController extends BaseController {
    @API()
    @Verify(notCustomerUser)
    @Body('d', loginSchema)
    @POST('/login')
    async performLogin(
        d: ValidateObject<{ email: string; password: string }>,
        req: Request
    ) {
        if (!d.isValid) {
            throw this.error(403, 'empty email or password');
        }
        ....
    }
}
```

### `render(view: string, req: Request, context?: any): RenderResponse`
Generate a web page starting from a template and using a generated context.

Parameters:
* view: the name of the view
* req: the request object
* context: a plain object containing any necessary data needed by the view

Notes:
The `view` parameter shall be the name of the view, that is the relative path of the view without the extension, starting from the `views` folder of the module.

#### Example
```typescript
...
return this.render('frontend/forgot-password', req, {
    emailError: true,
});
```



### `redirect(routeName: string, routeParams?: any): RedirectResponse`
Redirect the current route to another.
This method uses the [`route` function](#routename-string-parameters-any-string) to generate the redirect url.

Parameters:
* routeName: the new of the target route
* routeParams: a plain object containing the parameters for the route.

#### Example
```typescript
@GET("/")
async index(): Promise<Response> {
    return this.redirect("fe_login_view");
}
```

### `download(path: string | Media, options?: FileOptions): FileResponse`
Generate a response suitable to file download. This method can also be used to generate images of specific dimensions.

Parameters:
* path: the string path of the file, or a Media object to be downloaded
* options: options to correctly generate the output file

Notes:
This method correctly works with both file path or the `Media` entity, that encapsulate, for example, an uploaded resource.
Moreover, the `options` parameter allows to specify the width and/or height of the final image, that is resized.
If a file path is specified, it is used directly to the usual `download` express implementation:
```typescript
...
res.download(path);
```

#### Example

Usage with the `Media` entity
```typescript
    @Name('preview_gallery_element_2')
    @GET('/gallery2/preview/')
    async mediaPreview(req: Request) {
        let id = req.query.id as any;
        let media = await MediaEntity.findBySlugOrId(id);
        if (!media) {
            throw this.error(404, 'Media not found');
        }
        if (media.mimetype == 'image/svg+xml') {
            return this.download(media);
        }
        return this.download(media, { width: 300 });
    }
```

### `next(): SkipResponse`

Generate a skip response. In this particular case, the original Express `next()` will be executed, causing the controller chain to continue its execution.

### `xml(view: string, req: Request, context?: any): XmlResponse`
Generate a response as an Xml file, but starting from a standard Nunjucks template.
This response is very similar to the standard render response. The main difference is the `contentType`, set to `application/xml`.
Moreover, the flash messages are ignored.

Parameters:
* view: the name of the view
* req: the request object
* context: a plain object containing any necessary data needed by the view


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

### `addToContext(req: Request, key: string, value: any)`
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

### `route(name: string, parameters?: any): string`
This method generates a url to a route starting from the route name and optionally its parameters. If a parameter not is used to generate the route url, it will be appended as a query parameter.

Parameters:
* name: the name of the route
* parameters: a plain object containing the parameters for the route.

#### Example
With the following method, annotated with `Name`,
```typescript
...
    @Name('ajax-selection')
    @API()
    @GET('/ajaxRequest/:entityName/:id/:field')
    async ajaxRequest(
        entityName: string,
        id: any,
        field: string,
        req: Request
    ) {
        return this.performAjaxRequest(entityName, id, field, req);
    }
```

```typescript
this.route('ajax-selection', { entityName: 'name', id: 1, field: 'test' })  
```
results to `/ajaxRequest/name/1/test`.

```typescript
this.route('ajax-selection', { entityName: 'name', id: 1, field: 'test', page: 5, order: 'creation' })  
```
results to `/ajaxRequest/name/1/test?page=5&order=creation`.

```typescript
this.route('no_tagged_name', { page: 5, id: 1 })  
```
results to `no_tagged_name?page=5&id=1`.

### `addFlashMessage(msg: FlashMessage, req: Request)`
Add a flash message in the current request.
Internally, the [`express-flash-message`](https://www.npmjs.com/package/express-flash-message) is used.

Usually, `addSuccessMessage` and `addErrorMessage` are used instead of this method.

### `addSuccessMessage(msg: string, req: Request)`
Add a success flash message in the current request.

Parameters:
* msg: the string (can be localized) of the message
* req: the request


### `addErrorMessage(msg: string, req: Request)`
Add an error flash message in the current request.

Parameters:
* msg: the string (can be localized) of the message
* req: the request

## Send Emails
The `BaseController` class defines methods to directly send emails, using the client configured globally in the application.

### `async sendRawMail(dest: string | string[], subject: string, text: string, html: string)`
Utility method to send emails from a controller.
This method is similar to the `sendMail` method, but define a lower level API. Indeed, it directly accepts the text and the html of the email, and not the templates urls.

Parameters:
* dest: the email destination (can also be an array of addresses)
* subject: the subject of the email
* text: the text version of the email
* html: the html version of the email

#### Example
```typescript
...
await this.sendRawMail("dest@mail.com", "Subject of the mail", "Text of the email", "<br>Html text of the <b>email</b>");
```
