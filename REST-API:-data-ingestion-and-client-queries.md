###To ingest data via REST Json

Start Cassandra and run the cql set up scripts

Start the weatherservice-ingest-backend

Start the weatherservice-ingest-api

Start the weatherservice-ingest-client

The weatherservice-ingest-client will automatically load all data files located in data/load directory and send each data record as an individual Json REST request.

###Example client REST Json client queries

