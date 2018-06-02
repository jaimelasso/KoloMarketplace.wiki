### Lenguaje de programación
* Java

### Entorno de Desarrollo
* Netbeans 

### Repositorio

Es un espacio donde podemos alojar nuestra aplicación e ir guardando nuestros avances, esta herramienta nos permite trabajar en equipo al mismo tiempo, tener la facilidad de ir guardando nuestro proyecto por versiones, esto nos ayuda a corregir, implementar y visualizar todo el proceso de desarrollo de manera muy eficiente y rápida.

Repositorio utilizado GITHUB
Url: https://github.com/jaimelasso/KoloMarketplace.git

### Patrón Arquitectónico MVC Modelo Vista Controlador.

En el modelo se utilizó el framework de java JPA para el manejo de datos relacionales
### * Modelo: 
Permite directa comunicación y manipulación con la información almacenada.

### * *  Entidades: 
Esta capa permite crear tablas con sus respectivas columnas, y estarán directamente relacionadas con los atributos creados y sus características configuradas por medio de anotaciones propias de jpa.
### * * Persistencia: 
Esta capa permite manipular la información ya sea para Crear, Consultar, Actualizar, Eliminar, por medio del EntityManager que es el que nos ayuda a administrar la entidad.

### * Controlador: 
Permite la comunicación adecuada de diferentes peticiones y respuestas entre el modelo y la vista.

### * * DTO: 
Esta capa realiza un mapeo ya sea de objeto a relación o de relación a objeto, quiere decir que si tenemos almacenada información en nuestra base de datos y la queremos manipular por medio de las otras capas de nuestro controlador (Lenguaje orientado a objetos), la capa DTO nos ayuda a convertir esta información de forma correcta y continuar con el proceso normal, o viceversa.
### * * Lógica: 
Esta capa coordina los llamados del API REST además de ser el intermediario y coordinador con la capa de persistencia, aquí se implementó las validaciones necesarias de acuerdo a los requerimientos y necesidades de nuestro negocio.
### * * Recursos: 
Esta capa permite la transacción web utilizando el estilo estructural REST Y por medio de verbos indica acción sobre un recurso específico GET, POST, PUT Y DELETE.

### * Vista: Permite la interacción de usuario con la aplicación
Tecnologías Utilizadas
* HTML 5
* JQUERY
* CSS
* BOOTSTRAP
* JAVASCRIPT
* JSON

