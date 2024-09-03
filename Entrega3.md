## Modelo de datos de contenido
![modeloDatosContenido](https://drive.google.com/uc?id=1tHA2_YJv0mEX_cS3_5yPhiL4AEWDnvEo)
### Modelos:
Usuarios:
* id_postgreSQL -- PK
* username
* password
* email
* nombre
* apellido
* admin

Prediccion:
* id_postgreSQL -- PK 
* partido -- FK
* usuario -- FK
* prediccion_local
* prediccion_visitante

Partido:
* id_postgreSQL -- PK
* equipo_local -- FK
* equipo_visitante -- FK
* fecha
* goles_local
* goles_visitante
* fecha_liga

Equipo:
* id_postgreSQL -- PK
* nombre
* escudo 

## Diagrama de flujo de estados de los partidos
![diagramaFlujoEstadoPartido](https://drive.google.com/uc?id=1r-V5w8Lsb6ZVJM8U44Kd5PbQilIuP1Fb)


Lista de estados:
* Programado
* Por comenzar -- Estado para referenciar el fin de las predicciones dentro de la web.
* En proceso
* Finalizado
* Suspendido
* Cancelado