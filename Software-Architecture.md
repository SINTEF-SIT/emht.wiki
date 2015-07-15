# Architecture

![Architecture Overview](https://raw.githubusercontent.com/SINTEF-SIT/emht/master/wiki_resources/architecture.png)

# Dependencies

#### Back end

- Java >= 7
- Play framework
- javaJdbc (SBT package)
- EBean (SBT package)
- cache (SBT package)

#### Front end

- webjars-play (SBT package)
- flot (webjar)
- jqgrid (webjar)
- jquery-ui 1.10.14-1 (webjar)
- jQuery-Timepicker-Addon (webjar)
- bootstrap 3.2.0 (webjar)
- Google Maps JS API v3 (dynamically loaded from CDN)
- Google Charts JS API v3 (dynamically loaded from CDN)


## Main application features and flow

The application itself is run as a Play Framework MVC application. For a detailed explanation of the workings of a Play Framework Application, see [Play Framework Docs](https://www.playframework.com/documentation/2.3.x/Home).