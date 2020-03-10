1. Clone and install **Kitty** project.
```shell
$ git clone https://github.com/kitty-project/kitty`
$ cd kitty
$ git checkout develop
$ ./mvnw install
```
2. Create a Maven project and the dependency to the **pom.xml** file.
```xml
<dependency>
    <groupId>com.julianjupiter.kitty</groupId>
    <artifactId>kitty</artifactId>
    <version>0.0.1-SNAPSHOT</version>
</dependency>
```
Check out complete [pom.xml](https://github.com/kitty-project/kitty-sample/blob/master/pom.xml) from sample application.

3. Create Java class.
```java
import com.julianjupiter.kitty.Kitty;

public class HelloWorld {
    public static void main(String[] args) {
        Kitty.create(router ->
                router.get("/hello-world", (request, response) -> response.body("Hello world!"))
        ).run();
    }
}
```
4. Build and run.
```shell
$ ./mvnw package
$ java -jar ./target/<your-app>.jar
```
Access the endpoint in your browser or any client (curl, Insomnia, Postman).
```
http://locahost:7000/hello-world
```
5. Stop the application by pressing `Ctrl + C`.

***
[Home](https://github.com/kitty-project/kitty/wiki/Home) | [Routing](https://github.com/kitty-project/kitty/wiki/Routing)