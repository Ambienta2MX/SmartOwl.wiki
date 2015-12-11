Para ejecutar la aplicación se debe crear el archivo de configuración YAML en **$HOME/.ambienta2mx/**, ejemplo:
/Users/egjimenezg/.ambienta2mx/application-DEVELOPMENT.yml

## Estructura del archivo application-DEVELOPMENT.yml

```yaml
modules:
  path:
    fastEagle: http://moduleUrl
    hardAnt: http://moduleUrl

sources:
  forecast:
    url: http://forecast.io
    token: theCurrentToken

  airPollution:
    url: http://sg1.aqicn.org/aqicn/cache/webwgt
```

---
Una vez creado el archivo ejecutar el comando

```
gradle bootRun -Dspring.config.location=$HOME/.ambienta2mx/application-DEVELOPMENT.yml
```