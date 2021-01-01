**Descripción del proyecto**

-----

<div style="text-align: justify">

Una Empresa necesita una aplicación móvil para administrar la cartelera de los cines que pertenezcan a su grupo. El fin de la aplicación es que el usuario pueda consultar la cartelera del cine al que desee asistir seleccionado las diferentes sucursales disponibles, así como los horarios disponibles de las películas, podrá consultar los asientos disponibles en la sala, podrá ver los próximos estrenos. Así mismo podrá hacer la compra de los boletos para la función ala que desee asistir. 
En la aplicación el usuario podrá buscar la película que desee, y cada película contará con una calificación por parte de los usuarios que será en una escala del 0 al 5. El administrador podrá ingresar, editar o eliminar lo que desee de la cartelera para ofrecer un mejor servicio. 
La aplicación contará con anuncios ya sean externos o de las mismas películas disponibles, para dar a conocer mejor lo ofrecido. 




**Captura de requerimientos funcionales**

-----

1.-El sistema debe de registrar a los clientes y administradores de la cartelera.

2.-Un administrador  podrá registrar los cines, con la cantidad de salas y asientos por sala.

3.-El administrador debe de registrar las películas que se reproduciran en una sala de un cine.

4.-El cliente debe de ser capaz de visualizar los cines disponibles.

5.-El cliente podrá ver las películas que se reproducirán en un cine.

6.-El cliente tendrá la opción de comprar un boleto de película.

7.-El sistema debe logear a un cliente o un administrador.

8.-Los administradores una vez logeados tendrán una lista de opciones; ver todos los clientes registrados, administrar cartelera de un cine, registrar un cine.

9.-El administrador podrá buscar a los clientes por medio de un buscador que desplegará todos los clientes que coincidan con el texto escrito en el buscador

10.-El administrador podrá ver los boletos comprados en un cine



**Captura de requerimientos no funcionales**

-------

1.-El sistema debe de funcionar con una base de datos relacional.

2.-La aplicación tendrá una arquitectura cliente servidor.

3.-El lenguaje que se usará para el backend será javascript(nodejs)

4.-Para el frontend se ocupará el lenguaje de dart con flutter

5.-La base de datos será la de Oracle 11g

**Lenguajes y tecnologías**

-----

El backend para esta aplicación se hará con nodejs con el framework expressjs. Para fines de esta materia se usará la base de datos de oracle, para ello node cuenta con un módulo para poder trabajar con bases de datos oracle llamado "node-oracle", no se trabajarán con ORMs debido a que la materia exige que se ponga el sql directo al código. Las dependecias que se usarán por defecto serán: morgan, dotenv y nodemon.

Para la parte visual se usará el lenguaje dart con su framework flutter; la cual nos ofrece una forma de hacer aplicaciones móviles multiplataforma, además de que es buena para un desarrollo ágil,el tiempo de entrega del proyecto es reducido es ppor eso que se optó por usar esta tecnología para la parte visual.

También será una aplicación web que tenga la misma funcionalidad es por eso que se optó por realizar una api rest para el backend, para que así se pueda reutilizar ese código y sólo concentrarse en la parte visual del desarrollo web y móvil.

**Casos de uso**

Tareas a realizar creando su endpoint correspondiente

-------

**Caso de uso:** Cliente se registra al sistema de cartelera.

**Actor:** Cliente

**Final esperado:** El cliente queda registrado en el sistema y podrá logearse cuando quiera

**Final fallido:** El cliente ya está registrado en la base de datos

**Responsables:** @lalo1234321, @DreamVille-web

**Propósito:** Registrar a un usuario con rol de cliente en la base de datos

**Resumen:** Un usuario al ingresar a la aplicación require hacer un log in, para ello es necesario que se registre al tocar un botón de "registrarse" y lo mandará a una página diferente donde tendrá que completar un formulario, al completar el formulario éste tendrá que tocar el botón de registrar y posterior a eso se cerrará esa página para redirigirlo al log in.

-----------------

**Caso de uso:** Un usuario se logea

**Actor:** Cliente y administrador

**Final esperado:** El usuario logra acceder al sistema con su cuenta

**Final fallido:** El las credenciales no coiniciden con las registradas

**Responsables:** @lalo1234321

**Resumen:** Un usuario debe de logearse, para ello se tuvo que haber registrado y así poner las credenciales necesarias en los camppos solicitados del login, una vez que se logea un usuario entrará a una pantalla donde se mostrarán las películas 

--------

**Caso de uso:** Un administrador registra un género de película

**Actor:** Administrador

**Final esperado:** El género queda registrado exitosamente en el sistema

**Final fallido:** Al registrar el género, el payload del jsonWebToken no coincide  con la información de un administrador.

**Responsables:** @lalo1234321

**Resumen:** El administrador al ingresar a su cuenta podrá registrar los géneros que se reproducirán en el cine.

-------
**Caso de uso:** Un administrador registra un cine con sus salas y asientos 

**Actor:** Administrador

