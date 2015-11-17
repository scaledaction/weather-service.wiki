### Kafka (IN PROGRESS, NOT CURRENTLY WORKING)
```
# Start Kafka
docker run -p 2181:2181 -p 9092:9092 --env ADVERTISED_HOST=`docker-machine ip \`docker-machine active\`` --env ADVERTISED_PORT=9092 spotify/kafka

# In another terminal, display container ID, connect to container and create topic
docker ps
docker exec -i -t <container-id> bash
$KAFKA_HOME/bin/kafka-topics.sh --create --topic killrweather.raw --zookeeper localhost:2181 --partition 1 --replication-factor 1
exit
```

### Cassandra (IN PROGRESS, NOT CURRENTLY WORKING)
```
//TODO - Determine proper docker command incantation
```

### Reference

[Kafka in Docker](https://github.com/spotify/docker-kafka)

[Cassandra in Docker](https://github.com/spotify/docker-cassandra)
