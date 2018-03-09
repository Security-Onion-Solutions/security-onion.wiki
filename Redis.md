In the new Elastic Stack integration, you can choose to extend your master server storage using separate storage nodes.  When you choose this option, Logstash on the master server outputs to redis.  Storage nodes then consume from redis.

### Queue
To see how many logs are in the redis queue:
```
redis-cli LLEN logstash:redis
```