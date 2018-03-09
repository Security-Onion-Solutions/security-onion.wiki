In the new Elastic Stack integration, you can choose to extend your master server storage using separate storage nodes.  When you choose this option, Logstash on the master server outputs to redis.  Storage nodes then consume from redis.

### Queue
To see how many logs are in the redis queue:
```
redis-cli LLEN logstash:redis
```

If the queue is backed up and doesn't seem to be draining, try stopping Logstash on the master server, and see if it drains.
`sudo docker stop so-logstash && watch 'redis-cli llen logstash-redis'`

If the Redis queue looks okay, but you are still having issues with logs getting indexed into Elasticsearch, you will want to check the Logstash statistics on the storage node(s).