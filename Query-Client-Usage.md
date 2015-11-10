### Terminal 1 - Cassandra
```
$ export CASSANDRA_HOME=~/data/apache-cassandra-2.1.7

$ $CASSANDRA_HOME/bin/cassandra -f
```

### Terminal 2 - CQLSH
```
$ export CASSANDRA_HOME=~/data/apache-cassandra-2.1.7
$ export WEATHERSERVICE_HOME=~/data/github/scaledaction/WeatherService

$ cd $WEATHERSERVICE_HOME

$ $CASSANDRA_HOME/bin/cqlsh

cqlsh> source 'create-timeseries.cql';

cqlsh> source 'load-timeseries.cql';

cqlsh> USE isd_weather_data;

cqlsh:isd_weather_data> COPY weather_station (id, name, country_code, state_code, call_sign, lat, long, elevation) FROM 'weather_stations.csv';

cqlsh:isd_weather_data> COPY raw_weather_data (wsid, year, month, day, hour, temperature, dewpoint, pressure, wind_direction, wind_speed, sky_condition, one_hour_precip, six_hour_precip)
FROM 'load/ny-2008.csv';

cqlsh:isd_weather_data> COPY raw_weather_data (wsid, year, month, day, hour, temperature, dewpoint, pressure, wind_direction, wind_speed, sky_condition, one_hour_precip, six_hour_precip)
FROM 'load/sf-2008.csv';
```

### Terminal 3 - ClientServiceApp
```
execute github/scaledaction/WeatherService/client-service/src/main/scala/com/scaledaction/weatherservice/client/service/ClientServiceApp.scala
```

### Terminal 4 - HTTP
```
$ http GET http://127.0.0.1:8080/weather/dailytemperature wsid="724940:23234" year:=2008 month:=10 day:=1
```
