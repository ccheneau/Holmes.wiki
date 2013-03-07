Holmes
============================

Holmes stands for Home Light Media Server.

A Java application that implements DLNA/UPnP protocol for playing videos, music, pictures and podcasts (RSS) to compatible devices.

This application runs on Windows 7 and Linux.

Holmes has been tested with following media renderers:
* [VLC](http://www.videolan.org/vlc/) 2.x
* Freebox V6 (a french set top box) 
* LG SmartTV

## History

Current version is 0.3.2. See [Change log](wiki/ChangeLog)

## Install

Download the installer or archive or compile sources using Maven (the archive is generated in holmes-package/target directory).
* [Holmes 0.3.2 tar.gz](https://dl.dropbox.com/u/45251579/Holmes/holmes-0.3.2.tar.gz)
* [Holmes 0.3.2 Windows installer](https://dl.dropbox.com/u/45251579/Holmes/holmes-0.3.2-setup.exe)

Run the startup script in bin directory.

## Usage

After starting the application, use a web browser to access the user interface at http://ip_of_your_server:8085/ or the system tray icon

## Requirements

This application requires java 6 or later.

[Apache Maven](http://maven.apache.org/) is required to build Holmes.

## Podcast

IPod compatible podcast should be available on Holmes. 

Here is a list of tested Podcasts: [Podcast list](wiki/PocastList)

Feel free to complete this list.

## Dependencies

Holmes uses the following frameworks:

* [Cling](http://teleal.org/projects/cling/) as UPnP server
* [Netty](http://netty.io/) as HTTP server (streaming, HTML pages and REST api hosting)
* [Guice](http://code.google.com/p/google-guice/) for dependency injection
* [Jersey](http://jersey.java.net/) and [Jackson](http://jackson.codehaus.org/) for back-end REST api
* [Rome](http://java.net/projects/rome/) for RSS parsing
* [Guava](http://code.google.com/p/guava-libraries/) for caching, event bus and coding facilities
* [JQueryUI](http://jqueryui.com/), [JqGrid](http://www.trirand.com/blog/) and [JsTree](http://www.jstree.com/) for user interface
* [Twitter Bootstrap](http://twitter.github.com/bootstrap/), [Backbone.js](http://backbonejs.org/), [JQueryUI](http://jqueryui.com/) and [JsTree](http://www.jstree.com/) for user interface (in next Holmes release)

## License

Copyright (c) 2012-2013 Cedric Cheneau

This program is free software: you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program.  If not, see <http://www.gnu.org/licenses/>.
