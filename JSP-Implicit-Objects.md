The scriptlets and expressions written in a JSP page do not stand alone as a complete programthey need an environment in which to operate. The JSP container provides this environment and makes it accessible to the page author through what are called implicit objects.


These implicit objects are created by container-generated statements at the beginning of the _jspService() method and are assigned predetermined names that are the same in all JSP pages.

There are total 9 implicit objects available in JSP.

## 9 Implicit Objects and thier Types

| Implicit Object  | Type |
| ------------- | ------------- |
| request  | 	javax.servlet.http.HttpServletRequest  |
| response  | javax.servlet.http.HttpServletResponse  |
| pageContext  | javax.servlet.jsp.PageContext  |
| session  | javax.servlet.http.HttpSession  |
| application  | javax.servlet.ServletContext  |
| out  | javax.servlet.jsp.JspWriter  |
| config  | javax.servlet.ServletConfig |
| page  | java.lang.Object |
| exception  | javax.servlet.jsp.JspException  |

## 9 Implicit Objects in JSP Page

diagram here

## 9 Implicit Objects Description
1. request - The HttpServletRequest object that was passed to _jspService().
1. response - The HttpServletResponse object that was passed to _jspService().
1. pageContext - A means of accessing page, request, session, or application attributes.
1. session - The current HttpSession object, if one exists.
1. application - The servlet context object.
1. out - The JspWriter response output stream object.
1. config - The servlet configuration object.
1. page - A reference to the current instance of the JSP class itself.
1. exception - An uncaught exception (valid in error pages only).