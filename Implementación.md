Para llevar a cabo una implementación sencilla del experimento de arquitectura centrado en validar la seguridad y confidencialidad en la gestión de datos de incidentes en el backend, lo primero es definir qué aspecto de la seguridad se va a probar y qué tácticas específicas de seguridad se implementarán para poder validar si se cumplen los objetivos.

A continuación, se describe paso a paso cómo implementar este experimento de forma simple y con un producto mínimo viable:

### 1. Tácticas de seguridad a validar
El experimento validará dos aspectos fundamentales de la seguridad:

* Autenticación: Se asegura que solo usuarios autenticados puedan acceder a los microservicios que manejan los datos de incidentes.
* Autorización: Se asegura que solo usuarios con los permisos adecuados puedan realizar ciertas acciones sobre los incidentes.

### 2. Qué se va a probar
El objetivo es probar que la arquitectura implementa correctamente las medidas de autenticación y autorización de manera que los datos de los incidentes estén protegidos. Esto involucra:
* Protección del acceso a la API de Incidentes: Solo usuarios autenticados podrán acceder a esta API.
* Restricción de operaciones por rol: Solo ciertos roles (por ejemplo, Administrador) podrán realizar acciones como modificar o eliminar incidentes.

### 3. Componentes involucrados
Los componentes clave de este experimento serán:
* Microservicio de autenticación y autorización: Este se encargará de verificar la identidad de los usuarios (autenticación) y qué acciones están permitidas según su rol (autorización).
* API de Incidentes: Será la API donde validaremos que solo usuarios con autorización puedan interactuar con los datos de incidentes.

### 4. Tecnología involucrada
* Autenticación y Autorización:
  - Se puede usar JWT (JSON Web Token) para la autenticación. Esto permitirá generar tokens cuando los usuarios se autentiquen, los cuales incluirán información sobre su rol.
  - Para la autorización, el backend validará el token JWT y permitirá o denegará acciones según el rol incluido en el token.
* Microservicios y tecnologías asociadas:
  - Flask para implementar los endpoints de la API (gestión de incidentes).
  - SQLAlchemy para manejar la base de datos, donde se almacenarán los incidentes.
  - PostgreSQL como base de datos.
  - Google Cloud Platform (Cloud SQL) para el almacenamiento en la nube.
  - Docker para contenedorización.

### 5. Proceso de implementación
#### Paso 1: Configuración del Microservicio de Autenticación
1. Implementar un endpoint de autenticación (por ejemplo, /login) en Flask, que acepte credenciales (usuario y contraseña) y retorne un JWT si las credenciales son válidas.
2. Utilizar una librería como PyJWT para generar los tokens JWT. Estos tokens incluirán información sobre el rol del usuario, como "usuario estándar" o "administrador".

#### Paso 2: Configuración de la Autorización en la API de Incidentes
1. En los endpoints de la API de Incidentes (como /incidentes, /incidentes/{id}), se añadieron middleware o decoradores que validen el token JWT y extraigan el rol del usuario.
2. En base al rol del usuario, se permitirá o denegará el acceso a ciertas operaciones, como modificar o eliminar incidentes.

#### Paso 3: Base de datos y almacenamiento
1. Los incidentes se almacenarán en PostgreSQL y se accederán a ellos mediante SQLAlchemy. La validación de roles solo ocurre en el backend, no en la base de datos.
2. Implementar un servicio simple de caché o de control de acceso que registre los intentos de acceso fallidos, para verificar la robustez de las políticas de seguridad.

## 6. Validación del experimento
Para validar el experimento, se siguieron los siguientes pasos:
6.1 Caso de prueba 1: Un usuario sin autenticar intenta acceder al endpoint de incidentes. El sistema debe retornar un código 401 (Unauthorized).
6.2 Caso de prueba 2: Un usuario autenticado con rol de usuario estándar intenta eliminar un incidente. El sistema debe retornar un código 403 (Forbidden).
6.3 Caso de prueba 3: Un usuario autenticado con rol de administrador elimina un incidente exitosamente. El sistema debe retornar un código 200 (Success).

## 7. Resultado esperado
El experimento permitirá validar que:
* Solo los usuarios autenticados y autorizados pueden acceder o modificar los incidentes.
* El sistema de seguridad impide accesos no autorizados o maliciosos, protegiendo los datos de los incidentes.

## 8. Distribución de actividades y esfuerzo
Integrante | Actividad | Esfuerzo estimado
-- | -- | --
Dev 1 | Implementación del microservicio de autenticación y JWT | 4 horas
Dev 2 | Implementación de la validación en los endpoints de incidentes | 3 horas
Dev 3 | Pruebas de seguridad y validación del experimento | 3 horas
Dev 4 | Configuración de contenedores Docker y despliegue en GCP | 4 horas
