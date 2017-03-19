We are using the [Google Java code style](https://google.github.io/styleguide/javaguide.html).

Code style is enforced by [Checkstyle](http://checkstyle.sourceforge.net/). If you notice any missing rules, either add them or contact kubik369.

You can check the codestyle on your local machine by downloading [Checkstyle](http://downloads.sourceforge.net/project/checkstyle/checkstyle/7.6/checkstyle-7.6-all.jar) into the root of the project and executing this command:

```
java -jar checkstyle-7.6-all.jar -c checkstyle.xml src/main/graphgui
```

### Javadoc

For shorter descriptions without `@params` use single line javadocs as such:

```
/** Retrieves the X-coordinate of the vertex */
public double getX() {
  return this.x;
}
```

For multiline docs, do not use the first line starting with `/**`. If there are any `@params`, separate the method description and params with an empty line. However, subsequent params follow without any empty lines:

```
/**
 * Retrieves the X-coordinate of the vertex
 *
 * @return X-coordinate of the vertex
 */
public double getX() {
  return this.x;
}
```