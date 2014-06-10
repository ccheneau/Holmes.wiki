Holmes
============================

Holmes stands for Home Light Media Server.

A Java application that implements DLNA/UPnP protocol for playing videos, music, pictures, podcasts (RSS) and [Icecast](http://www.icecast.org/) web radio to compatible devices.

This application runs on Windows 7 and Linux.

Holmes has been tested with devices:
* [VLC](http://www.videolan.org/vlc/) 2.x
* PlayStation 3
* Freebox V6 (a french set top box) 
* LG SmartTV

## History

Current version is 0.6.4 See [Releases](https://github.com/ccheneau/Holmes/releases)

## Install

Download latest [Release](https://github.com/ccheneau/Holmes/releases) or compile sources using Maven (the archive is generated in holmes-package/target directory).

Run the startup script in bin directory.

## Usage

After starting the application, use a web browser to access the user interface at http://ip_of_your_server:8085/ or the system tray icon

## Requirements

This application runs on java 7 or later.

Use [Maven](http://maven.apache.org/) to build Holmes.

## Podcast

IPod compatible podcast should be available on Holmes. 

Here is a list of tested Podcasts: [Podcast list](wiki/PocastList)

Feel free to complete this list.

## Dependencies

Holmes uses following frameworks:

* [Cling](http://teleal.org/projects/cling/) as UPnP server
* [Netty](http://netty.io/) as HTTP server (streaming, HTML pages and REST api hosting)
* [Guice](http://code.google.com/p/google-guice/) for dependency injection
* [RESTEasy](http://www.jboss.org/resteasy/ ) and [Jackson](http://jackson.codehaus.org/) for back-end REST api
* [Rome](http://java.net/projects/rome/) for RSS parsing
* [Guava](http://code.google.com/p/guava-libraries/) for caching, event bus and coding facilities
* [Bootstrap](http://getbootstrap.com/), [Backbone.js](http://backbonejs.org/), [JQueryUI](http://jqueryui.com/) and [JsTree](http://www.jstree.com/) for user interface

## License

Copyright (c) 2012-2014 Cedric Cheneau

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
