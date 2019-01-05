Directives are instructions to the JSP container that describe what code should be generated.

Syntax of Directives:
```jsp
<%@ directive-name [attribute="value" attribute="value" ...] %>
```
Note: Zero or more spaces, tabs, and newline characters can be after the opening <%@ and before the ending %>, and one or more whitespace characters can be after the directive name and between attributes/value pairs. The only restriction is that the opening <%@ tag must be in the same physical file as the ending %> tag.

There are three standard directives available in all compliant JSP environments:
1. page Directive
1. include Directive
1. taglib Directive

In this article, we will walk through the overview of each of these directives. In the next articles, we will discuss in-depth of each directive.

## 1. The page Directive
The page directive is used to specify attributes for the JSP page as a whole.

### The Syntex of page Directive
```java
<%@ page [attribute="value" attribute="value" ...] %>
```
There are several attributes, which are used along with Page Directives and these are –

* import
* contentType
* extends
* info
* buffer
* language
* isELIgnored
* isThreadSafe
* autoFlush
* session
* pageEncoding
* errorPage
* isErrorPage

Read each attribute with examples at JSP page Directive article.

## 2. The include Directive
The JSP include directive is used to include the contents of any resource it may be JSP file, HTML file or text file. The include directive includes the original content of the included resource at page translation time (the JSP page is translated only once so it will be better to include static resource).

The include directive merges the contents of another file at translation time into the .jsp file.

### Syntax of include Directive
```
<%@ include file="filename" %>
```
where filename is an absolute or relative pathname interpreted according to the current servlet context.

Example:
```jsp
<%@ include file="/header.html" %>
<%@ include file="/doc/legal/disclaimer.html" %>
<%@ include file="sortmethod" %>
```
Read more about include directive with a complete example at JSP include Directive.

## 3. The taglib Directive
The taglib directive makes custom actions available in the current page through the use of a tag library. 

### The Syntax of the Directive
```jsp
<%@ taglib uri="tagLibraryURI" prefix="tagPrefix" %>
```
where the attributes are those listed here:

* tagLibraryURI - The URL of a Tag Library Descriptor.
* tagPrefix - A unique prefix used to identify custom tags used later in the page.

For example, if the following directive is used,
```jsp
<%@ taglib uri="/tlds/FancyTableGenerator.tld" prefix="ft" %>
```
and if FancyTableGenerator.tld defines a tag named table, then the page can contain tags of the following type
```jsp
<ft:table>
...
</ft:table>
```