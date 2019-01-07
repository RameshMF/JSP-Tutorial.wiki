There are actually two categories of JSP tags.

## JSP Custom Tags
One is that you have JSP custom tags. That's where you can write your own, custom code and implement that code and use it as a tag. Check out this article to create your own custom JSP tags.

## JSP Standard Tag Library (JSTL)
There's also another category called The JavaServer Pages Standard Tag Library (JSTL) encapsulates core functionality common to many JSP applications. Instead of mixing tags from numerous vendors in your JSP applications, JSTL allows you to employ a single, standard set of tags. This standardization allows you to deploy your applications on any JSP container supporting JSTL and makes it more likely that the implementation of the tags is optimized.

JSTL has tags such as iterators and conditionals for handling flow control, tags for manipulating XML documents, internationalization tags, tags for accessing databases using SQL, and commonly used functions.

## JSTL Dependencies or Jars
You used jstl and jstl api jars, I would like to know what are the differences between them?

javax.servlet.jsp.jstl-api-1.2.1.jar - This contains the JSTL API interfaces and support classes. However a large number of the interfaces do not have implementation classes.

javax.servlet.jsp.jstl-1.2.1.jar - This contains an implementation of the JSTL API. This code implements all of the interface from the API above.

Here are the links to download jstl jars:

https://mvnrepository.com/artifact/org.glassfish.web/javax.servlet.jsp.jstl/1.2.1

https://mvnrepository.com/artifact/javax.servlet.jsp.jstl/javax.servlet.jsp.jstl-api/1.2.1


Copy the two JAR files

- javax.servlet.jsp.jstl-1.2.1.jar
- javax.servlet.jsp.jstl-api-1.2.1.jar

In Eclipse, paste the two JAR files to your project directory: WebContent/WEB-INF/lib

## Classification of The JSTL Tags
The JSTL tags can be classified, according to their functions, into the following JSTL tag library groups that can be used when creating a JSP page −

diagram here

1. Core Tags

1. Formatting tags

1. SQL tags

1. XML tags

1. JSTL Functions

### 1. JSTL Core Tags 
JSTL Core tags provide support for iteration, conditional logic, catch exception, url, forward or redirect response etc. To use JSTL core tags, we should include it in the JSP page like below.
```jsp
<%@ taglib uri="http://java.sun.com/jsp/jstl/core" prefix="c" %>
```
In this article, we will look into important JSTL core tags.

### 2. JSTL Formatting Tags
JSTL Formatting tags are provided for formatting of Numbers, Dates and i18n support through locales and resource bundles. We can include these jstl tags in JSP with below syntax:
```jsp
<%@ taglib uri="http://java.sun.com/jsp/jstl/fmt" prefix="fmt" %>
```
### 3. JSTL SQL Tags
JSTL SQL Tags provide support for interaction with relational databases such as Oracle, MySql etc. Using JSTL SQL tags we can run database queries, we include these JSTL tags in JSP with below syntax:
```jsp
<%@ taglib uri="http://java.sun.com/jsp/jstl/sql" prefix="sql" %>
```
### 4. JSTL XML Tags
JSTL XML tags are used to work with XML documents such as parsing XML, transforming XML data and XPath expressions evaluation. Syntax to include JSTL XML tags in JSP page is:
```jsp
<%@ taglib uri="http://java.sun.com/jsp/jstl/xml" prefix="x" %>
```
### 5. JSTL Functions Tags
JSTL tags provide a number of functions that we can use to perform common operation, most of them are for String manipulation such as String Concatenation, Split String etc. Syntax to include JSTL functions in JSP page is:
```jsp
<%@ taglib uri="http://java.sun.com/jsp/jstl/functions" prefix="fn" %>
```

## Benefits of JSP Custom Tags
* Minimize the amount of scriptlet code in a JSP
* Avoids dumping thousands of lines of code in a JSP
* JSP page is simple … main focus of JSP is only the presentation
* Tag is reusable

