# Entrega 1 -- Arquitectura de Software


## Descripción del proyecto

CABA Pro es una plataforma web integral diseñada para ser el sistema nervioso central de la asociación. Nuestra solución propone la posibilidad de que un administrador sea capaz de crear y manejar partidos junto a cuentas de árbitros a los cuales se les asignaran sus respectivos partidos para arbitrar.

En nuestra solución se manejan dos tipos de cuentas, las cuales son:

* Usuarios: El tipo de cuentas con las que los árbitros podrán ingresar a nuestra aplicación, tienen acceso a ver sus datos personales junto a los partidos a los cuales fueron asignados.

* Administradores: Cuenta del administrador de la aplicación, diseñada para realizar las operaciones CRUD de cada una de las entidades (Arbitro, Torneo, Juego, Liquidación, Calendario)

Para esta aplicación hemos diseñado un sistema con 5 entidades referee, games, refereeRequest, tournament, User y liquidation. Cada una cumple con diferentes funciones, tales como:

* Referee: Responsable de albergar los datos y operaciones CRUD de las cuentas de árbitro, por medio de esta entidad es con que se hacen las liquidaciones. Su principal objetivo es ser asignadas a juegos y torneos.

* User: Encargado de realizar las operaciones de registro y login de la aplicación, se divide en dos tipos, Administrador en la cual tiene los permisos para realizar las operaciones CRUD, y User la cual son las cuentas de los referees.

* Games: Responsable de albergar los datos y operaciones CRUD de los partidos, estos pueden ser asignados a torneos.

* Tournamente: Simula el comportamiento de un torneo de basquetbol, en el cual se almacenan varios partidos, a su vez esta entidad realizas sus respectivas operaciones CRUD.

* Liquidation: Realiza las operaciones de generación de pagos para los árbitros.

* RefereeRequest: Encargada de guardar las asignaciones de cada uno de los referees con sus partidos a arbitrar para de esta manera poder ser mostrados dentro de las vistas

Nuestro sistema está diseñado para cumplir un total de 8 funciones, cuatro requeridas por el cliente y otras cuatro adicionales, las funciones son:

* Gestión de personal
* Programación de partidos
* Ciclo de vida del agendamiento
* Gestión Financiera Simplificada
* Generación de PDF para Liquidación
* Dashboard del Administrador
* Filtro Avanzado de Programación
* Sistema de Notificaciones por Email



## Diagramas C4

### Diagrama de contexto
<img width="990" height="695" alt="image" src="https://github.com/user-attachments/assets/d69a31f3-edcb-41ee-b786-040b97b6340f" />

### Diagrama de contenedores
<img width="1148" height="810" alt="image" src="https://github.com/user-attachments/assets/e9fbcfac-79a4-4586-a2d5-87626a7a18b0" />

### Diagrama de componentes
<img width="894" height="792" alt="image" src="https://github.com/user-attachments/assets/5bb583f8-9a03-4b06-99db-9e1f970c7286" />

## Diagrama de clases
<img width="1152" height="776" alt="image" src="https://github.com/user-attachments/assets/959c0526-bd0f-432c-9a14-30efc6dd3e4f" />

Para poder visualizar mejor cada diagrama recomendamos verlos desde el este link
https://drive.google.com/file/d/1GM7cm5pbexVQ2s05m3Y79GTOGZ3QOeqa/view?usp=sharing




