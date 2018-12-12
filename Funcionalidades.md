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

Requisitos de DB:
* Es necesario integrar la base de datos de películas con la de dvdrental.
* Tablas necesarias: film, inventory, rental.
***