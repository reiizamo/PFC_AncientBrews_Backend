# Ancient Brews · Backend

API REST de **Ancient Brews**, aplicación multiplataforma para la gestión de campañas y personajes de rol de mesa (D&D 5e, SRD 5.2.1). Contiene la lógica de campañas, personajes, inventario, comercio entre jugadores y administración.

Repositorio del cliente: [PFC_AncientBrews_Frontend](https://github.com/reiizamo/PFC_AncientBrews_Backend.git)

## Integrantes
- Asier Fernández Zamora
- Samuel Afonso Ramos

## Stack
| Tecnología | Versión / uso |
|---|---|
| Java | JDK 25 |
| Spring Boot | 4.2.0 (Web, Data JPA, Security, Validation, WebSocket) |
| Maven | Maven Wrapper incluido (`mvnw`) |
| MySQL | Base de datos (local en desarrollo, TiDB Cloud Starter en producción) |
| H2 | Base de datos en memoria, solo para tests |
| jjwt | 0.13.0 (autenticación JWT y roles) |
| Lombok | Reducción de código repetitivo |
| Tests | JUnit, Mockito, Spring Boot Test, Spring Security Test |
| Despliegue | Docker + Render |

## Requisitos
- JDK 25
- MySQL 8 en local (o acceso a la base de datos de TiDB Cloud)
- Docker Desktop (solo para probar la imagen)

## Variables de entorno
| Variable | Descripción |
|---|---|
| `DB_URL` | URL JDBC de la base de datos |
| `DB_USER` | Usuario de la base de datos |
| `DB_PASSWORD` | Contraseña de la base de datos |


## Ejecución en local
```bash
# Windows
.\mvnw.cmd spring-boot:run -Dspring-boot.run.profiles=dev
# Linux / macOS
./mvnw spring-boot:run -Dspring-boot.run.profiles=dev
```
La API queda disponible en `http://localhost:8080`.

## Tests
```bash
./mvnw test
```
Los tests usan el perfil `test` (H2 en memoria) y no tocan la base de datos real.

## Configuración (perfiles)
| Archivo | Uso |
|---|---|
| `src/main/resources/application.yaml` | Configuración común y producción (variables de entorno) |
| `src/main/resources/application-dev.yaml` | Desarrollo con MySQL local |
| `src/test/resources/application-test.yaml` | Tests con H2 |

## Estructura
```
src/main/java/com/ancientbrews/api/
├── config/       Configuración general (CORS, beans)
├── security/     JWT, filtros y configuración de Spring Security
├── controller/   Endpoints REST
├── service/      Lógica de negocio
├── repository/   Repositorios Spring Data JPA
├── entity/       Entidades JPA
├── dto/          Objetos de entrada y salida de la API
├── exception/    Excepciones y manejo global de errores
└── websocket/    Comunicación en tiempo real
```

## Enlaces
- Tablero Trello: https://trello.com/b/jn24dy0V/proyecto-final-curso
- API desplegada (Render): <RELLENAR>

## Atribución
Esta obra incluye material procedente del documento de referencia del sistema 5.2.1 ("SRD 5.2.1") de Wizards of the Coast LLC, disponible en https://www.dndbeyond.com/srd. La licencia sobre el SRD 5.2.1 se concede de acuerdo con la licencia internacional de atribución/reconocimiento 4.0 de Creative Commons, disponible en https://creativecommons.org/licenses/by/4.0/legalcode.