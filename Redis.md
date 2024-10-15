# Redis

## Integrate with Spring

To use redis to store SpringWeb's sessions, use annotation
```java
@Configuration
@EnableRedisHttpSession
```

## Automated tests
Test:
- use actual redis instance
- use [testcontainers](https://github.com/redis-developer/testcontainers-redis)
- use a [mock](https://github.com/fppt/jedis-mock/blob/master/README.md#why-if-we-have-testcontainers)