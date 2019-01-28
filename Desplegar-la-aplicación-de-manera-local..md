### Paso 1: Añadir `JDBC_DATABASE_URL` a eclipse

* Menú Run -> Run configurations...
* Seleccionar main en la barra lateral.
* Pestaña Environment.
* New: Name: JDBC_DATABASE_URL Value: extraer el valor desde los logs de la app o ejecutando `heroku run echo \$JDBC_DATABASE_URL --app pfinalisi` en el terminal.

### Paso 2:
* Inicia Main en eclipse.
* Abre en el navegador la url `http://localhost:4707/`