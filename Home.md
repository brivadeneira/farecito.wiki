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

## General structure

<iframe frameborder="0" style="width:100%;height:466px;" src="https://viewer.diagrams.net/?tags=%7B%7D&highlight=0000ff&edit=_blank&layers=1&nav=1&title=farecito.drawio#Uhttps%3A%2F%2Fdrive.google.com%2Fuc%3Fid%3D1mpCtIS0_v_2Rhj1JRIeWUvrsCU9J8h38%26export%3Ddownload"></iframe>

## Features
- It scraps data from [flixbus.com](https://www.flixbus.com/bus-routes),
> a source designed for human consumption.
- build the corresponding graph in a [neo4j](https://neo4j.com/) database instance,  with all bus routes available,
- gets daily *(or any other period of time)* snapshots of the prices with high discounts state,
  - of popular cities
  - *(TODO)* on demand criteria
- and put the tickets offers into an alert API,
- *(TODO)* and a graph one,
- for serving the data thorough a twitter bot,
- and (TODO) a telegram one.




