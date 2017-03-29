# Browser Integration to Swing Application

## Some results from test web sites

https://github.com/keiono/java-browser-tests/issues/1


## JavaFX WebView

* [JavaFX: Adding HTML Content to JavaFX Applications](http://docs.oracle.com/javase/8/javafx/embedded-browser-tutorial/overview.htm#JFXWV135)

### Pros
* Standard feature for Java 8+

### Cons
* Limited support for the latest web technologies
  * 
* Swing Integration
  * Once CytoPanel is undocked, it always display empty page

## JXBrowser

* [Official web site](https://www.teamdev.com/jxbrowser)

### Pros
* Complete Chromium port to Swing AND JavaFX
* Almost same as Chrome, which is the most widely used web browser today
* 

### Cons
* Commercial software, not open source
* Initialization takes 10~15 seconds
    * But can be initialized in background thread

## Electron

### Pros
* Real Chromium browser
* Maintained by large community
* 

### Cons
* Essentially, this approach is running two separate applications
* Needs custom window manager and communication channel
* Deployment - Needs platform-dependent binaries (~50M per platform)  
