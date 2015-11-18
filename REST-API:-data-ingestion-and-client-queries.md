###To ingest data via REST Json
1. Start Cassandra (shell) 
1. Start cqlsh (shell) and run set-up scripts
1. Start weatherservice-core EmbeddedKafkaApp
1. Start the weatherservice-ingest-backend DataIngestBackendApp
1. Start the weatherservice-ingest-api DataIngestApiApp
1. Start the weatherservice-ingest-client DataIngestClientApp

The weatherservice-ingest-client will automatically load all data files located in data/load directory and send each data record as an individual Json REST request.

###To run example client REST Json client queries 

Start weatherservice-client-service ClientServiceApp

Using httpie (shell)

Total cummulative precipitation for year

    http GET http://127.0.0.1:8080/weather/precipitation wsid="724940:23234" year:=2008

Top K precipition for year

    http GET http://127.0.0.1:8080/weather/precipitation wsid="724940:23234" year:=2008 k:=10

Temperature stats for day

    http GET http://127.0.0.1:8080/weather/temperature wsid="724940:23234" year:=2008 month:=10 day:=11

Temperature high and low for month

    http GET http://127.0.0.1:8080/weather/temperature wsid="724940:23234" year:=2008 month:=11

Get weather station info

    http GET http://127.0.0.1:8080/weather/station wsid="724940:23234"

Get current weather conditions

    http GET http://127.0.0.1:8080/weather/current wsid="724940:23234"