# App class

## Index

## Properties 

### `customResizeFunction: ResizeFunction | null`
Allows to customize the image resizing function, that will be executed automatically when a new file is downloaded.
The cache system will automatically work; this function shall only execute the image resizing.

### `customErrorController: ErrorController`
This property allow the customization of the standard error controller.
It is necessary to overriding the standard methods available in the `ErrorController` class, in order to customize the standard error management behaviour.  

## Methods

### `async executeMigrations()`
This method will execute the migrations. By default, this method will be executed automatically during the app startup.

### `startServer(port: number)`
Starting the http server on the specified port.

Parameters:
* port: the listening port of the http server

### `async postConstructor()`

