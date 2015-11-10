### Terminal 1 - Cassandra
```
export CASSANDRA_HOME=<path/to>/apache-cassandra-{version}

$CASSANDRA_HOME/bin/cassandra -f
```

### Terminal 2 - CQLSH
```
export CASSANDRA_HOME=./apache-cassandra-{version}
export WEATHERSERVICE_HOME=<path/to>/WeatherService

cd $WEATHERSERVICE_HOME/data

$CASSANDRA_HOME/bin/cqlsh

cqlsh> source 'cql_scripts/create-timeseries.cql';

cqlsh> source 'cql_scripts/load-timeseries.cql';

cqlsh> USE isd_weather_data;

cqlsh:isd_weather_data> COPY weather_station (id, name, country_code, state_code, call_sign, lat, long, elevation) FROM 'weather_stations.csv';

cqlsh:isd_weather_data> COPY raw_weather_data (wsid, year, month, day, hour, temperature, dewpoint, pressure, wind_direction, wind_speed, sky_condition, one_hour_precip, six_hour_precip)
FROM 'ny-2008.csv';

cqlsh:isd_weather_data> COPY raw_weather_data (wsid, year, month, day, hour, temperature, dewpoint, pressure, wind_direction, wind_speed, sky_condition, one_hour_precip, six_hour_precip)
FROM 'sf-2008.csv';
```

### Execute ClientServiceApp either in IDE or from shell.
```
<path/to>/WeatherService/client-service/src/main/scala/com/scaledaction/weatherservice/client/service/ClientServiceApp.scala
```

### Terminal 4 - HTTP
```
http GET http://127.0.0.1:8080/weather/dailytemperature wsid="724940:23234" year:=2008 month:=10 day:=1
```
