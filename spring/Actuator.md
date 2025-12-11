# Actuator

https://docs.spring.io/spring-boot/reference/actuator/enabling.html

## Activate

```yaml
dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-actuator'
}
```

## Configure

Choose :
- port (here `8090`)
- URL : will replace server base-path (here `/monitoring`)


```yaml
management:
  server:
    port: 8090
  endpoints:
    web:
      base-path: /monitoring
      exposure:
        include: health
  endpoint:
    health:
      enabled: true
      show-details: always
      sensitive: false
```

## Test

Start application

```shell
curl --silent http://localhost:8090/monitoring/health | jq .
```

## Hello, world

[Application](https://github.com/GradedJestRisk/java-training/tree/master/spring/monitoring)    