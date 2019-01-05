We use JSP expression tag to compute some type of expression and the result of that is included in the HTML page that's returned to the browser.

Expression tag evaluates the expression placed in it, converts the result into String and send the result back to the client through response implicit object.

## The Syntax of JSP Expression Tag
```java
<%= expression %>
```
## JSP Expression Tag Examples
### Convert String to Upper Case Example
Here is sample snippet which basically convert this string to all caps or to all upper case.
```java
<html>
   <body>
	Converting a string to uppercase:
	<%=new String("Hello World").toUpperCase()%>
   </body>
</html>
```
Output:
```
Converting a string to uppercase: HELLO WORLD
```

### Mathematical Expressions Example

```java
<html>
   <body>
	25 multiplied by 4 equals 
	<%=25 * 4%>
   </body>
</html>
```
Output:
```
25 multiplied by 4 equals 100
```
### Boolean Expressions Example

```java
<html>

<body>
	Is 75 less than 69?
	<%=75 < 69%>
</body>

</html>
```
Output:
```
Is 75 less than 69? false
```
## Real time Examples
In real time projects, we use JSP expression tag to get values from implicit objects. For example:
```java
<%=request.getAttribute("projectName")%>
<%= application.getAttribute("MyName") %>
```
We also use JSP expression tag to display value of Strings or Objects.
For example, consider we have Task class with id and name as fields:
```java
public class Task {
     private int id;
     private String name;
     // getter and setters
```
Now can display name values of each fields of Task class:
```java
<%= task.getName() %>
<%= task.getId() %>