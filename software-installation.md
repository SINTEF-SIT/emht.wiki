The EMHT prototype has been built using the Play Framework (version 2.2.2) following the model-view-controller (MVC) architectural pattern. Play was used in order to allow fast prototyping by offering support for  "convention over configuration", a Scala  template engine, a built-in JBoss Netty web-server , hot reloading, sbt (simple build tool) for dependency management and several java libraries such as Ebean , Jackson , etc.

Towards the client side, Bootstrap  HTML/CSS templates and its Javascript libraries have been used in order to produce flexible and elegant HTML components. We have also used other javascript libraries such as jquery  and flot  for respectively flexible HTML DOM manipulation and drawing attractive graphs.

At last, WebSockets have been used in order to increase the look and feel of a SPA. It has been critical in order to allow the new alarms to be presented in the GUI without the need of browser to be constantly polling the web server. However, this adds the constraint in which the browser being used for accessing the EMHT must support WebSockets. That should not be a problem as the latest versions of the most popular browsers (Internet Explores, Chrome, Opera, Firefox and Safari) support it.

The current prototype is using an H2  memory database for facilitating the prototyping phase. 

A docker file was created for deployment of the EMHT on a docker container. The file can be found on the repository: https://github.com/SINTEF-SIT/docker-emht
