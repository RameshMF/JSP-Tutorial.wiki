In this short article, how to send a temporary redirect response to the client using the specified redirect location URL and clears the buffer.

In JSP we have response implicit object that will receive the generated HTML output. response implicit object is an instance of HttpServletResponse class.

HttpServletResponse.sendRedirect(String location) throws IOException - Sends a temporary redirect response to the client using the specified redirect location URL and clears the buffer.

## Send Redirect in JSP Page Example
Let's create two JSP pages - page1.jsp and page2.jsp.

Now we will write a code to redirect from page1 to page2.
### page1.jsp
```jsp
<%@ page language="java" contentType="text/html; charset=ISO-8859-1"
    pageEncoding="ISO-8859-1"%>
<!DOCTYPE html>
<html>
<head>
<meta charset="ISO-8859-1">
<title>Insert title here</title>
</head>
<body>
	<h1> Inside Page 1 </h1>
	
	<%

        String redirectURL = "http://localhost:8080/jsp-tutorial/redirect/page2.jsp";

        response.sendRedirect(redirectURL);

    %>
	
</body>
</html>
```
### page2.jsp
```jsp
<%@ page language="java" contentType="text/html; charset=ISO-8859-1"
    pageEncoding="ISO-8859-1"%>
<!DOCTYPE html>
<html>
<head>
<meta charset="ISO-8859-1">
<title>Insert title here</title>
</head>
<body>
	<h1>Inside page 2</h1>
</body>
</html>
```
when you hit http://localhost:8080/jsp-tutorial/redirect/page1.jsp link in browser will navigate to http://localhost:8080/jsp-tutorial/redirect/page2.jsp link with below screen:

diagram here