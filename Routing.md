Routing is how you define a handler for every request. A Route consists three properties:
* HTTP method - `DELETE`, `GET`, `HEAD`, `PATCH`, `POST`, `PUT`, `OPTIONS`, `TRACE`
* Path - `/hello-world`, `/users`, `/users/{id}`
* Handler - `RequestHandler` Functional Interface, `(request, response) -> response`
To create a Route, Router has methods that represent for each HTTP method:
```java
router
   .delete("/users/{id}", (request, response) -> response.status(204))
   .get("/users", (request, response) -> response.body(users))
   .post("/users", request, response) -> response.status(HttpStatus.CREATED))
```
`Router` object is passed in as `Function` to `Kitty.create()` method.
```java
Kitty.create(router -> router
   .get(...)
   .post(...)
).run();
```
***
[Getting Started](https://github.com/kitty-project/kitty/wiki/Getting-Started) | [Request](https://github.com/kitty-project/kitty/wiki/Request)
