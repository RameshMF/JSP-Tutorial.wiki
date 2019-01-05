The JSP include directive is used to include the contents of any resource it may be JSP file, HTML file or text file. The include directive includes the original content of the included resource at page translation time (the JSP page is translated only once so it will be better to include static resource).

The include directive merges the contents of another file at translation time into the .jsp file.

## An Advantage of include Directive
Code Reusability. For example, we can create a separate header.jsp and footer.jsp pages and include in all other pages using include directive. Instead of keeping the same code in each file, just extract common code as a separate file and include in respective places.

## Syntax of Include Directive
```jsp
<%@ include file="filename" %>
```
where filename is an absolute or relative pathname interpreted according to the current servlet context.

Example:
```jsp
<%@ include file="/header.html" %>
<%@ include file="/doc/legal/disclaimer.html" %>
<%@ include file="sortmethod" %>
```
## JSP Include Directive Example
Let's create two JSP files named header.jsp and footer.jsp.
### header.jsp
```jsp
<%@page import="java.time.LocalDate"%>
<%@ page language="java" contentType="text/html; charset=ISO-8859-1"
    pageEncoding="ISO-8859-1"%>
<!DOCTYPE html>
<html>
<head>
<meta charset="ISO-8859-1">
<title>Insert title here</title>
</head>
<body>
	<div>
		<h1> Header Section</h1>
		Today is: <%= LocalDate.now() %>  
	</div>
</body>
</html>
```
### footer.jsp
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
     <div>
		<h1> Footer Section</h1>
	</div>
</body>
</html>
```
### index.jsp
Now, let's create the main page named index.jsp. We will use include directive to include header.jsp and footer.jsp in index.jsp page.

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
	<%@ include file="include/header.jsp" %>
		
		<h1>
			Inside Body Section
		</h1>
	
	<%@ include file="include/footer.jsp" %>
</body>
</html>
```
### Output

diagram here
 