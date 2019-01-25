### Paso 1:

Lo primero es instalar Heroku CLI (Command Line Interface), el cual nos permitirá administrar nuestra app desde un terminal. Para ello, abrimos un terminal y ejecutamos los siguientes comandos:

   1. `sudo snap install --classic heroku`

   2. `heroku --version`

   3. `heroku login`

### Paso 2:

Ahora vamos a desplegar una BD Postgres en Heroku. Para ello, primero iniciamos sesión en Heroku y vamos a la pestaña **Resources** -> **Addons** -> Buscamos por _Heroku Postgres_ y pulsamos en **Provision**. Esto nos creará una BD Postgres (vacía) para usar en nuestra app.

Si ahora pinchamos en el addon de _Heroku Postgres_, este nos lleva a la página de control/administración de
nuestra BD. Podemos ver que ya está creada y, lógicamente, vacía. También podemos comprobarlo desde el terminal con `heroku addons` que el addon se añadió correctamente.