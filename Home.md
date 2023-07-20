# farecito 🚌
farecito (*/faɾeˈθito/*) helps travelers to find cheap [FlixBus](https://www.flixbus.com/) trips.
> The project name is a combination of the English word "fare" and the Spanish diminutive "cito."

It is built with free software and open source technologies 🧡.

## Introduction
Farecito is a project that allows users to find cheap [FlixBus](https://www.flixbus.com/) trips between popular cities.
It gets all cities and connections from [flixbus.com](https://www.flixbus.com/bus-routes),
including **USA**, **Brasil** and **Europe**.

![](https://i.ytimg.com/vi/fpGQoFZLb-4/maxresdefault.jpg)
*["Mochilero" reference]((https://www.youtube.com/watch?v=qYc8D0fVveM))*

## Features
- It scraps data from [flixbus.com](https://www.flixbus.com/bus-routes),
> a source designed for human consumption.
- build the corresponding graph in a [neo4j](https://neo4j.com/) database instance,  with all bus routes available,
- gets daily *(or any other period of time)* snapshots of the prices with high discounts state,
  - of popular cities
  - *(TODO)* on-demand criteria
- *(TODO)* and put the ticket offers into an alert API,
- *(TODO)* and a graph one,
- *(TODO)* for serving the data through a twitter bot,
- and a telegram channel.

## General structure

![](https://i.imgur.com/LkORYOt.png)  

This project comprises three distinct and well-differentiated modules, each serving a specific purpose.
- The first module is the **Scrapers** which are responsible for _obtaining data through HTTP requests and parsing them_. 
    - Currently, the scrapers focus on fetching data related to affordable FlixBus tickets in Europe. However, _the system is designed to accommodate additional scrapers for land trips in the future._

The **Pipelines** serve as intermediaries between the scrapers and the data storage system. These pipelines gather data from the scrapers, _process and cleanse the information, and subsequently store it for future use._

A **Neo4j graph instance** to store the collected route data. Separate graphs are dedicated to different geographical regions such as _Europe, the USA, and Brazil_. This approach ensures efficient organization and retrieval of routes specific to each location.

By dividing the project into these three well-defined modules - scrapers, pipelines, and Neo4j graph instance - the system operates with simplicity and clarity, enabling seamless expansion and maintenance in the future.





