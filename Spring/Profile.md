# Profile

https://www.baeldung.com/spring-profiles

Works only with YAML configuration file
Convert [here](https://www.baeldung.com/spring-boot-convert-application-properties-to-application-yml)

## Install spring-devtools

```text
	developmentOnly('org.springframework.boot:spring-boot-devtools')
```

https://docs.spring.io/spring-boot/reference/using/devtools.html

## Set behaviour

Create `application-local.yml`

Edit its content
```yaml
spring:
   devtools:
      restart:
        enabled: true
```

## Activate profile

Using env var
```text
export spring_profiles_active=local
```