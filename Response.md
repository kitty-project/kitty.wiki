`Response` represents HTTP server response message:
```java
response.contentType();
response.contentType(ContentType.APPLICATION_JSON);
response.html();
response.json();
response.xml();
response.body();
response.body("Hello world!");
response.status();
response.status(201);
response.render("index");
```