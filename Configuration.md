### Reference

[Akka Docs - Configuration](http://doc.akka.io/docs/akka/2.4.0/general/configuration.html)

[typesafehub/config](https://github.com/typesafehub/config)

[Using Typesafe’s Config for Application Configuration](http://blog.michaelhamrah.com/2014/02/leveraging-typesafes-config-library-across-environments/)


### Example Application

App extends HasXConfig -> HasXConfig -> environment variable from Marathon json file 

if not found then:  -> reference.conf

if not found then -> hardcoded in HasXConfig.scala


For example:  weatherservice-client-service -> ClientServiceApp -> e.g. CassandraConfig -> 


DataIngestBackendApp -> 

```
object DataIngestBackendApp extends HasCassandraConfig {
 val cassandraConfig = getCassandraConfig

 val keyspace = cassandraConfig.keyspace


—-

(CassandraConfig.scala)

class CassandraConfig(
  val seednodes: String,
  val keyspace: String)


trait HasCassandraConfig extends HasAppConfig {

  def getCassandraConfig: CassandraConfig = getCassandraConfig(rootConfig.getConfig("cassandra"))


  private def getCassandraConfig(cassandra: Config): CassandraConfig = {


//  Marathon (envVarName, conf file (com.typesafe.config), default
    val seednodes = getRequiredValue("CASSANDRA_SEED_NODES", (cassandra, "seednodes"), localAddress)
    val keyspace = getRequiredValue("CASSANDRA_KEYSPACE", (cassandra, "keyspace"), "isd_weather_data")
    new CassandraConfig(seednodes, keyspace, cassandra)
  }


//From the Marathon file in Weather Service - WeatherService/marathon/client-service.json
//  "id": "client-service",
//  "env":{
//    "CASSANDRA_SEED_NODES":"cassandra-dcos-node.cassandra.dcos.mesos"
//    "CASSANDRA_KEYSPACE":"isd_weather_data"
//  }
  
//From the typesafe config file - WeatherService/client-service/src/main/resources/reference.conf
//cassandra {
//  seednodes = 
//  keyspace = 
//}
```