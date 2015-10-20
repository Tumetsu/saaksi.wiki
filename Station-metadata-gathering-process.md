# Station metadata gathering process
To be able to support a proper ui and easier development process I decided to retrieve the necessary metadata of each station from CWS with Python and then compose a datastructure with detailed metadata of each station which are used when doing requests to FMI WFS. 

## Why?
At this point of development I figured out that CWS was painful for requests I'd like to make and each request would require extensive xml-parsing. Therefore for now I considered it easier to just retrieve and create metadata tables with Python. Later on it might be nice to do the metadata queries on fly with JS.

## What metadata?
Mostly I wanted to have beginning time of each weather station to get exact lower time boundary for data requests to WFS. FMI has publicly released only starting year of station which is not accurate enough. WCS had the beginning date for each station.

Python script in devutils folder does queries to CWS by using fmisid and augments the stations table with retrieved data. This is not optimal way to do the query but with available documentation I couldn't figure out how to get the data of all Finnish stations in any more sensible way.