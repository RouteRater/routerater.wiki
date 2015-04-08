This section describes how the application is designed. The main functional modules are:

- mapping 
- rating algorithm
- user accounts
- interacting with user / providing notifications
- data sharing
- back office

:star:_DN._will need to explain the scope of the prototype._

##Mapping

The base data used in the prototype is open data (published on [Leeds Data Mill](http://leedsdatamill.org/dataset/cycle-routes-in-leeds)) which describes cycle-routes in Leeds. By converting this data into [GeoJSON](http://en.wikipedia.org/wiki/GeoJSON) files we can use GitHub's native ability to display the maps without further work. This [blog post](http://slowe.github.io/routerater/blog/Leeds-Cycle-Routes.html) provides an overview of our approach.

:star: _DN. The techniques will be described further on the project wiki page: [Mapping](https://github.com/slowe/routerater/wiki/Mapping "Mapping")_


##Rating Algorithm

The rating algorithm aims to take data about the quality of road and cycle path infrastructure and present it in a visually clear and concise way on a map. The source data will be from existing open datasets and crowdsourced reviews of cycle-routes.

:star: _DN. The algorithm will be described further on the project wiki page: [Algorithm](https://github.com/slowe/routerater/wiki/Algorithm "Algorithm")_



