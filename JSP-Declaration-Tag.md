JSP declarations basically allow you to declare a method in the JSP page, and then you can call them from the same JSP page.

So it's very useful like any normal code that you create. If you need to execute some code over and over again, you simply encapsulate it in a method declaration.

## The Syntax of JSP Declaration Tag
```java
<%!  Declaration %>
```
## JSP Declaration Tag Examples
### Example 1: Variables declaration
In this example, we have declared two variables inside declaration tag and displayed them on a client using expression tag.
```
<html> 
<head>
 <title>Declaration tag Example1</title>
</head>
<body> 
<%! String name="Ramesh"; %> 
<%! int age=27; %> 
<%= "Name is: "+ name %><br>
<%= "AGE: "+ age %> 
</body> 
</html>
```