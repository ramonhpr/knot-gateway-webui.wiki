# Welcome to the knot-webui wiki!

This wiki will guide you, developer, in how the webui is structured.

## Source Tree Structure
Understanding the knot-webui source tree can be helpful in locating the code associated with a particular knot-webui feature.

The knot-webui source tree provides the following top-level directories, each of which may have one or more additional levels of subdirectories.
***

`app`

It's the backend. On this files you will find abstractions to cloud, fog and devices routes that the gateway can use.

* `routes`
> Here stay all the backend routes. The files on here will say which request each route can execute. The routes uses the module *celebrate* to validate if the requests are in the acceptable pattern for that route.

* `schemas`
> Here stay all the schemas used by *celebrate* to validate routes.

* `controllers`
> Here stay the controllers for each routes. The controllers may have one or more services that abstract 

* `services`
> Each service are responsible to communicate with another process that is running in production environment.

* `models`
> Each model are responsible to use the implementations of CRUD.

`public`

It's the frontend. On this folder you will find implementations in bootstrap and Angular.js

`config`

Configuration files to be used in development environment or in production environment (on gateway). 

`docker`

Image implementation to enable development implementation that doesn't require hardware.