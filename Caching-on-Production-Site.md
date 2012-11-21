## Redis
Redis is being used as the caching daemon for the production drupal site using the "predis" client stored is sites/all/libraries/predis https://github.com/nrk/predis. Redis runs on port 6379. That is the default port for redis.

To check the current status of the redis cache try:

```
redis-cli INFO | grep keyspace_
```

You should see a lot more hits than misses

```
[PRINCETON\kr2@Library-Prod library]$ redis-cli INFO | grep keyspace_
keyspace_hits:126106
keyspace_misses:36365
```

## Varnish

