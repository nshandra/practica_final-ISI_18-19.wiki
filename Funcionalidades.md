# Funcionalidades

En esta pagina se proponen las funcionalidades a implementar.

##### NOTA:
Para evitar caer en la "trampa" de pensar como usuarios finales creo que es buena idea plantear que estamos implementando una API.

Así las funcionalidades propuestas no quedarían limitadas por interfaces web u otros elementos que quedan fuera del foco de la practica.

***
### Alquiler de DVDs
Como entrada de la consulta se suministra el nombre de una película y como respuesta se obtiene si esta disponible o no.

Adicionalmente, se puede proporcionar el precio de alquiler, o cuando va a estar disponible en caso de que ya haya sido alquilada.

IN: [str pelicula] | OUT: [bool disponible, double precio, str fechaDisponible]
---|---
***
### Filtrado de Películas
Posibilidad de filtrar por actores, generos, directores, puntuación...etc.
***
### Puntuaciones
Añadir sistema de puntuación, críticas o comentarios.
***
### Recomendaciones

Grupo: Jaime, Nazar y Alberto

Necesitariamos establecer algún tipo de usuarios, para que podamos mostrar películas similares a las que este usuario haya puntuado bien, mismo género o mismos actores. Podemos mostrar películas mejor valoradas si no es un usuario identificado.

Tablas necesarias:

TABLA: Clients | CAMPOS: clientID

TABLA: Parameters | CAMPOS: paramID, clientID, parametros...

TABLA: Titles | CAMPOS: titleID, Title, Year....

***
### Adición de péliculas
Posibilidad de añadir nuevas películas por parte de los usuarios con un pequeño formulario, título, actores, género...etc
***
### Distancia entre actores
Usar algoritmo ya dado para mostrar distancia entre actores, quizás a la hora de las recomendaciones, o simplemente como funcionalidad curiosa para los usuarios.

***
Requisitos de DB:
* Es necesario integrar la base de datos de películas con la de dvdrental.
* Tablas necesarias: film, inventory, rental.
* Generar Tabla Id_pelicula Puntuacion Id_User
* Tabla Id_User Nombre
* Algoritmo de filtrado y recomendaciones
***