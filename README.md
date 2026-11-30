# Orquestación de microservicios con Conductor

Este es un ejemplo de uso para la orquestación de microservicios con [Conductor](https://github.com/conductor-oss/conductor). Este microservicio usa el SDK del orquestador y es un servicio pensado para invocar el Workflow en el servidor de Conductor y actuar como worker de las peticiones de tipo task del mismo workflow

# Pre-requisitos
1. Docker
2. Servidor Conductor funcionando en local
3. Entornos Maven y Java 21 o superior

# Cómo se prueba

**Crear contenedor para servidor Conductor versión Community**

1. Chequear si tenemos docker instalado y ejecutar el siguiente comando para levantar el servidor en local:

```shell
docker run --init -p 9090:8080 -p 1234:5000 --mount source=redis,target=/redis \
--mount source=postgres,target=/pgdata orkesio/orkes-conductor-community-standalone:latest
```
El UI de Conductor estará disponible en:

```shell
http://localhost:1234
```
y el servidor está levantado en el puerto 9090

2. En la carpeta "examples" del proyecto, tenemos un json con el ejemplo para integrar este servicio. En la consola UI de Conductor definiremos un nuevo workflow:

```shell
conductor_workflow_worker.json
```

3. Arrancamos nuestro microservicio en la misma máquina donde tenemos el servidor de Conductor:

```shell
mvn spring-boot:run
``` 

 Podemos comprobar que el API implementado en el microservicio está disponible en la URL -> 

```shell 
 http://localhost:8082/swagger-ui/index.html
``` 

4. Hay dos maneras de probar este caso. Podemos lanzar una petición al endpoint del microservicio, que a su vez lanzará una petición a Conductor para arrancar el workflow de forma remota y se completará el flujo. O bien comenzar el workflow desde la consola de Conductor y que las peticiones de tipo tasks configuradas las vaya procesando el worker (el microservicio debe estar en ejecución). El procedimiento para cada una de las opciones:

    4.1. Ejecución desde el microservicio: Desde la propia página de Swagger-UI (botón "Try it out"), hacemos una llamada al siguiente endpoint con un objeto de prueba:
   
       ```shell
       POST: /checkForFraud
       
       Objeto entrada de ejemplo:
       {
         "accountId": "0933254441-1",
         "amount": 100000
       }
       ``` 

    4.2. Ejecución desde la consola del orquestador: Desde la pestaña Workbench del UI, seleccionando "Workflow Name", "Workflow Version", y los parámetros de entrada podremos     ejecutar este caso de uso (valdría el mismo objeto de entrada). El workflow irá creando tareas y el worker las irá procesando mediante un proceso de polling. Si el microservicio de tipo worker estuviera caído ese task quedaría con las peticiones encoladas y en espera de un worker activo para su procesado

