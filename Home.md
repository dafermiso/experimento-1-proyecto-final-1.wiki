## 1. Título del experimento:
"Validación Simplificada de la Seguridad y Confidencialidad en la Gestión de Datos de Incidentes"

## 2. Propósito del experimento: 
El propósito del experimento es validar la implementación básica de tácticas de seguridad y confidencialidad en la gestión de datos de incidentes dentro del backend de la aplicación ABCall. Se busca asegurar que los datos sensibles se manejan de manera segura sin comprometer la integridad del sistema, utilizando una arquitectura de microservicios.

## 3. Resultados esperados:
* Verificación de que los datos de incidentes están protegidos y solo accesibles por los microservicios autorizados.
* Comprobación de la capacidad del sistema para prevenir accesos no autorizados a los datos de incidentes.
* Aseguramiento de la encriptación y almacenamiento seguro de los datos en tránsito y en reposo.

## 4. Recursos requeridos:
### 4.1 Elementos de Software
* Python 3.8 o superior: Para el desarrollo de los microservicios.
* Flask Framework: Para construir las APIs de microservicios.
* SQLAlchemy: Para la interacción con la base de datos PostgreSQL.
* PostgreSQL: Para el almacenamiento de los datos de incidentes.
### 4.2 Elementos de Cloud Computing
* Google Cloud Platform (GCP): Para el despliegue de la infraestructura.
* Cloud SQL (PostgreSQL): Para el almacenamiento seguro de los datos.

## 5. Elementos de arquitectura involucrados
Elementos de arquitectura | Punto de sensibilidad
-- | --
API de Incidentes | Seguridad en la gestión de datos
Base de datos PostgreSQL | Confidencialidad de datos almacenados
API Gateway | Control de acceso a servicios

## 6. Esfuerzo estimado en horas (Distribución de actividades)
* Desarrollo de microservicio de incidentes: 10 horas
* Configuración de seguridad básica: 8 horas
* Despliegue en GCP: 6 horas
* Pruebas y validación: 6 horas
* Documentación: 4 horas
* Total: 34 horas

## 7. Hipótesis de diseño
Punto de sensibilidad | Historia de arquitectura asociada | Nivel de incertidumbre
-- | -- | --
Seguridad de acceso a datos | Implementación de controles de acceso en la API de incidentes | Medio
Encriptación de datos en tránsito y reposo | Uso de Cloud KMS y SSL/TLS para protección de datos | Bajo

## 8. Estilos de arquitectura asociados al experimento
Microservicios: Validar si la arquitectura de microservicios permite una implementación modular y efectiva de la seguridad y confidencialidad en la gestión de datos.

## 9. Análisis del estilo seleccionado
Atributos de calidad favorecidos | Atributos de calidad desfavorecidos
-- | --
Modularidad, Escalabilidad, Seguridad | Complejidad, Sobrecarga de gestión

## 10. Tácticas de arquitectura asociadas al experimento
Táctica de arquitectura | Descripción
-- | --
Control de acceso basado en roles (RBAC) | Restringe el acceso a los datos de incidentes a usuarios autorizados.
Encriptación de datos en reposo y en tránsito | Protege los datos sensibles utilizando encriptación tanto en la base de datos como durante la transmisión.
Registro de auditoría | Implementa un registro de todas las solicitudes y accesos para monitorear actividades sospechosas.

## 11. Listado de componentes (microservicios) involucrados en el experimento
Microservicio | Propósito y comportamiento esperado | Tecnología Asociada
-- | -- | --
API de Incidentes | Gestionar y proteger los datos de incidentes reportados | Flask, SQLAlchemy, Cloud SQL (PostgreSQL)
API Gateway | Controlar el acceso a la API de Incidentes y otros servicios | Flask, Docker, Cloud Run

## 12. Listado de conectores involucrados en el experimento</h3>
Conector | Comportamiento deseado en el experimento | Tecnología asociada
-- | -- | --
API Gateway - API de Incidentes | Filtrar y autenticar las solicitudes entrantes | Flask, Cloud IAM, Cloud KMS
API de Incidentes - Base de datos | Encriptar y almacenar datos de manera segura | SQLAlchemy, PostgreSQL

## 13. Tecnología asociada con el experimento</h3>
Tecnología asociada con el experimento | Descripción
-- | --
Flask Framework | Micro framework web ligero para construir APIs RESTful.
SQLAlchemy | ORM para interactuar con la base de datos PostgreSQL de forma eficiente.
PostgreSQL | Motor de base de datos SQL seguro para almacenar datos de incidentes.

## 14. Distribución de actividades por integrante</h3>
Integrante | Actividad | Esfuerzo asociado
-- | -- | --
Backend Developer | Desarrollo de la API de Incidentes | 10 horas
DevOps Engineer | Despliegue en GCP y configuración de seguridad | 14 horas
QA Engineer | Pruebas y validación de seguridad | 6 horas
Technical Writer | Documentación | 4 horas

## 15. Diseño de la vista funcional
El diseño funcional se centra en la implementación y despliegue del microservicio de incidentes, donde se asegura que todas las solicitudes pasen por el API Gateway, que controla el acceso y la encriptación de los datos.

## 16. Diseño de la vista de información
El flujo de datos se asegura mediante la encriptación tanto en tránsito como en reposo, utilizando Cloud KMS para manejar las claves de encriptación y PostgreSQL para el almacenamiento seguro de los datos de incidentes.

## 17. Diseño de la vista de despliegue
La arquitectura de despliegue emplea Cloud Run para ejecutar los microservicios en contenedores Docker, asegurando que cada microservicio esté aislado y que la seguridad se gestione centralmente a través de Cloud IAM y Cloud KMS en Google Cloud Platform.

