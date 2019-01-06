## What is a container?
Servlets don't have main() method right. They are under the control of another Java application called a container.

Tomcat is an example of a Container. When your web server application (like apache ) gets a request for a servlet, the server hands a request not to the servlet itself, but to the Container in which the servlet is deployed.

It's the Container that gives the servlet HTTP request and response and it's Container that calls the servlet methods like doPost() and doGet().

## What does the Container give you?
We know that it's Container that manages and runs the servlet. The Container performs many other operations:
1. Communications Support

The Container provides an easy way for your servlets to talk to your web server.