**Final esperado:** El cine queda registrado exitosamente. 

**Final fallido:** El registro no contiene los datos requeridos, el TOKEN asignado no es valido.

**Responsables:** @Dreamville-web, @lalo1234321

**Resumen:** El administrador podra registrar un nuevo cine ingresando los datos requeridos.

------

**Caso de uso:** Administrador registra una película

**Actor:** Administrador

**Final esperado:** La película queda registrada en la base de datos

**Final fallido:** Si se ingresa un género que no está registrado, y si el usuario no es administador

**Responsables:** @Dreamville-web, @lalo1234321

**Resumen:** El administrador tendrá la opción de registrar una película que podrá ser reproducida en todos los cines registrados

------

**Caso de uso:** Administrador visualiza todos los clientes o uno en específico por medio de su id

**Actor:** Administrador 

**Final esperado:** Obtiene toda la información de los clientes o de un cliente.

**Final fallido:** No se encuentra al cliente o la base de datos esta vacia 

**Responsables:** @Dreamville-web, @lalo1234321

**Resumen:** EL administrador podra consultar o buscar uno o todos los usuarios registrados en el sistema 

-------

**Caso de uso:**  Administrador visualiza las películas registradas en el sistema, o una película por nombre

**Actor:** Administrador 

**Final esperado:**  Obtiene todas las peliculas registradas en el sistema 

**Final fallido:** La base de datos no cuenta con registros en la tabla movie

**Responsables:** @Dreamville-web, @lalo1234321

**Resumen:** El administrador podra consultar las peliculas registradas, pueden ser todas o una en especifico 

------

**Caso de uso:** Administrador visualiza cine registrados con el número de salas y asientos por sala, busca un cine por su nombre y locación

**Actor:** Administrador 

**Final esperado:** Obtiene los cienes registrados en el sistema o un cine con el número de salas y asientospor sala

**Final fallido:** No se encuentra el cine o la base de datos esta vacia 

**Responsables:** @Dreamville-web, @lalo1234321

**Resumen:** El administrador podra consultar los cines registrados o un cine en particular por su nombre y locación 

------

**Caso de uso:** Administrador registrar a un película para ser reproducida en un cine y en una sala específica

**Actor:** Administrdor

**Final esperado:** El administrador registra exitosamente una película para ser reproducida en el cine especificado y en su sala correspondiente

**Final fallido:** El usuario no está registrado como administrador, la película insertada no ha sido registrado con anterioridad o la película ya ha sido regisrada en el apartado de reproducción.

**Responsables:** @Dreamville-web, @lalo1234321

**Resumen:** Un administrador tendrá que especificar el cine, la sala, hora para que una película sea reproducida

-------

**Caso de uso:** Cualquier usuario puede ver las películas que se reproducirán en un cine en un día específico

**Actor:** Cliente  y administrador  

**Final esperado:** EL cliente o el administrador logran visualizar las películas que se reproducirán en un cine y en un día específico

**Final fallido:** No se proporciona el token

**Responsables:** @Dreamville-web, @lalo1234321

**Resumen:** Cualquier usuario debe de ser capaz de visualizar todas las películas que se reproducirán en un cine en un día específico

---------

**Caso de uso:** Un cliente compra un ticket para la función de una película en un cine, en una sala, en un asiento y en una película específica.

**Actor:**  cliente

**Final esperado:** El cliente logra comprar un ticket para la función a la que asistirá 

**Final fallido:** El asiento de la película que quiere comprar ya ha sido comprado, no se proporciona un token válido.

**Responsables:** @Dreamville-web, @lalo1234321

**Resumen:**  El cliente  debe de logearse y elegir un cine con su día para poder elegir una función, al elegir la función tendrá que elegir el asiento y así podrá comprar el boleto.

-------------


**Caso de uso:** Un administrador podrá ver todos los tickets  que se han comprado para un cine

**Actor:**  Administrador

**Final esperado:** El administrador logra ver todos los tickets que se han comprado en un cine

**Final fallido:**  El usuario no es administrador

**Responsables:** @Dreamville-web, @lalo1234321

**Resumen:**  EL administrador necesita logearse y acceder al apartado para visualizar todos los tickets vendidos en un cine

--------------

**Caso de uso:** 

**Actor:**  

**Final esperado:** 

**Final fallido:** 

**Responsables:** @Dreamville-web, @lalo1234321

**Resumen:** 

------------------

**Caso de uso:** 

**Actor:**  

**Final esperado:** 

**Final fallido:** 

**Responsables:** @Dreamville-web, @lalo1234321

**Resumen:** 

-------------------
**Caso de uso:** 

**Actor:**  

**Final esperado:** 

**Final fallido:** 

**Responsables:** @Dreamville-web, @lalo1234321

**Resumen:** 


**Diagrama er**

![Proyecto Cine - Diagrama ER](https://user-images.githubusercontent.com/64877172/100386466-0a350900-2feb-11eb-9857-e1149255faa5.png)

------


**Diccionario de datos**

