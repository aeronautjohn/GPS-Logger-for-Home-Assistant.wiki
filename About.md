### GPS Logger for Home Assistant

What began as a simple automation has morphed into something, well— this!

Ultimately, what this allows you to do is build a database of GPS points that can be very large. For example; showing the location data of a vehicle (like an RV) as it has traveled over a vast area, over many years. 

This app listens for state changes in GPS Latitude and Longitude sensors. When it detects a change, it pulls the most recent location from a MySQL database, then compares that to the new point using the [Haversine formula](https://en.wikipedia.org/wiki/Haversine_formula). This solves the problem of gobs and gobs of GPS points around a fixed area where a tracked device is otherwise stationary. By default, it will not log any point within 25 meters of a previous points; though this is configurable.

In the event that it detects and logs a new point that’s far away from the most recent point, it uses OpenStreetMaps to plot a route between the two points to ensure that all of the points in the database can be efficiently and attractively plotted on a map display. It (in theory) has robust error handling and tries really really hard to leave you with a clean, efficient, “makes sense” database of points that can be plotted on a map.