### Now What!?

All this app will accomplish for you is a database full of everywhere you or your device have been. I built this to log everywhere my RV goes. Maybe you’ll track a device, a pet, or a car! 

The best way I know to visualize this is using `Grafana’. Here’s the method I used.

## Grafana instructions.

1. Install the Grafana Add-On in Home Assistant

2. Create a new dashboard, then create a new visualization using `geomap`

3. Configure `geomap`. I recommend using “OpenStreetMap” as the base layer and `Route(Beta)` as the first layer.

4. Select your database, then add your data query:

```
SELECT 
    timestamp,
    latitude,
    longitude
FROM 
    gps_data
ORDER BY 
    timestamp ASC; 
```

